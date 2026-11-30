---
title: "Blogs Posted"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section lists the blogs I have posted to [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj). The three posts form a series: a RAG chatbot, then connecting tools for AI agents, then managing the infrastructure with Terraform.

### [Blog 1 - RAG Chatbot on AWS: Ask Internal Documents, Get Answers with Sources](3.1-Blog1/)

This blog walks through a RAG chatbot architecture on Amazon Bedrock that answers questions from internal documents and shows its sources. It covers the ingestion flow (S3, EventBridge, Lambda, Bedrock Knowledge Base), the question-answering flow (CloudFront, WAF, API Gateway, Lambda, RetrieveAndGenerate, DynamoDB), document-level access control with Cognito, and what to monitor in production.

### [Blog 2 - Connecting MCP Tools to Enterprise AI Agents on AWS: Which Approach to Choose?](3.2-Blog2/)

This blog explains how to give AI agents access to business tools through MCP and Amazon Bedrock AgentCore Gateway. It compares three ways to build the agent layer (Bedrock Agents with RETURN_CONTROL, the Responses API with server-side tool calls, and a custom agent on AgentCore Runtime), and shows how to control actions with inbound and outbound authentication and AgentCore Policy.

### [Blog 3 - Building a RAG Chatbot on AWS with Terraform: From Diagram to Repeatable Infrastructure](3.3-Blog3/)

This blog moves the RAG chatbot architecture to Terraform, split into six modules, with shared S3 state and locking. It describes a GitHub Actions pipeline using OIDC, separate plan/apply roles and prod approval, plus easy-to-miss points such as ingestion status, vector index dimensions, WAF in us-east-1 and handling drift.
