[![Harbans Singh Grewal · Forward deployed engineering · Technical Lead and Solutions Architect · Oslo](studio.webp)](https://simplyharbans.github.io/)

**I lead enterprise software delivery from the first conversation with a customer to the production release.**

My work spans **Wallenius Wilhelmsen**, **Widerøe / Norwegian**, **Storebrand / SPP Technology** and **JPMorgan Chase**.

12+ years in engineering · Oslo, Norway · Available for international on-site delivery

[**Portfolio**](https://simplyharbans.github.io/) · [**Full CV**](https://simplyharbans.github.io/cv/) · [**CV (PDF)**](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf) · [**Try Timbre**](https://simplyharbans.github.io/workspace/) · [**AI evaluation**](https://simplyharbans.github.io/desk/#ai) · [LinkedIn](https://www.linkedin.com/in/harbans-singh-grewal-19081991/)

## Wallenius Wilhelmsen

**Technical Lead · Equipment management · Cognizant Norge**

I lead customer discovery, solution architecture, product and sprint delivery, and production release decisions for equipment management. I work directly with planners, business owners, engineers and QA: shaping requirements and acceptance criteria, defining data contracts, analysing security and integration risks, and taking the work through implementation and release. I also perform Product Owner and Scrum Master responsibilities.

I’ve worked at Cognizant Norge since 2021, where I also contribute to solution proposals and hiring.

**When is equipment actually available?** While defining a forecast with planners, I found a rule that could count equipment too early. I brought the data contract back to business owners before the team built against it.

**What if rollback is unsafe?** A schema change meant the previous application version was no longer a safe fallback. I chose forward-only recovery. I also established CI/CD standards for validation, review, promotion and release verification.

### Software Delivery Intelligence

I designed and built a **multi-agent system for enterprise delivery**. It coordinates investigation, implementation and review. Project knowledge and task state persist across sessions. A code graph connects related services. MCP connects the agents to repositories, Azure DevOps, pipelines, databases and the browser.

I define scoped delegation, coordinator/builder/reviewer responsibilities, checkpoints and staged patch verification. I set the acceptance criteria and own the release decision. For stale voyage-schedule data, I directed an investigation that isolated ORM flush ordering before a SQL merge, checked the failing-before/passing-after regression test and reviewed the database comparison. The team merged my pull request.

[Explore the complete engagement and SDI architecture](https://simplyharbans.github.io/work/wallenius-wilhelmsen/).

## Widerøe / Norwegian

**Lead Java Architect · Airline platforms**

I led the modernisation of booking, profile, payment and middleware platforms, including Java 8 to 21, Spring Boot 2 to 3 and Jakarta EE.

I led the move to Aurora Serverless, introduced Terraform and delivered the SAP CDC identity migration with the Norwegian group team. I designed reusable release pipelines, connected tests to traces with OpenTelemetry, mentored engineers and built a **Kotlin tool at Widerøe**.

## Storebrand / SPP Technology

**Backend Java Lead · Azure integration**

I led an integration migration from IBM Integration Bus and MQ to Azure Data Factory through production testing. I built the Java relay from IBM MQ to Azure Service Bus and automated certificate management with Key Vault.

I also built Python tooling to migrate Maven artifacts in dependency order, with parallel uploads and retries, and created reusable GitHub Actions workflows.

## JPMorgan Chase

**Senior Full-Stack Engineer · Account management and reference data · India**

- **Deployments fell from 45 to 10 minutes.** I secured architecture, operations and finance approval and coordinated six teams.
- **Product onboarding fell from three months to two weeks.** I made reference-data services reusable and configurable.
- **Processing 10,000 records fell from eight hours to two.** I parallelised the workload.

I also extracted collateral workflows from a monolith into microservices, shaped requirements with end users and product owners, mentored engineers and supported production releases and severity-one fixes.

[Read the architecture behind the outcomes](https://simplyharbans.github.io/work/jpmorgan-chase/).

## SAS Cargo & TUI UK

I translated customer requirements into Angular and Spring logistics workflows at **SAS Cargo** and built Java services for a shared booking platform at **TUI UK**.

My freelance work includes educator and administrator workflows for lesson scheduling and personalisation at **Characterdaily** in the US, using React/Redux, Spring Boot, Spring Security, MongoDB, Redis and AWS EKS. At **Vowels Technology & Services** in India, I delivered inventory, order, customer and payment management with React, Spring Boot, PostgreSQL, AWS Elastic Beanstalk and PayPal.

[Explore the products and earlier work](https://simplyharbans.github.io/work/products-and-earlier-work/).

<details>
<summary><strong>Engineering stack and credentials</strong></summary>

- **Applied AI** · Multi-agent orchestration, MCP, code retrieval, persistent state, evaluation and runtime verification.
- **Applications** · Java, Kotlin, Spring Boot, Spring Security, Python, TypeScript, JavaScript, Angular, React and Redux.
- **Data and integration** · SQL, PostgreSQL, MongoDB, Redis, Kafka, IBM MQ, Azure Service Bus and enterprise APIs.
- **Cloud and delivery** · Azure Container Apps, Azure SQL, Key Vault, Azure DevOps, AWS IAM, Aurora, EKS, Elastic Beanstalk, Docker, Kubernetes, Terraform, Jenkins, CodeDeploy, Flyway, SonarQube, GitHub Actions, Elastic 8 and OpenTelemetry.
- **Education** · B.E. in Computer Science and Engineering, 2013. OpenAI ChatGPT Solutions Practitioner, October 2026 to October 2027.

</details>

## Timbre · An independent studio project

I play handpan and tongue drums. I built [Timbre](https://github.com/SimplyHarbans/timbre-studio) around a question I’d ask before carrying an instrument across town. **The studio went quiet just after I approved a more expensive room. Am I booked, and will I pay twice?**

[**Open the studio workspace**](https://simplyharbans.github.io/workspace/) · [Watch the earlier staff flow](https://simplyharbans.github.io/desk/staff/) · [Read the product brief](https://simplyharbans.github.io/timbre/) · [Download the earlier Python pilot](https://simplyharbans.github.io/Timbre.zip) · [Play the handpan](https://simplyharbans.github.io/#sound)

**Operate a shift.** The new workspace manages several requests through reviewed intake, a server-priced offer, recorded musician approval, booking, invoice reconciliation and sign-off. Its runnable Spring edition uses authenticated sessions, server-owned case history, revision checks and a file-backed SQL database. The public guest edition saves fictional cases in the browser.

**The delivery problem.** The calendar confirms Cedar at NOK 540 while the billing register and invoice still agree on NOK 330. A comparison between those two records passes. I check them against the last offer the musician approved, then carry the same booking ID through recovery and sign-off.

- **[Review the AI decision](https://simplyharbans.github.io/desk/#ai).** I compared two local models on 11 English and Norwegian requests. The larger model correctly drafted five of six clear requests. The tuned rules handled all six. Those are results from a small synthetic comparison. The new [Spring Security and Spring AI 2.1 staff workflow](https://github.com/SimplyHarbans/studio-schedule-approvals/tree/main/intake) runs locally, with optional AI interpretation and mandatory review before a request enters the workflow.
- **[Check a completed case](https://github.com/SimplyHarbans/timbre-acceptance/tree/master/workspace-review).** Export the saved case. An independent Python check derives the room price and checks the approval, booking and financial result. Earlier desk exports retain their separate checker.
- **[Follow Cedar from React to Angular](https://simplyharbans.github.io/studio-workspace/).** React 19 presents the booking and Angular 21 checks its finance snapshot. The microfrontends build independently and either can run on its own. Their snapshot views are read-only.
- **Recover the original booking.** Python and SQLite commit the receipt with the reservation. [Kotlin](https://github.com/SimplyHarbans/submission-outcomes/tree/main/kotlin-review) checks why three confirmation events represent one booking.
- **[Would you release this change?](https://simplyharbans.github.io/decision-study/)** Two records can agree on the wrong price. [TypeScript](https://github.com/SimplyHarbans/timbre-invoice-review) compares the rows. [Python](https://github.com/SimplyHarbans/timbre-acceptance) checks the approved terms independently.
- **[Audit the register with SQL](https://github.com/SimplyHarbans/timbre-studio/blob/main/sql-proof/reconcile.sql).** Join the recorded quote, receipt and invoice. Find an overcharge or a missing row after a retry.
- **Review a move.** [React](https://github.com/SimplyHarbans/studio-schedule-review) prepares a proposal. [Java](https://github.com/SimplyHarbans/studio-schedule-approvals) checks it against a separate report. A companion Spring Security exercise enforces two-person approval.
- **Decide when AI should defer to staff.** [Change the penalty for a missed escalation](https://simplyharbans.github.io/engineering/#routing-cost) and compare three approaches on 24 synthetic English and Norwegian messages.

[Browse by technology](https://simplyharbans.github.io/#projects) · [Run eight projects together](https://github.com/SimplyHarbans/timbre-studio/blob/main/verify_portfolio.py)

[Room conflicts](https://github.com/SimplyHarbans/room-conflict-checker) · [Stale availability](https://github.com/SimplyHarbans/room-availability-cache) · [Venue geometry](https://github.com/SimplyHarbans/room-outline-validator)

Timbre is a public demonstration with fictional records. It makes no real bookings or payments.
