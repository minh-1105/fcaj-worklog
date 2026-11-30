---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “Cloud Mastery”

Cloud Mastery was a short technical session on building Generative AI applications on AWS. It went from the model foundation with Amazon Bedrock and Amazon SageMaker, to building a RAG chatbot on internal data, and then to AI agents that connect to business tools through MCP (Model Context Protocol), with Amazon Bedrock AgentCore acting as the middle layer between the agent and the company's systems.

## Event Objectives

- Explain how to choose between Amazon Bedrock and Amazon SageMaker for GenAI applications
- Show how to build RAG so models answer from the company's own documents
- Introduce Amazon Bedrock Agents and Amazon Bedrock AgentCore for building AI agents
- Explain how MCP standardizes the way agents call tools
- Share practices for identity, permissions and monitoring when agents take real actions
- Show how DevOps and MLOps practices help deploy and operate GenAI applications reliably

## Key Highlights

### GenAI foundation: Amazon Bedrock and Amazon SageMaker

- **Amazon Bedrock:** access many foundation models through one unified API without managing infrastructure; a good fit for adding GenAI to applications quickly.
- **Amazon SageMaker AI:** for deeper control, such as fine-tuning models on your own data, choosing open-source models from SageMaker JumpStart and deploying them to dedicated endpoints.
- **Amazon SageMaker Unified Studio:** a shared workspace for data, analytics and GenAI application development that connects to Bedrock.
- **How to choose:** start with Bedrock for most use cases; move to SageMaker when you need model customization, cost optimization at scale or specific infrastructure requirements.

### Building RAG

- **Bedrock Knowledge Bases:** ingest documents from Amazon S3, chunk them, create embeddings and store them in a vector store such as Amazon OpenSearch Serverless or Amazon S3 Vectors.
- **RetrieveAndGenerate:** retrieve relevant passages, give them to the model as context and return an answer with citations.
- **Metadata filtering:** filter documents by department, effective date or access level so answers stay within the right scope.
- **Bedrock Guardrails:** filter unsafe input and output and reduce the risk of exposing sensitive information.
- **Evaluation:** use Bedrock Evaluations to compare answer quality across models and retrieval settings.

### AI agents and MCP

- **Amazon Bedrock Agents:** defining action groups and using RETURN_CONTROL so the application handles the tool call itself.
- **AgentCore Gateway as the MCP middle layer:** turning Lambda functions and OpenAPI specs into MCP tools behind one endpoint, so agents call business systems through a single, controlled entry point.
- **AgentCore Identity:** separating inbound authentication (the user's JWT or the app's IAM identity) from outbound credentials used to call target systems, keeping API keys out of code and prompts.
- **AgentCore Runtime and Memory:** deploying agents built with frameworks such as Strands Agents or LangGraph, and keeping short- and long-term memory across sessions.
- **AgentCore Observability with CloudWatch:** tracing each step of the agent, including which tool was called, with what parameters and how long it took.

### DevOps and MLOps for GenAI applications

- **Infrastructure as Code:** use AWS CloudFormation, AWS CDK or Terraform to describe the infrastructure (S3, Knowledge Base, Lambda, API Gateway), making it easy to rebuild for dev and prod.
- **CI/CD with AWS CodePipeline and AWS CodeBuild:** automatically test, build and deploy on every change in GitHub, with a manual approval step before prod.
- **Containers with Amazon ECR and Amazon ECS:** package the backend or agent as a container image, store it in ECR and run it on ECS with AWS Fargate.
- **MLOps with SageMaker Pipelines and Model Registry:** automate data preparation, fine-tuning, evaluation and model version registration before deploying to an endpoint.
- **Configuration and secrets:** keep prompts, model IDs and parameters in AWS Systems Manager Parameter Store, and API keys in AWS Secrets Manager instead of in source code.
- **Monitoring:** use Amazon CloudWatch (logs, metrics, alarms) and AWS X-Ray to track latency, errors and token usage, and set cost alerts with AWS Budgets.

### Demo

An HR assistant that answers leave-policy questions with RAG on Bedrock Knowledge Bases, then looks up leave balances and creates leave requests through MCP tools behind AgentCore Gateway.

## Key Takeaways

- Bedrock is the fastest way to start with GenAI; SageMaker fits when you need deeper model customization and control. The two can be used together.
- RAG lets models answer from the company's latest data without retraining; quality depends heavily on how documents and metadata are prepared.
- MCP gives agents a common way to use tools, and AgentCore Gateway lets companies reuse existing APIs instead of rewriting them.
- Identity and permissions need to be designed per tool; read-only tools are a safer starting point than tools that write or delete data.
- GenAI applications need the same DevOps discipline as any other application: infrastructure as code, pipelines with checks and approvals, and monitoring of cost and quality after deployment.

## Event Experience

Even though the session was short, it was very practical. I now understand better when to use Bedrock and when SageMaker is needed, and how an application grows from a RAG chatbot into an AI agent that calls real tools through AgentCore Gateway. These topics also connect directly to what I wrote about in my blog posts.

### Some event photos

<!--![At Cloud Mastery, DD/MM/YYYY](/images/4-EventParticipated/event3/DD-MM.jpg)-->
