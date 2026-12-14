# Harbans Singh Grewal

**I build AI systems and lead enterprise customer delivery from discovery through production.**

Technical Lead and Solutions Architect · Oslo, Norway · 12+ years in engineering · Open to international travel

[AI engineering](https://simplyharbans.github.io/ai-engineering/) · [Timbre demonstration](https://simplyharbans.github.io/timbre/) · [Full CV](https://simplyharbans.github.io/cv/) · [CV PDF](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf)

## Enterprise delivery

### Wallenius Wilhelmsen · Technical Lead, Equipment Management System (Cognizant Norge)

I lead solution design, sprint delivery and production release decisions, and take on Product Owner and Scrum Master responsibilities. I work with planners, business owners, engineers and QA to define data contracts and acceptance criteria. I took a forecasting rule that could count equipment too early back to business owners before implementation. When a schema change made rollback unsafe, I chose forward-only recovery.

#### Software Delivery Intelligence

Enterprise delivery needs continuity across sessions, trustworthy project context, clear authority to act and evidence that a change is ready. I architected and built **Software Delivery Intelligence**, the AI orchestration system I use for Wallenius Wilhelmsen EMS delivery.

I separated persistent project knowledge from task state and designed scoped coordinator, builder and independent reviewer roles with typed handoffs. Code-graph retrieval brings relevant dependencies into context. MCP connects repositories, Azure DevOps, pipelines, SQL and browser checks, with policies controlling tool execution.

I designed staged replay and integrity checks so a human release decision applies to the exact candidate reviewed. Read-back from the receiving system checks what actually ran. [See the voyage-schedule investigation for one applied example](https://simplyharbans.github.io/ai-engineering/#delivery-case).

### Widerøe / Norwegian · Lead Java Architect

I led Java and Spring Boot upgrades across airline booking, profile, payment and middleware platforms, led the Aurora Serverless migration, and delivered the SAP CDC identity migration with the Norwegian group team. I also built a Kotlin tool at Widerøe.

### Storebrand / SPP Technology · Backend Java Lead

I led the migration from IBM Integration Bus and MQ to Azure Data Factory. I built the Java relay from IBM MQ to Azure Service Bus and automated certificate management with Key Vault.

### JPMorgan Chase · Senior Full-Stack Engineer

I secured architecture, operations and finance approval for an infrastructure upgrade and coordinated six teams. Deployment time fell from **45 to 10 minutes**. Reusable reference-data services cut new-product onboarding from **three months to two weeks**. Parallel processing cut a **10,000-record workload from eight hours to two**.

## Timbre · Independent applied-AI demonstration

A fictional studio loses the reply after a musician approves a more expensive room. Timbre follows the original approval through booking recovery and checks the invoice against what the musician agreed to.

The public guest workflow uses synthetic cases stored in the browser. The authenticated, durable Spring workflow with Spring AI is available as runnable source. React and Angular show read-only snapshots. On 11 authored English and Norwegian enquiries, the larger model drafted five of six clear requests and withheld all five unsuitable ones. I retained rules and staff review.
