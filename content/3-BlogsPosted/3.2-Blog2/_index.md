---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---
# [Connecting MCP Tools to Enterprise AI Agents on AWS: Which Approach to Choose?](https://www.facebook.com/photo?fbid=1897989351378275&set=gm.2354288608669431&idorvanity=660548818043427)

> “Letting AI look up leave balances is fine. But if AI creates leave requests, opens tickets or issues refunds, how do we keep it under control?”

In the previous post, I shared a RAG chatbot architecture for answering questions about internal documents. When moving to business tasks, the agent needs tools that connect to the company's systems.

MCP, short for Model Context Protocol, provides a common protocol for agents to use those tools.

Bringing it into an enterprise raises more questions: How do we connect existing APIs? Who can call which tool? Where do credentials live? If a wrong action happens, can we trace it?

In the architecture in the diagram, I split it into two layers: a tool layer through AgentCore Gateway and an agent layer that uses models on Amazon Bedrock.

![MCP tool connection architecture for enterprise AI agents](/images/3-BlogsPosted/blog2-mcp-enterprise.png)

## 1. Tool layer: what does AgentCore Gateway do?

Gateway provides a single access point for the tools an agent is allowed to use. Depending on your existing systems, you can connect Lambda functions, APIs through OpenAPI or MCP servers instead of rebuilding all the business logic.

For example, the company already has an API for looking up leave balances. You keep the current HR system and add an integration layer so the agent can call the right function.

There are two directions of authentication to distinguish:

- **Inbound:** authenticating the caller of the Gateway, for example with the user's JWT or the application's IAM identity.
- **Outbound:** authenticating when the Gateway calls the target system, using an IAM role or credentials managed through AgentCore Identity, depending on the target type.

This keeps credential management centralized and avoids putting API keys into source code and prompts.

Gateway can also be combined with interceptors to process requests and responses, and with AgentCore Policy to evaluate authorization rules written in Cedar before a tool runs.

## 2. Agent layer: three connection approaches in the diagram

### Approach A — Reuse existing Bedrock Agents

If the company has already built agents with Bedrock Agents, it can use the RETURN_CONTROL mechanism so the application acts as a bridge to MCP.

When the agent needs to take an action, the application receives the action name and parameters, calls the MCP tool through Gateway and sends the result back to the agent.

This fits when you want to reuse your current setup. In return, the application has to manage the MCP client, the tool mapping and the result-handling loop.

### Approach B — Responses API with server-side tool calls

With supported models and configurations, you declare the Gateway in the tool list. Bedrock handles listing tools, calling them and feeding results back to the model, which reduces orchestration code in the application.

In the IAM-based integration described in this post, the Gateway receives the application's identity. That identity is not automatically equivalent to each employee using the application.

Setting require_approval to “never” also means there is no human approval step between tool calls in this flow. So I would prioritize read-only or low-risk tools and limit the tool set to each use case.

### Approach C — Build your own agent on AgentCore Runtime

You write the agent with Strands Agents, LangGraph or another suitable framework, use models on Bedrock and deploy it to AgentCore Runtime.

The agent acts as the MCP client. With the right authentication flow, it can forward the user's token so the Gateway evaluates permissions based on the individual's identity.

This fits when you need multi-step workflows, session control, error handling or extra approval steps. The development team also has to build and maintain that logic themselves.

### Quick choice by need

- Already using Bedrock Agents: consider A.
- Simple assistant, low-risk tools, want less orchestration code: consider B.
- Need fine-grained control over identity and business workflows: consider C.

All three can reuse the tool layer behind the Gateway. When you change how the agent is built, you still need to review authentication and authorization again.

## 3. Example: an employee asks to create a leave request

With approach C, the flow could look like this:

1. The employee signs in to the application and sends a request.
2. The application calls the agent and passes credentials according to the configured flow.
3. The model picks the leave-request tool; the agent sends the request to the Gateway.
4. The Gateway authenticates the caller and evaluates the authorization rules.
5. If allowed, the Gateway calls the HR system and returns the result to the agent.
6. The application tells the employee the result; logs and traces are stored according to the monitoring setup.

Creating a request and approving a request must also be clearly separated in the tool design. The agent should not gain extra permissions just because the user phrases the request in natural language.

## 4. Controlling actions with policy

Suppose the company allows automatic refunds under 1,000 USD. AgentCore Policy can evaluate the amount condition before allowing the tool to run.

Requests above the limit must be routed to an approval flow designed by the application. Being blocked by a policy does not create an approval process on its own.

Similarly, a tool for viewing salary reports must be limited to the right group of users. Group-based rules on the JWT require the user's identity to be passed to the Gateway and mapped correctly in the configuration.

With ENFORCE mode on, a request must be allowed by a matching permit rule; forbid rules take priority when there is a conflict. You can start with LOG_ONLY to see evaluation results without blocking requests, then test the allowed and denied cases before switching modes.

Guardrails helps control content; policies and business systems still have to check permissions and action parameters.

## 5. If I started rolling this out, what would I do first?

I would pick a set of read-only tools: looking up leave balances, viewing orders or reading tickets. Then test identity, access, logging and error handling with one department.

When opening write access, each tool needs a clear scope. Creating a ticket, deleting data and issuing a refund have different levels of impact, so each action needs controls that match it.

Things to settle before scaling out:

- Which tools are offered to each user group or application.
- Where credentials are managed and how much access they have.
- How parameters are validated in the tool and in the business system.
- Which actions need human approval, and where the approval step happens.
- Which sensitive data can appear in results and logs.
- Who monitors errors, denied requests and unusual tool-calling behavior.

MCP standardizes how tools are connected. For agents to work in an enterprise, identity, authorization and workflow control still need to be designed together with that connection.

If you picked one task for an agent to do first in your company, would it be looking up information, creating tickets or handling a business step?

**References:** AWS Docs — Amazon Bedrock AgentCore Gateway, Identity, Policy; Amazon Bedrock — Return of control and Server-side tool use.

#AWS #AmazonBedrock #AgentCore #MCP #AIAgent #EnterpriseAI
