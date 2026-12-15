# Harbans Singh Grewal

**Technical Lead & Solutions Architect** · Oslo, Norway

I work with customers, lead engineering teams and write code. I own release and recovery decisions. My 12+ years in enterprise software span logistics, aviation, insurance and banking.

Open to **Senior Forward Deployed Engineer**, applied AI and solutions architecture roles. Available for short client visits and business trips. No relocation.

[Portfolio](https://simplyharbans.github.io/) · [One-minute overview](https://simplyharbans.github.io/#overview) · [CV](https://simplyharbans.github.io/cv/) · [Two-page PDF](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf?v=20261215-062a1522) · [LinkedIn](https://www.linkedin.com/in/harbans-singh-grewal-19081991/)

[Three demos](#three-browser-demos) · [AI-assisted delivery](#ai-assisted-delivery) · [Engineering blog](https://simplyharbans.github.io/blog/) · [Play The Arc of Remembering](https://simplyharbans.github.io/#sound)

## Catching a failure before a customer reported it

I found missing records by comparing what one service sent with what the next one saved. I traced the failure and identified the correction. After release, I checked that new records arrived and kept the remaining message types open for separate verification.

In a separate investigation, I traced an inflated planning total to double counting, led the correction and verified the result on the screen planners use.

I architected and built **[Software Delivery Intelligence](https://simplyharbans.github.io/ai-engineering/)**. It coordinates AI agents across investigation, implementation and independent review. [Explore the design decisions](https://simplyharbans.github.io/ai-engineering/#architecture) or [read the enterprise case](https://simplyharbans.github.io/work/wallenius-wilhelmsen/).

### Reproduce the failure patterns

I built these independent examples with fictional studio records. The client code and data stay private.

| Try the investigation | What to look for | Code and tests |
| --- | --- | --- |
| [Six receipts, one missing booking](https://simplyharbans.github.io/ai-engineering/#integration) | A duplicate hides a lost booking. Compare a late message with an incomplete extract before trying a resend. | [Matcher](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/integration.mjs) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/integration.test.mjs) |
| [Eight hours reported, six sold](https://simplyharbans.github.io/ai-engineering/?delivery=missing&replays=2#room-hours) | A retry fixes the calendar but inflates the report. [Swapping two rooms](https://simplyharbans.github.io/ai-engineering/?delivery=swapped#room-hours) fools even the room totals. | [SQL](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/report.sql) · [SQLite cross-check](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/report-hours.test.mjs) |
| [The desk expects a band three hours early](https://simplyharbans.github.io/ai-engineering/#delivery-case) | A transaction commits two different times. Change the statement order, then check what another connection sees after rollback. | [Java and JDBC](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/test/java/studio/timbre/ScheduleExportTest.java) · [Test run](https://github.com/SimplyHarbans/studio-schedule-approvals/actions/runs/49462585782) |

## Selected work

My formal title at Cognizant Norge is Senior Software Engineer. My client roles since 2021 span shipping, aviation and insurance.

### [Wallenius Wilhelmsen](https://simplyharbans.github.io/work/wallenius-wilhelmsen/) · Technical Lead & Solutions Architect

I work with planners to define when they can promise equipment to a customer. I turn those rules into data contracts and acceptance tests. I lead architecture and delivery with Java, Spring Boot, Angular and Azure, and take on Product Owner and Scrum Master responsibilities.

### [Widerøe / Norwegian](https://simplyharbans.github.io/work/wideroe-norwegian/) · Lead Java Architect

With Norwegian’s team, I migrated Widerøe users to Norwegian’s sign-in platform using SAP Customer Data Cloud. I led the upgrades from Java 8 to 21 and Spring Boot 2 to 3, migrated MySQL to Aurora Serverless v2 and built reusable Jenkins pipelines. After the move, I resolved a slow lookup with an index, avoiding a read replica. [Check an account migration](https://simplyharbans.github.io/work/wideroe-norwegian/#identity-check).

### [Storebrand / SPP](https://simplyharbans.github.io/work/storebrand-spp/) · Backend Java Lead

I led the migration of an insurance data feed from IBM Integration Bus and MQ to Azure Data Factory, from design through production testing. Separately, I built a Java relay from IBM MQ to Azure Service Bus and automated certificate management. My Python tool migrated Maven packages to GitHub Packages in dependency order. [See which uploads can continue after a failure](https://simplyharbans.github.io/work/storebrand-spp/#migration-plan).

### [JPMorgan Chase](https://simplyharbans.github.io/work/jpmorgan-chase/) · Senior Software Engineer

I secured approval from architecture, operations and finance and coordinated a six-team migration that cut deployment time from 45 to 10 minutes. I made settlement instructions configurable, reducing product setup from three months to two weeks. I also cut a 10,000-record job from eight hours to two through parallel processing.

[Stack by project](https://simplyharbans.github.io/#stack) · [Earlier client work](https://simplyharbans.github.io/work/products-and-earlier-work/) · [Freelance products](https://simplyharbans.github.io/work/freelance-products/)

## AI-assisted delivery

In the [delivery workflow](https://simplyharbans.github.io/ai-engineering/#lifecycle), separate AI agents investigate, implement and review each change. I used the Model Context Protocol (MCP) to connect repositories, Azure DevOps builds, SQL queries and browser checks.

I used it from pull request through deployment to a test environment, checking the running version against the approved build. QA owns test sign-off and people approve releases.

[Try the fictional release exercise](https://simplyharbans.github.io/ai-engineering/#walkthrough). A late clearance hides a newer hold. Would you expand the rollout if the approved build produced [one wrong forecast](https://simplyharbans.github.io/ai-engineering/?logic=version&release=drift#walkthrough)?

[Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/decision.mjs) · [Replay a trace](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/ai-engineering) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/decision.test.mjs)

## Three browser demos

These independent projects use fictional data.

| Demo | What to try | How to check it |
| --- | --- | --- |
| [Timbre Studio](https://simplyharbans.github.io/workspace/#/demo) | Recover a lost confirmation and compare both NOK 330 billing records with the agreed NOK 540. | [Pass and hold](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/workspace/evidence/acceptance) · [Python checker](https://github.com/SimplyHarbans/timbre-acceptance/tree/master/workspace-review) |
| [Cargo Planner](https://simplyharbans.github.io/port-call/) | Start with four shipments carrying 48 containers. [Prioritise machinery](https://simplyharbans.github.io/port-call/?goal=orders&priority=B2#manifest). The totals stay the same, but [five assignments change](https://simplyharbans.github.io/blog/cargo-priority/). | [Optimiser](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/port-call/dispatch.mjs) · [729 assignments per scenario](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/dispatch.test.mjs) |
| [Clearing Desk](https://simplyharbans.github.io/banking/) | Find two offsetting NOK 300 errors in a batch that balances at NOK 12,480. | [Verify the decision in Python](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/banking) |

### Spring AI in Timbre Studio

My [authenticated Java 21 service](https://github.com/SimplyHarbans/studio-schedule-approvals/tree/main/intake) uses one model for [drafting and blind review](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/main/java/studio/timbre/DraftService.java). Staff approve bookings.

After [fixing a CPU packaging issue](https://simplyharbans.github.io/blog/ready-but-unavailable/), I revised the reviewer prompt. Correct drafts rose from **4/8 to 6/8** on the clear requests used for tuning. [Both working runs](https://github.com/SimplyHarbans/studio-schedule-approvals#what-the-live-container-actually-did) withheld all eight unsuitable requests. Two Norwegian requests still needed manual entry.

[Inspect 16 recorded traces](https://simplyharbans.github.io/studio-ai/) · [Run inference privately](https://simplyharbans.github.io/studio-ai/#launch) · [Compare React and Angular](https://simplyharbans.github.io/studio-workspace/) · [Count bookings in Kotlin](https://github.com/SimplyHarbans/submission-outcomes/tree/main/kotlin-review)

[All components](https://simplyharbans.github.io/#projects) · [Browser tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/workspace/evidence/guided-browser.cjs) · [CI](https://github.com/SimplyHarbans/simplyharbans.github.io/actions/workflows/portfolio.yml) · [AI experiments](https://simplyharbans.github.io/lab/)

The [cross-repository test](https://github.com/SimplyHarbans/timbre-studio/blob/main/verify_portfolio.py) follows one fictional shift through booking, billing and independent review. It checks that three activity records represent one reservation and that a one-øre error blocks the invoice.

I play handpan. In [The Arc of Remembering](https://simplyharbans.github.io/#sound), one motif moves through D Kurd, B Celtic minor and D major.
