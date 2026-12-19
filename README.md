# Serverless Document Processing

**Event-driven document processing pipeline on AWS — upload → extract → index → chat with your docs.**

> 🚧 **Active development.**

S3 upload triggers a Lambda pipeline: text extraction, thumbnails, metadata → DynamoDB. Step Functions orchestrates long-running work; SQS + DLQs absorb failures. Bedrock adds structured extraction and RAG with citations.

## Stack

`S3` `Lambda` `DynamoDB` `SQS` `API Gateway` `Step Functions` `Bedrock` · IaC: `Terraform` or `AWS CDK`

## Design highlights

- **DynamoDB single-table design** — access-pattern-first modeling, documented (interview favorite)
- **Step Functions orchestration** — extraction → enrichment → indexing with retries + DLQs
- **Cold-start mitigation** — SnapStart for Java Lambdas
- **Cost analysis** — per-document processing cost published
- **Bedrock** — invoice/resume → structured JSON; "chat with your documents" RAG with citations

## Quality bar

- [ ] Everything deploys via IaC (`terraform apply` / `cdk deploy`)
- [ ] Integration tests with LocalStack
- [ ] GitHub Actions CI/CD
- [ ] Free-tier friendly · cost breakdown in docs
