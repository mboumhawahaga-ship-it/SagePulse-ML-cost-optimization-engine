# SagePulse — SageMaker cost guardrails

A scheduled Lambda that finds idle SageMaker notebooks and endpoints, estimates what they cost, and applies a small tag-based policy: stop what is clearly disposable, escalate what is expensive in production, never touch what is critical. Terraform, Python 3.12, 31 tests, GitHub Actions with OIDC.

## AWS dry-run and estimated savings

I tested SagePulse on a personal AWS account in Stockholm (`eu-north-1`) on November 29, 2026. The 15-minute test used one `ml.t3.medium` notebook and one `ml.m5.large` real-time endpoint. A manual Lambda invocation returned `dry_run: true`, `stop_skipped: 1`, and `monitor: 1`. The endpoint doubled the sample input, and I stopped the notebook manually after the test.

![Excerpt from the live SagePulse dry-run logs and Lambda response](docs/evidence/sagepulse-dry-run.png)

![AWS notebook status before and after the manual stop, and the endpoint response](docs/evidence/sagepulse-aws-results.png)

**Estimated savings per notebook.** The AWS public on-demand rate used for this example was **$0.052/hour** for an `ml.t3.medium` notebook instance in Stockholm. If a team avoids **40 hours of idle runtime per week**, the estimated compute savings are **40 × $0.052 = $2.08 per week**, or **$8.32 over four weeks**. This is a scenario estimate before discounts and excludes storage. [AWS SageMaker AI pricing](https://aws.amazon.com/sagemaker/ai/pricing/)

The test verified the dry-run decision path. CloudWatch returned no notebook CPU datapoints for the queried window, and the current policy treated missing data as idle. Verified inactivity and realized savings require activity data and a billing comparison. The demo Lambda had no SNS topic configured, so the evidence is from logs and API responses.

---

## The problem

SageMaker notebooks are billed while they are *running*, not while someone is using them. A data scientist opens an `ml.t3.xlarge` on Monday, forgets it, and it bills 730 hours a month at roughly $0.20/hour — about $146 for nothing. Inference endpoints are worse: an `ml.m5.xlarge` endpoint that nobody calls still runs 24/7 at about $180/month, and a forgotten `ml.p3.2xlarge` at about $3,000.

Nobody sees this on the bill because SageMaker shows up as one line. And a generic "stop everything idle" script is dangerous: it will stop the production endpoint or the notebook holding a regulated dataset.

## The goal

1. Every four hours, list in-service notebooks and endpoints.
2. Estimate each one's monthly cost from its instance type (endpoints: per variant × instance count).
3. Check CloudWatch for activity: notebook CPU over 24 h, endpoint invocations over 24 h.
4. Decide with tags, not guesses:

| Tags on the resource | Idle? | Est. cost | Decision |
|---|---|---|---|
| `DataCriticality=high` | — | — | notify, never touch |
| `Environment=prod` | — | > `HIGH_THRESHOLD` (50 $/mo) | escalation email |
| `Environment=prod` | — | ≤ threshold | silent |
| `AutoStop=true` (notebook) | yes | > `IDLE_COST_THRESHOLD` (10 $/mo) | **stop** + email |
| `AutoStop=true` (endpoint) | yes | > threshold | email "idle endpoint" — endpoints are never deleted automatically |
| anything else | — | — | log line only, no email |

5. Ship with `DRY_RUN=true`. SagePulse logs the decisions and prefixes eligible notification subjects with `[DRY_RUN]` when SNS is configured. Stopping a notebook requires an operator to disable dry-run and a resource to meet the policy conditions.

Auto-stop is **opt-in** (`AutoStop=true`) and restricted to notebooks. The default behaviour of the platform on a resource it knows nothing about is to do nothing and say nothing. That is deliberate: the previous version emailed "monitoring only" for every resource every four hours, and people stopped reading.

## What is implemented

| Component | Where | Notes |
|---|---|---|
| Guardrail Lambda | `lambda/guardrail.py` (≈300 lines) | boto3 + Lambda Powertools logger |
| Cost estimate | `estimate_monthly_cost()` | 15 instance types priced (eu-west-1 on-demand, rounded); unknown types use a $0.10/h fallback and are flagged in the email |
| Endpoint sizing | `get_endpoint_instances()` | reads `DescribeEndpointConfig` variants; serverless variants cost 0 |
| Idle detection | `is_idle()` | notebook CPU from `/aws/sagemaker/NotebookInstances`, endpoint `Invocations` with `VariantName=AllTraffic`; any CloudWatch error → "not idle" (fail safe) |
| Schedule | `terraform/eventbridge.tf` | `rate(4 hours)` |
| Budget | `terraform/budgets.tf` | AWS Budgets on the SageMaker service: 80 % actual and 100 % forecast → SNS |
| Notifications | SNS email | one topic, shared by the Lambda and the budget |
| IAM | `terraform/iam.tf` | one role for the Lambda: list/describe/tags on SageMaker, `StopNotebookInstance`, `GetMetricStatistics`, `sns:Publish` on the one topic |
| CI/CD | `.github/workflows/ci.yml` | ruff → pytest (coverage gate 85 %, currently 94 %) → terraform fmt/validate → Checkov (soft fail) → build zip → on `main`: `update-function-code` via OIDC |
| Deploy role | `terraform/oidc.tf` | GitHub OIDC, scoped to `lambda:UpdateFunctionCode` on the one function, `sub` pinned to this repo's `main` |

Not implemented: rightsizing recommendations, Studio apps / training jobs, Slack, multi-account, real billing data (the estimate is a price table, not Cost Explorer). See roadmap.

## Architecture

```
AWS Budgets (SageMaker, monthly) ──► SNS ◄────────────────────────────────┐
                                                                            │
EventBridge rate(4h) ──► Lambda guardrail                                   │
                            ├─ ListNotebookInstances / ListEndpoints         │
                            ├─ DescribeEndpointConfig (variants × count)     │
                            ├─ ListTags                                      │
                            ├─ CloudWatch GetMetricStatistics (24 h)         │
                            ├─ policy → stop notebook (if !DRY_RUN) ─────────┤
                            └─ policy → notify ──────────────────────────────┘
```

## Run it

```bash
# tests
pip install -r requirements.txt -r requirements-dev.txt -r lambda/requirements.txt
AWS_REGION=eu-west-1 pytest tests/ --cov=lambda

# one-time bootstrap of remote state (bucket and lock table names are in terraform/main.tf)
aws s3 mb s3://ml-cost-optimizer-tfstate --region eu-west-1
aws dynamodb create-table --table-name ml-cost-optimizer-tflock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH --billing-mode PAY_PER_REQUEST --region eu-west-1

# build + deploy (dry-run on)
cd lambda && pip install -r requirements.txt -t package/ && cp guardrail.py package/ \
  && (cd package && zip -qr ../function.zip .) && cd ..
cp terraform/terraform.tfvars.example terraform/terraform.tfvars   # set notification_email
cd terraform && terraform init && terraform apply
```

`setup.sh` does the same steps interactively. After a few `[DRY_RUN]` emails look right, set `dry_run = false` and re-apply. The output `github_deploy_role_arn` goes into the `AWS_DEPLOY_ROLE_ARN` GitHub secret for the CI deploy job.

Invoking the Lambda by hand returns a decision summary, e.g. `{"statusCode": 200, "dry_run": true, "decisions": {"monitor": 6, "stop_skipped": 2, "escalate_prod": 1}}`.

## Known limits

- The cost figure is an on-demand price table × 730 h, not the bill. Savings Plans, spot and regional price differences are not reflected. The email says when a fallback price was used.
- A notebook with no CloudWatch CPU datapoints in the configured window is treated as idle. Missing telemetry can trigger a stop recommendation even when inactivity has not been verified.
- Only notebook instances and real-time endpoints are covered. Studio apps, training jobs and batch transform are not scanned.
- Single account, single region.

## Project history

v1 (see `CHANGELOG.md`, kept as an engineering journal) was three Lambdas orchestrated by Step Functions with a human-approval step, Cost Explorer queries, S3 reports and a DynamoDB deduplication table. It produced a nice report and nobody acted on it. v2 replaced it with one Lambda and a policy expressed as tags, because the useful decisions turned out to fit in a five-row table, and the only action worth automating is stopping a dev notebook.

## Roadmap

- Cover SageMaker Studio apps (`ListApps`) and long-running training jobs.
- Replace the price table with the Pricing API, cached in the Lambda.
- Optional Slack webhook next to SNS.
- Per-team weekly digest instead of per-event emails.

## License

MIT
