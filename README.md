# Microsoft Fabric — Data Agent

> **Status:** Generally Available (GA)  
> **Capacity:** F2+ or Power BI Premium P1+  
> **Underlying AI:** Azure OpenAI Assistant APIs (Microsoft-managed)  
> **Access Model:** Microsoft Entra ID — read-only, least-privilege  
> **Last Updated:** April 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Supported Data Sources](#2-supported-data-sources)
3. [How It Works](#3-how-it-works)
4. [Key Features](#4-key-features)
5. [Prerequisites](#5-prerequisites)
6. [Creating a Data Agent](#6-creating-a-data-agent)
7. [Integrations](#7-integrations)
8. [Security & Governance](#8-security--governance)
9. [Best Practices](#9-best-practices)
10. [References](#10-references)

---

## 1. Overview

**Fabric Data Agent** is a conversational AI feature in Microsoft Fabric that lets users ask questions about enterprise data in plain English and receive data-driven answers — without needing to know SQL, DAX, or KQL.

Think of it as a **virtual analyst** that is an expert on a specific domain of data. It reasons across governed sources in OneLake and delivers insights to end users, other agents, and applications.

Unlike Fabric Copilot (which has a predefined, limited scope), Data Agents are **standalone items you fully control**:

- Configure their data sources
- Write custom instructions and business context
- Provide example queries to guide behavior
- Integrate with external systems (Copilot Studio, Teams, Azure AI Foundry, and more)

---

## 2. Supported Data Sources

A Data Agent can connect to one or more of the following sources in OneLake:

| Source | Type |
|---|---|
| Lakehouse (Delta tables) | Structured |
| Data Warehouse | Structured |
| Power BI Semantic Model | Structured |
| KQL Database (Real-Time Intelligence) | Structured |
| Mirrored Database | Structured |
| SQL Database in Fabric | Structured |
| Ontology | Knowledge / Semantics |
| Azure AI Search indexes | Unstructured (PDFs, docs) |
| Microsoft Graph | Enterprise context |

> Agents enforce **read-only access** on all sources. Queries run under the requesting user's Entra ID credentials, respecting workspace permissions and Microsoft Purview governance policies.

---

## 3. How It Works

When a user submits a question, the Data Agent follows this pipeline:

```
User Question
     │
     ▼
1. Question Parsing & Validation
   └─ Azure OpenAI checks security and Responsible AI (RAI) policies
     │
     ▼
2. Schema Reasoning
   └─ Agent reads table/column schemas from connected sources
     │
     ▼
3. Query Generation
   └─ LLM generates SQL / DAX / KQL based on the question + schema
     │
     ▼
4. Execution
   └─ Query runs under the user's credentials (read-only, least-privilege)
     │
     ▼
5. Answer Generation
   └─ Results converted to a natural-language response
```

> You do not need to provide an Azure OpenAI key or manage authentication — Fabric handles it entirely.

---

## 4. Key Features

| Feature | Description |
|---|---|
| **Conversational Q&A** | Users ask questions in plain English; the agent responds with data-backed answers. |
| **Custom Instructions** | Write agent-level and source-level instructions in Markdown to guide response behavior. |
| **Example Queries** | Provide sample Q&A pairs so the agent learns your domain's common patterns. |
| **Multi-source Reasoning** | Join insights across structured (Lakehouse, Warehouse) and unstructured (AI Search) sources. |
| **Ontology Support** | Connect business rules and semantics as a knowledge source for context-aware answers. |
| **MCP Server Endpoint** | Expose the agent as an MCP server for interoperability with VS Code and external AI tools. |
| **M365 Copilot Integration** | Query OneLake data directly from Microsoft 365 applications via the agent. |
| **CI/CD & Git Support** | All agent configurations are tracked in Git for versioning and deployment pipelines. |
| **Large Schema Support** | Supports data sources with 1,000+ tables and 100+ columns/measures. |
| **Purview Governance** | Respects DLP policies and access restriction policies on all connected sources. |

---

## 5. Prerequisites

### Capacity

- A paid **F2 or higher** Fabric capacity, **OR**
- **Power BI Premium Per Capacity (P1 or higher)** with Microsoft Fabric enabled

### Tenant Settings (Admin Portal)

- ✅ Enable: **Copilot and Azure OpenAI Service**
- ✅ Enable: **Cross-geo processing and cross-geo storing** (if applicable)
- ✅ Enable: **Standalone Copilot experience** (Power BI admin portal)
- ✅ Enable: **Capacities can be designated as Fabric Copilot capacities**

### Data Sources

- At least one supported source with data
- **Read** permission on the data source
- **Write** permission is only required to modify semantic models or use *Prep for AI*

---

## 6. Creating a Data Agent

### Option A — From the Workspace

1. Navigate to your Fabric workspace.
2. Click **+ New Item** and search for **Fabric data agent**.
3. Provide a name and click **Create**.
4. In the **Setup** tab, add one or more data sources.
5. Select the tables/columns you want the agent to query using the checkboxes.
6. Write **agent instructions** (Markdown supported) to provide business context.
7. Add **example Q&A pairs** to improve accuracy on common questions.
8. Switch to the **Data** tab to test the agent with real questions.
9. Click **Publish** to share the agent with your colleagues.

### Option B — From a Lakehouse (Quick Start)

1. Open your Lakehouse in Fabric.
2. Click **Add to data agent** in the ribbon.
3. Choose **Create a new Data Agent** (auto-linked to your Lakehouse) or select an existing one.
4. You are taken directly to the Data Agent with your data source ready to query.

> **Tip:** Use the side-by-side **Data / Setup** tab view to iterate on instructions and test behavior without losing context.

---

## 7. Integrations

Data Agents are designed as interoperable building blocks. They expose public endpoints and can be consumed by:

| Platform | Use Case |
|---|---|
| **Microsoft Copilot Studio** | Build custom Copilots grounded in your Fabric data |
| **Azure AI Foundry** | Orchestrate Data Agents in multi-agent solutions |
| **Microsoft Teams** | Surface data insights directly in chat |
| **Microsoft 365 Copilot** | Query OneLake data from Word, Excel, Outlook, etc. |
| **VS Code (MCP Server)** | Consume the agent as a managed MCP server endpoint |
| **Custom Applications** | Integrate via public REST API endpoints |

---

## 8. Security & Governance

### Authentication

Data Agents use **Microsoft Entra ID**. No API keys or tokens are needed — Fabric handles authentication automatically.

### Data Access

- **Read-only** access enforced on all sources — the agent cannot write or modify data.
- **Least-privilege:** queries run under the requesting user's identity and permissions.
- Cross-tenant data via OneLake external sharing is supported; consumer tenant policies apply.

### Microsoft Purview Governance

| Policy | Behavior |
|---|---|
| DLP policies (Data Warehouse) | Can detect and restrict access to sensitive data |
| Access restriction policies (KQL DB, SQL DB, Warehouse) | Can prevent the agent from accessing classified assets |
| Sensitivity labels | Honored when processing queries |
| Outbound access | Subject to tenant network rules in the Fabric admin portal |

### Power BI Semantic Models

Interacting with a semantic model through a Data Agent requires only **Read** permission. Workspace roles (Member, Contributor) and Build permission are **not** required for agent interactions.

---

## 9. Best Practices

- **Write clear, domain-specific instructions** — the more context you give, the more accurate the answers.
- **Add example queries** for the most common questions your team will ask.
- **Only expose relevant tables and columns** — avoid noise from unused schemas.
- **Use Ontology** as a knowledge source to embed business rules and terminology.
- **Test iteratively** in the Data tab before publishing to end users.
- **Collect feedback** from colleagues and refine example queries regularly.
- **Enable Git integration** to version-control your agent configurations.
- **For large schemas (1,000+ tables)**, add instructions to help the agent prioritize the right tables.
- **Use Markdown instructions** for well-structured, readable agent guidance.

---

## 10. References

- [Create a Fabric Data Agent](https://learn.microsoft.com/fabric/data-science/how-to-create-data-agent) — Microsoft Learn
- [Data Agent Concepts](https://learn.microsoft.com/fabric/data-science/concept-data-agent) — Microsoft Learn
- [End-to-End Tutorial](https://learn.microsoft.com/fabric/data-science/data-agent-end-to-end-tutorial) — Microsoft Learn
- [What's New at Ignite 2025](https://blog.fabric.microsoft.com/en-us/blog/whats-new-for-fabric-data-agents-at-ignite-2025-unlocking-deeper-data-reasoning-and-seamless-ai-interoperability/) — Fabric Blog
- [Evolving Agentic Applications on Fabric](https://blog.fabric.microsoft.com/en/blog/evolving-agentic-applications-on-microsoft-fabric-from-automated-deployment-to-integrating-data-agents) — Fabric Blog
- [Configure your Data Agent](https://learn.microsoft.com/fabric/data-science/data-agent-configurations) — Microsoft Learn

---

*Microsoft Fabric Data Agent — Reference Guide · April 2026*
