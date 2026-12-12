# Hi, I’m Deepanshu 👋

**Software Engineer | Distributed Systems · Workflow Orchestration · Event-Driven Architecture · Conversational AI · .NET & Azure**

I have 3+ years of experience building cloud systems that need to keep working when things fail: durable workflows, retries, state management and observable integrations. I also enjoy explaining how they work, through docs, diagrams and demos.

📍 Gurugram, India · [LinkedIn](https://linkedin.com/in/deepanshu-singh-in) · [Email](mailto:deepanshu24.singh@gmail.com)

## 🤖 Featured AI project: Load Checker Bot

A conversational bot that lets users ask about flight loads in plain English, with no forms or fixed commands.

- **Understands the request:** I trained intent and entity models in Azure AI Language (CLU)
- **Extracts the details:** flight number, date, origin and destination
- **Fetches live data:** calls a REST API on Azure App Service
- **Answers with:** flight load, flight details and boarding priority

```mermaid
flowchart LR
    A[User question] --> B[Azure AI Language CLU]
    B -->|intent and entities| C[Load Checker Bot]
    C -->|API call| D[REST API on App Service]
    D -->|load, details, priority| C
    C --> E[Answer]
```

**Illustrative example** (made-up flight)

> “What’s the load on XY123 from Delhi to London tomorrow?”

| Entity | Value |
|---|---|
| Flight number | XY123 |
| Origin | Delhi |
| Destination | London |
| Date | Tomorrow |

`Azure AI Language` `CLU` `Azure App Service` `REST API`

*Built for a client, so the code is private.*

## Selected work

Built at Tata Consultancy Services for a UK-based international airline. The code is private.

| Project | What I built | Tech |
|---|---|---|
| HR workflow orchestration | 5 durable integrations for payroll and scheduling data, covering 600+ employees | Durable Functions, CQRS, Polly |
| Serverless integration platform | 4 scheduled interfaces with encrypted file delivery and failure alerts | Azure Functions, Table Storage, Logic Apps |
| Airport operations backend | APIs for near real-time flight data; one file transfer cut from a 4-hour SLA to under 15 minutes | ASP.NET, Cosmos DB, Redis |
| Secure APIs | Bag-drop validation (about 70% less manual intervention) and lounge access | .NET 6, API Management, Entra ID |
| Supplier document validation | About 40% fewer reconciliation errors across 200+ POs a month | Azure Functions, XML |
| Data platform migration | GraphQL middleware over a migrated passenger data application | Databricks, PostgreSQL, GraphQL |

## How my workflows handle failure

```mermaid
flowchart LR
    A[File arrives] --> B[Orchestrator]
    B --> C[Validate]
    C --> D[Persist]
    D --> E[Generate CSV]
    E --> F[Deliver and archive]
    B -. on failure .-> G[Retry and alert]
```

## Skills

- **Languages:** C#, JavaScript, SQL, Python (basic)
- **Frameworks:** .NET 8, ASP.NET Core, Entity Framework Core, React
- **Azure:** Functions, Durable Functions, API Management, App Service, Logic Apps, Key Vault, Application Insights
- **Data:** Cosmos DB, Redis, Azure SQL, PostgreSQL, Databricks
- **Security:** OAuth2, OpenID Connect, JWT, Microsoft Entra ID
- **Practices:** CI/CD with Azure DevOps, code reviews, API documentation with OpenAPI

## Publication and achievements

- 📄 Co-inventor of **CONNECT-X**, a React placement preparation portal used by 1,500 students (patent application published in India, March 2025)
- 🏆 InnoHacks Hackathon: top 30 of 300+ teams nationally, top 5 in the Web + AR category

## Education

B.Tech in Computer Science & Engineering, KIET Group of Institutions (2019–2023)
