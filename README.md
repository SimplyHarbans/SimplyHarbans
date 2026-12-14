# Harbans Singh Grewal

**Technical Lead & Solutions Architect · Oslo, Norway · Forward deployed engineering**

I bring 12+ years of enterprise engineering to the delivery of the Equipment Management System at **Wallenius Wilhelmsen**. As Technical Lead and Solutions Architect, I work directly with planners, lead Java, Angular and Azure engineering, and own hotfix and recovery decisions.

I architected and built **[Software Delivery Intelligence](https://simplyharbans.github.io/ai-engineering/)**, an end-to-end multi-agent system for this work. It connects requirements and engineering context to implementation, independent review, human release decisions and runtime verification.

[Follow a change across six stages](https://simplyharbans.github.io/ai-engineering/#lifecycle) · [Challenge a release decision](https://simplyharbans.github.io/ai-engineering/#release-check) · [Inspect a merged Java fix](https://simplyharbans.github.io/ai-engineering/#delivery-case)

[Portfolio](https://simplyharbans.github.io/) · [Enterprise AI](https://simplyharbans.github.io/ai-engineering/) · [Engineering blog](https://simplyharbans.github.io/blog/) · [CV](https://simplyharbans.github.io/cv/) · [Two-page PDF](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf?v=20261214-057eb18e)

## Run the engineering examples

| Start here | What to challenge | Follow the implementation |
| --- | --- | --- |
| [Authenticated Spring AI console](https://simplyharbans.github.io/studio-ai/) | Inspect 16 recorded traces or launch a private instance to compare a booking and a cancellation with a live model. | [Java orchestrator](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/main/java/studio/timbre/DraftService.java) · [Evaluation gate](https://github.com/SimplyHarbans/studio-schedule-approvals/tree/main/intake/checks/live) |
| [Timbre Studio](https://simplyharbans.github.io/workspace/#/demo) | Compare English and Norwegian drafts, lose a booking reply and reconcile the bill against the agreement. | [Spring service](https://github.com/SimplyHarbans/studio-schedule-approvals/tree/main/intake) · [React and Angular](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/studio-workspace/source) · [Python acceptance](https://github.com/SimplyHarbans/timbre-acceptance/tree/master/workspace-review) |
| [Port Call](https://simplyharbans.github.io/port-call/) | Allocate six shipments, change the objective, then withdraw a loading permit. | [Optimiser](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/port-call/dispatch.mjs) · [Exhaustive comparison](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/dispatch.test.mjs) |
| [AI experiments](https://simplyharbans.github.io/lab/) | Try a stale cache hit, a misleading memo and a position-sensitive judge. | [Evaluation logic](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/lab/model.mjs) · [Release review](https://simplyharbans.github.io/lab/#release) |

Studio and Port Call use synthetic data in the browser. The private Java 21 service runs Spring Security, Spring AI and Ollama on CPU. A separate reviewer reads the enquiry without seeing the first proposal. Staff retain approval authority.

## How I verify a change

[Playwright](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/workspace/evidence/guided-browser.cjs) drives a rehearsal through approval, interrupted confirmation, retry and billing. A [separate check](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/scripts/verify_exports.py) takes the actual export, then changes all three billing amounts. The verifier must accept the original and hold the altered case.

[Reproduce the verdicts](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/workspace/evidence/acceptance) · [Inspect CI](https://github.com/SimplyHarbans/simplyharbans.github.io/actions/workflows/portfolio.yml) · [Explore all 11 components](https://simplyharbans.github.io/#projects) · [Read the engineering field guide](https://simplyharbans.github.io/field-guide/)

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

## Outside engineering

I play handpan and explore the space between sound and silence in The Arc of Remembering. [Play three tunings in your browser](https://simplyharbans.github.io/#sound).
