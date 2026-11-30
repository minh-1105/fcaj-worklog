---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---
# [Building a RAG Chatbot on AWS with Terraform: From Diagram to Repeatable Infrastructure](https://www.facebook.com/photo?fbid=1897989854711558&set=gm.2354289198669372&idorvanity=660548818043427)

> “Dev is running. Now that we're adding prod, what do we have to configure again?”

In the previous post, I shared a RAG chatbot architecture with S3, Bedrock Knowledge Base, Lambda, API Gateway, Cognito and the security and monitoring components.

When many services are connected, manual configuration becomes hard to track: one environment has an IAM permission the other is missing, a rule was just edited in the console but nobody wrote it down.

In this post I move that architecture to Terraform, combined with GitHub Actions so infrastructure changes are checked and approved before deployment.

![RAG chatbot infrastructure managed with Terraform](/images/3-BlogsPosted/blog3-terraform-rag.png)

## 1. How does Terraform help here?

Terraform is an Infrastructure as Code tool that describes infrastructure in configuration code: which resources you need, what properties they have and how they connect.

For a RAG chatbot, the configuration can include the document bucket, vector index, Knowledge Base, Lambda functions, API and the related access permissions.

When you need another environment, the team can reuse the shared configuration and pass in the right values. When something changes, terraform plan shows which resources will be created, modified or replaced so reviewers can check first.

The configuration lives in Git, so you can review the change history, what was approved and which version was deployed.

## 2. Splitting the architecture into six modules

In the diagram, I group the infrastructure by role:

- **storage:** S3 for documents, S3 Vectors and encryption key configuration.
- **knowledge-base:** Bedrock Knowledge Base, data source and the IAM role for data retrieval.
- **ingestion:** EventBridge and the Lambda function that starts document sync.
- **chat-api:** API Gateway, the Q&A Lambda function, Cognito and DynamoDB.
- **edge:** CloudFront and AWS WAF.
- **observability:** CloudWatch, CloudTrail and AWS Budgets as monitoring requires.

Modules pass information through inputs and outputs. For example, storage provides the vector index ARN for knowledge-base to use. Terraform relies on these references to work out dependencies between resources.

This split makes it clear where to make changes and what to review. One change can still affect several modules; for example, changing the embedding configuration can require changing the vector index.

Dev and prod share the modules but have separate configuration and state. Besides resource names, the two environments can differ in capacity, log retention, data protection policies and deployment permissions.

## 3. State: what to prepare first

Terraform uses state to track the resources the configuration manages. When several people work together, you need a shared state location and a locking mechanism so runs don't overwrite each other.

In this architecture, state is stored in S3 with versioning, encryption and restricted access. The S3 backend supports state locking through the use_lockfile option.

The backend bucket and permissions must exist before the application configuration uses them. You can put this in a separate bootstrap folder with its own state, instead of mixing it with the frequently changing chatbot infrastructure.

State can contain sensitive information. Don't commit it to Git or share it like a regular configuration file.

## 4. How does GitHub Actions deploy?

The proposed flow in the diagram is:

1. A developer edits the configuration and opens a Pull Request.
2. GitHub Actions checks formatting with fmt, validates the configuration with validate and creates a plan.
3. A reviewer reads the changes, especially resources that will be destroyed or replaced.
4. After merging into main, the pipeline deploys to dev according to the configured settings.
5. For prod, the pipeline waits for approval through a GitHub Environment configured with reviewers and deployment conditions.

To access AWS, GitHub Actions uses OIDC to get temporary credentials instead of storing long-lived access keys in the repository.

The IAM role's trust policy must be limited to the right repository and the allowed branch or environment. AWS permissions should only be granted to workflows and code sources identified as trusted.

Separate the permissions for plan and apply. The plan role can read infrastructure and has the backend permissions it needs, including lock file operations if locking is on. The apply role can change resources within the managed scope.

Plan and apply must match the same configuration version and the right environment. If the plan is regenerated before apply, there must be a way to make sure the new changes are still reviewed properly.

## 5. Easy-to-miss points for RAG infrastructure

Creating the Knowledge Base does not mean the chatbot has data. Documents still need to be ingested and the ingestion job must finish successfully.

When many files are updated at once, batch the events, deduplicate them and track the next sync. If a job is running, don't drop all new events and assume every change has been processed.

The vector index dimension must match the embedding model's output configuration. Manage this value consistently and read the plan carefully when changing it, because replacing the index may require re-ingesting data.

For WAF protecting CloudFront, the web ACL and related WAF resources must be created in us-east-1. Terraform can use a provider alias for this, even if the chatbot's main services run in another Region.

For source documents and data that must be kept long term, you need protection, backup and recovery policies. prevent_destroy can help block some destroy operations through Terraform while it is declared, but it does not replace other data protection measures.

Also pin Terraform and provider versions to the tested range, commit the dependency lock file and check service availability in the chosen Region before deploying.

## 6. What if someone edits directly in the console?

When refreshing and planning, Terraform can detect many changes made outside the configuration to the resources and attributes it manages. This is usually called drift.

The team has to decide whether to keep the change and update the code, or bring the infrastructure back to the desired state. If ignored, the next apply may overwrite the manual change.

So besides the Pull Request pipeline, you can add periodic drift checks and agree on how emergency console changes are recorded.

## 7. Where to start?

I would start in dev: prepare the backend, build a small part of the infrastructure, read the plan and check the result before expanding to the full architecture.

Then try adding another environment from the same modules, and check that state is properly separated and the pipeline's permissions have the right scope. This is also the time to review assumptions hard-coded to the first environment.

Terraform makes infrastructure configuration reusable. For the chatbot to work after deployment, you still need to manage the application code, source data, the ingestion step and operational configuration.

When these parts are coordinated clearly, the team can more easily add environments, review changes and hand over the system.

If you have used Terraform on a real project, which part was hardest to manage: splitting modules, keeping state or designing pipeline permissions?

**References:**

- [HashiCorp — S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [GitHub Docs — OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [AWS Docs — Knowledge Base direct ingestion](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-direct-ingestion.html)
- [AWS Docs — WAF for CloudFront](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works-resources.html)

#AWS #Terraform #IaC #AmazonBedrock #RAG #GitHubActions #DevOps
