[![Harbans Singh Grewal · Forward deployed engineering · Technical lead and solutions architect in Oslo](studio.webp)](https://simplyharbans.github.io/)

**12+ years in engineering · Enterprise AI & integration · Oslo, Norway · Available for on-site delivery and international travel**

I lead software delivery with the people who run the operation. In logistics, that means sitting with planners to decide when a piece of equipment actually becomes available, turning that decision into a data contract, and owning the production release.

At **Cognizant Norge**, I lead client engagements as a technical lead and solutions architect. I also contribute to proposals, hiring and mentoring.

[**Explore my portfolio**](https://simplyharbans.github.io/) · [Try Timbre](https://simplyharbans.github.io/#timbre) · [LinkedIn](https://www.linkedin.com/in/harbans-singh-grewal-19081991/)

## Software Delivery Intelligence

I designed and built a **multi-agent system for enterprise software delivery**. It coordinates investigation, implementation and review. Persistent project knowledge, task state and code-graph retrieval let work resume across sessions. Structured tools and MCP connect the agents to source repositories, Azure DevOps, pipelines, databases and browser checks.

I set the acceptance criteria and decide whether the evidence supports the change. In one scheduling investigation, I directed agents to reproduce a delayed update. A regression test failed on the original code and passed on the fix. I reviewed the database comparison and raised the pull request that was merged.

## Three results at JPMorgan Chase

As a senior full-stack engineer in India, I worked with product owners, end users and production teams on account management and reference data.

| Outcome | What changed |
| --- | --- |
| **45 min → 10 min** per deployment | I secured approval from architecture, operations and finance and coordinated the infrastructure migration across six teams. |
| **3 months → 2 weeks** to onboard a product | I made reference-data services reusable and configurable across products. |
| **8 hours → 2 hours** for 10,000 records | I parallelised processing. I also extracted collateral workflows from a monolith into microservices. |

## Decisions I owned

### Wallenius Wilhelmsen · Technical Lead

I own solution design, sprint delivery and production release decisions for equipment management, with Product Owner and Scrum Master responsibilities. I work with planners, engineers and QA across bookings, maintenance, forecasts and voyage schedules.

During forecast design I caught a rule that could count equipment too early and took the decision back to business owners before implementation. On a release where a schema change made rollback unsafe, I chose forward-only recovery.

**Java 17 · Spring Boot 3 · Angular 17 · Azure Container Apps · Azure SQL · Key Vault · Azure DevOps**

### Widerøe / Norwegian · Lead Java Architect

I led the modernisation of airline booking, profile, payment and middleware platforms. We moved from Java 8 to 21, Spring Boot 2 to 3 and Jakarta EE. I led the move to Aurora Serverless, introduced Terraform and delivered the SAP CDC identity migration with the Norwegian group team.

I designed reusable application and database release pipelines, connected tests to traces, mentored engineers, QA and DevOps colleagues, and built a **Kotlin** tool at Widerøe.

**Java · Kotlin · AWS IAM · Aurora Serverless · Terraform · Jenkins · CodeDeploy · Flyway · SonarQube · Elastic 8 · OpenTelemetry**

### Storebrand / SPP Technology · Backend Java Lead

I led a migration from IBM Integration Bus and MQ to Azure Data Factory through production testing. I built the Java relay from IBM MQ to Azure Service Bus, automated certificate management with Key Vault and wrote Python tooling that migrated Maven artifacts in dependency order with parallel uploads and retries.

**Java · Python · Azure Data Factory · Service Bus · Key Vault · GitHub Actions**

<details>
<summary><strong>Full-stack products, earlier clients and wider stack</strong></summary>

- **Characterdaily, USA** – Lesson scheduling, notifications and personalisation for educators. React, Redux, Spring Boot, MongoDB, Redis and AWS EKS.
- **Vowels, India** – Inventory, orders and payments. React, Spring Boot, PostgreSQL, AWS Elastic Beanstalk and PayPal.
- **SAS Cargo and TUI UK** – Angular and Spring logistics workflows and Java services for holiday bookings.
- **Across projects** – TypeScript, JavaScript, SQL, Kafka, messaging, enterprise APIs, Docker, Kubernetes and CI/CD.
- **Credentials** – OpenAI ChatGPT Solutions Practitioner, October 2026 to October 2027. B.E. in Computer Science and Engineering, 2013.

</details>

## Timbre · A rehearsal studio under pressure

I play handpan and tongue drums. I built [**Timbre**](https://github.com/SimplyHarbans/timbre-studio) around a question a musician cares about. If the studio goes quiet just after I approve a more expensive room, do I have a booking, and will I pay twice?

[**Try it at the desk**](https://simplyharbans.github.io/#timbre) · [Download the pilot and checks](https://simplyharbans.github.io/Timbre.zip) · [Play a D Kurd handpan](https://simplyharbans.github.io/#sound)

- **Recover a booking.** The Python and SQLite service persists the booking and receipt together. Retry after an interrupted confirmation and compare the IDs.
- **Check the bill.** [TypeScript reconciliation](https://github.com/SimplyHarbans/timbre-invoice-review) compares the booking and invoice. [Python acceptance checks](https://github.com/SimplyHarbans/timbre-acceptance) catch cases where both agree on the wrong price.
- **Review a change.** [React](https://github.com/SimplyHarbans/studio-schedule-review) prepares a proposed move. [Java](https://github.com/SimplyHarbans/studio-schedule-approvals) checks it against a separately supplied report. A companion Spring Security example enforces two-person approval.
- **Evaluate the model.** The [bilingual routing experiment](https://github.com/SimplyHarbans/timbre-studio/tree/main/routing) makes missed escalations and extra staff work visible. Suggestions cannot commit a booking.

[Room conflicts](https://github.com/SimplyHarbans/room-conflict-checker) · [Stale availability](https://github.com/SimplyHarbans/room-availability-cache) · [Venue geometry](https://github.com/SimplyHarbans/room-outline-validator) · [Distinct outcomes](https://github.com/SimplyHarbans/submission-outcomes)

Timbre uses fictional data. The public projects are independent of my client work.
