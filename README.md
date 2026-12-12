# Hi, I’m Deepanshu 👋

**Software Engineer | Distributed Systems · Workflow Orchestration · Event-Driven Architecture · .NET & Azure**

I have 3+ years of experience building cloud systems that need to keep working when things fail: durable workflows, retries, state management and observable integrations. I also enjoy explaining how they work, through docs, diagrams and demos.

📍 Gurugram, India · [LinkedIn](https://linkedin.com/in/deepanshu-singh-in) · [Email](mailto:deepanshu24.singh@gmail.com)

## Selected work

Built at Tata Consultancy Services for a UK-based international airline. The code is private.

| Project | What I built | Tech |
|---|---|---|
| HR workflow orchestration | 5 durable integrations for payroll and scheduling data, covering 600+ employees | Durable Functions, CQRS, Polly |
| Serverless integration platform | 4 scheduled interfaces with encrypted file delivery and failure alerts | Azure Functions, Table Storage, Logic Apps |
| Airport operations backend | APIs for near real-time flight data; one file transfer cut from a 4-hour SLA to under 15 minutes | ASP.NET, Cosmos DB, Redis |
| Flight load chatbot | Natural-language requests connected to backend APIs | Azure AI Language (CLU) |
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
