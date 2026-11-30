---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
# [RAG Chatbot on AWS: Ask Internal Documents, Get Answers with Sources](https://www.facebook.com/photo?fbid=1897987391378471&set=gm.2354284405336518&idorvanity=660548818043427)

> “Where is the business travel reimbursement process?”
> “Can probationary employees take paid leave?”
> “Is this guideline still in effect?”

The information usually already exists inside the company. But to answer one question, employees still have to search through many PDF files, open the wiki, check which version is current and then ask the person in charge.

That is a good problem to start with a RAG chatbot on Amazon Bedrock. In this post I walk through the architecture in the diagram, from document ingestion to the moment a user gets an answer, along with the points to watch when rolling it out internally.

![RAG chatbot architecture on AWS](/images/3-BlogsPosted/blog1-rag-bedrock.png)

## 1. How does RAG work?

RAG stands for Retrieval-Augmented Generation. It combines information retrieval with answer generation.

When a question comes in, the system finds the relevant document passages and gives them to the model as context. The model uses them to compose the answer, and the application also shows the sources so the user can check them.

For example, for a question about travel expenses, the chatbot searches the company's travel expense policy. When the policy changes, you update the document and re-sync the knowledge base; there is no need to retrain the model every time a rule is edited.

However, RAG can still give wrong answers if it retrieves the wrong document, uses an outdated version or interprets the content without enough grounding. Citations let users verify the answer.

## 2. Ingestion flow: steps A1–A5 in the diagram

An administrator uploads approved documents to Amazon S3. Content from the wiki needs to be exported or synced into a suitable format if it goes through this flow.

Once event integration is enabled and configured, S3 sends events to EventBridge. EventBridge triggers a Lambda function that calls StartIngestionJob to start syncing data into the Bedrock Knowledge Base.

Based on the chosen configuration, the system parses the documents, splits the content into chunks and creates embeddings. An embedding is a numeric representation of content used for semantic search.

The vectors are stored in a vector store, such as S3 Vectors or OpenSearch Serverless as shown in the diagram.

Two things to note:

- Uploading a file to S3 does not mean the chatbot can use it yet. You need to check the sync result.
- StartIngestionJob syncs the whole data source. When many files are updated, batch the events and handle the case where a job is already running.

From the data preparation step, attach metadata such as department, effective date and access scope. This helps select the right documents during question answering.

## 3. Question-answering flow: steps 1–8 in the diagram

An employee signs in and sends a question through the web interface. CloudFront serves the interface, and AWS WAF applies the configured protection rules.

API Gateway authenticates the request and forwards it to Lambda. The backend identifies the user, checks session ownership and the scope of documents the user is allowed to read.

Lambda calls RetrieveAndGenerate. Bedrock finds relevant passages within the allowed scope, provides context to the model and returns the answer with citation information.

The application saves the conversation to DynamoDB and shows the result and the source documents for the employee to check.

For follow-up questions such as “What about probationary staff?”, the application must keep the right conversation session. RetrieveAndGenerate creates a sessionId on the first call; the backend stores it and reuses it for the next turns in the same session.

Storing history in DynamoDB alone is not enough for the model to know what was said in earlier turns.

## 4. Signed in — does that mean you can read every document?

This part needs a clear design before opening the chatbot to many users.

Cognito tells you who the user is. The backend still has to decide which documents that person can read.

For example, every employee can view the general leave policy, but salary documents are only for an authorized group. Retrieval filters must be built from the verified identity, not from permission parameters the browser sends.

Check both the excerpts and the source links. If the answer is filtered but the sources still expose restricted content, access control is not complete.

Bedrock Guardrails helps control inputs and answers based on configuration. However, Guardrails does not replace authorization and does not filter the raw document references returned in this flow.

## 5. What to monitor in production?

Besides answer quality, I would pay attention to:

- **IAM:** each component only has the permissions it needs for its job.
- **Encryption and logs:** protect data, decide what gets logged and how long it is kept.
- **CloudWatch:** track errors, latency, sync status and application metrics.
- **CloudTrail:** configure data events for Knowledge Bases if you need to audit Retrieve and RetrieveAndGenerate calls; these events are not logged by default.
- **Cost:** measure ingestion, storage, retrieval and generation; use AWS Budgets for alerts.

Before scaling out, test questions with clear answers, questions that need several sources, questions without enough data and questions about documents the user is not allowed to read.

If I were starting, I would pick a small set of approved documents, prepare a set of business questions, check the answers and citations and only then expand to other departments.

Once the chatbot can answer from documents, the next step could be letting an agent create leave requests, open tickets or look up orders. I will cover connecting tools through MCP in the next post.

If you rolled this out in your company, would you start with HR documents, operational procedures or product guides?

**References:** AWS Docs — Amazon Bedrock Knowledge Bases, RetrieveAndGenerate; AWS Security Reference Architecture — Data and retrieval.

#AWS #AmazonBedrock #RAG #GenerativeAI #EnterpriseAI
