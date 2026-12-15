# Harbans Singh Grewal

I’m a **Technical Lead and Solutions Architect** in Oslo. I’ve built enterprise software since 2014. I own delivery end to end, from the first customer conversation to release. I design the software, lead the team, write code and check the result after launch.

I built [Software Delivery Intelligence](https://simplyharbans.github.io/ai-engineering/), a system that coordinates AI agents to investigate a request, build a change and check that the right software reached the customer. I own the release decision.

At JPMorgan Chase, I redesigned shared software so teams could add products by changing settings. New product setup time fell from **three months to two weeks**.

Open to senior roles in forward deployed engineering, applied AI and solutions architecture. **Based in Oslo, Norway. Available for short client visits and business trips. No relocation.**

**Demos** · [Studio](https://simplyharbans.github.io/workspace/#/demo) · [Port Call](https://simplyharbans.github.io/port-call/) · [Clearing Desk](https://simplyharbans.github.io/banking/) · **Browser instrument** · [The Arc of Remembering](https://simplyharbans.github.io/#sound)

[One-minute summary](https://simplyharbans.github.io/#overview) · [Portfolio](https://simplyharbans.github.io/) · [Stack by project](https://simplyharbans.github.io/#stack) · [CV](https://simplyharbans.github.io/cv/) · [Two-page PDF](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf?v=20261215-1b0643ac) · [Writing](https://simplyharbans.github.io/blog/) · [LinkedIn](https://www.linkedin.com/in/harbans-singh-grewal-19081991/)

## Enterprise delivery

### [Wallenius Wilhelmsen](https://simplyharbans.github.io/work/wallenius-wilhelmsen/) · Technical Lead & Solutions Architect

Through Cognizant Norge, I work directly with planners and lead Java, Spring Boot and Angular development on Azure. I own release and recovery decisions and take on Product Owner and Scrum Master responsibilities.

In [Software Delivery Intelligence](https://simplyharbans.github.io/ai-engineering/#lifecycle), a coordinator uses saved decisions, checkpoints and a code graph to assign each AI agent a specific task. Independent reviewers check the patch and regression tests. I use MCP tools to connect code changes with build results, SQL queries and browser checks. I verify that the running version matches the build I approved. The client implementation stays private.

### [Widerøe / Norwegian](https://simplyharbans.github.io/work/wideroe-norwegian/) · Lead Java Architect

With the Norwegian group team, I delivered the migration of Widerøe users to Norwegian using SAP Customer Data Cloud. I led upgrades from Java 8 to Java 21 and Spring Boot 2 to 3, migrated the database to Aurora Serverless v2 on AWS and built reusable Jenkins CI/CD pipelines and Kotlin tooling. I introduced Terraform, linked traces to logs with OpenTelemetry and Elastic, and used Playwright for regression testing.

### [Storebrand / SPP](https://simplyharbans.github.io/work/storebrand-spp/) · Backend Java Lead

I led the migration from IBM Integration Bus and MQ to Azure Data Factory through production testing. I built a Java service linking IBM MQ to Azure Service Bus and automated certificate management with Key Vault. I also wrote a Python tool to migrate Maven packages to GitHub Packages. [Try the migration exercise](https://simplyharbans.github.io/work/storebrand-spp/#migration-plan) to see how an independent team can keep going after an upload fails.

### [JPMorgan Chase](https://simplyharbans.github.io/work/jpmorgan-chase/) · Senior Full-Stack Engineer

I secured approval for an infrastructure upgrade and coordinated the migration across six teams. Deployment time fell from 45 to 10 minutes. On a separate workload, parallel processing cut the time for 10,000 records from eight hours to two.

## Public demos

These independent projects use fictional data.

### [Release simulator](https://simplyharbans.github.io/ai-engineering/#walkthrough)

A delayed message clears a newer hold. Two units look available when only one is. Order events by version, then [simulate a failed canary check](https://simplyharbans.github.io/ai-engineering/?logic=version&release=drift#walkthrough). One wrong forecast stops the rollout even when the right build is running.

[Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/decision.mjs) · [Replay a trace](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/ai-engineering) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/decision.test.mjs) · [Fictional music studio database example](https://simplyharbans.github.io/ai-engineering/#delivery-case)

### [Timbre Studio](https://simplyharbans.github.io/workspace/#/demo)

A musician agrees to NOK 540. The confirmation goes missing and both billing records show NOK 330. Recover the booking and verify the price.

- **Booking.** The [Java 21 service](https://github.com/SimplyHarbans/studio-schedule-approvals/tree/main/intake) uses Spring Boot and Spring Security. Spring AI uses one model for [drafting and blind review](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/main/java/studio/timbre/DraftService.java). Java verifies the supporting text. Staff approve requests.
- **Inference.** The public site shows [16 recorded traces](https://simplyharbans.github.io/studio-ai/). [Live inference](https://simplyharbans.github.io/studio-ai/#launch) runs only in your own private, authenticated instance.
- **Evaluation.** After fixing a CPU packaging issue, I revised the reviewer prompt. Matches rose from 4/8 to 6/8 on the same clear requests. [Both runs](https://github.com/SimplyHarbans/studio-schedule-approvals#what-the-live-container-actually-did) withheld all eight unsuitable requests. Two Norwegian requests still needed manual entry.
- **Verification.** Compare [React and Angular views of the same booking](https://simplyharbans.github.io/studio-workspace/). An [independent Python check](https://github.com/SimplyHarbans/timbre-acceptance/tree/master/workspace-review) recalculates the price and checks the timeline. [Reproduce a pass and a hold](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/workspace/evidence/acceptance) or [count distinct reservations in Kotlin](https://github.com/SimplyHarbans/submission-outcomes/tree/main/kotlin-review).

### [Port Call](https://simplyharbans.github.io/port-call/)

First-fit loads 48 containers across four of six shipments. The [optimiser](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/port-call/dispatch.mjs) fills all 50 spaces with three shipments. Withdraw a loading permit or retry a booking after a lost reply. [Tests check 729 assignments per scenario](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/dispatch.test.mjs).

### [Clearing Desk](https://simplyharbans.github.io/banking/) · Banking reconciliation

The statement and ledger both total **NOK 12,480**. Two errors cancel out. One entry is NOK 300 too high and another is NOK 300 too low.

I built this demo with synthetic data, independently of client work. Inspect the exceptions, request a correction and receive the corrected batch. Review the simulated close, export your decision and check it with the [independent Python verifier](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/banking).

[All 11 engineering components](https://simplyharbans.github.io/#projects) · [AI experiments](https://simplyharbans.github.io/lab/) · [Browser tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/workspace/evidence/guided-browser.cjs) · [CI](https://github.com/SimplyHarbans/simplyharbans.github.io/actions/workflows/portfolio.yml)

## Writing

[All 13 articles](https://simplyharbans.github.io/blog/) · [What can an onsite assistant see?](https://simplyharbans.github.io/blog/invisible-booking/) · [Measure review time](https://simplyharbans.github.io/blog/review-time/)

- **Releases** · [Independent review](https://simplyharbans.github.io/blog/missing-wheel/) · [Build identity](https://simplyharbans.github.io/blog/printed-ticket/) · [Rollback](https://simplyharbans.github.io/blog/partial-pickup/) · [Regression tests](https://simplyharbans.github.io/blog/one-good-run/)
- **Data** · [Identity checks](https://simplyharbans.github.io/blog/counts-match/) · [Equipment availability](https://simplyharbans.github.io/blog/availability/) · [Which source can you trust?](https://simplyharbans.github.io/blog/retrieval/)
- **AI** · [A passing health check, 16 timeouts](https://simplyharbans.github.io/blog/ready-but-unavailable/) · [What survives a model change?](https://simplyharbans.github.io/blog/model-change/) · [Project handover](https://simplyharbans.github.io/blog/delivery/)
- **Sound** · [Audio trim and context](https://simplyharbans.github.io/blog/first-note/)

I play handpan. In my three pieces for [The Arc of Remembering](https://simplyharbans.github.io/#sound), one motif opens in D Kurd, pulses in B Celtic minor and resolves in D major.
