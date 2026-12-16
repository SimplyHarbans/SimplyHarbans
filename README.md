# Harbans Singh Grewal

**Technical Lead & Solutions Architect** · Oslo, Norway

I architected and built **[Software Delivery Intelligence](https://simplyharbans.github.io/ai-engineering/)**. Its AI agents found and resolved multiple integration failures while every service health check was green. I lead engineering teams from customer discovery through production release and recovery. My 12+ years span logistics, aviation, insurance and banking.

Open to **Senior Forward Deployed Engineer**, applied AI and solutions architecture roles. Available for EU/UK client visits and business trips. No relocation.

[Portfolio](https://simplyharbans.github.io/) · [One-minute overview](https://simplyharbans.github.io/#overview) · [CV](https://simplyharbans.github.io/cv/) · [Two-page PDF](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf?v=20261215-e064143a) · [LinkedIn](https://www.linkedin.com/in/harbans-singh-grewal-19081991/)

[Three demos](#three-browser-demos) · [Agent architecture](#how-i-designed-the-agents) · [Engineering blog](https://simplyharbans.github.io/blog/) · [Play The Arc of Remembering](https://simplyharbans.github.io/#sound)

## Try a release decision

[**The approved build is running. Would you expand the rollout?**](https://simplyharbans.github.io/ai-engineering/?gate=wrong#release-check)

A planner can promise one unit. The new forecast also shows one. Compare the actual equipment, then try [a response from the previous page](https://simplyharbans.github.io/ai-engineering/?gate=stale#release-check). The examples are fictional and run in your browser.

[Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/release.mjs) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/sdi.test.mjs) · [Run the focused suite](https://github.com/SimplyHarbans/simplyharbans.github.io#review-the-engineering-in-five-minutes)

## What a green dashboard missed

My agents compared what each system sent with what the next one saved across **13 integration paths**. Updates to existing bookings made the dashboard look healthy while new bookings were being rejected. The agents caught the problem before a customer reported it and uncovered gaps in schedules and tracking. I led the response with partner teams and verified that new bookings reached the right voyages.

| What I owned | What changed |
| --- | --- |
| [A fix from diagnosis through QA](https://simplyharbans.github.io/work/wallenius-wilhelmsen/#section-2) | A second update hid a stale arrival time. My agents traced the first failure to a pending JPA write and fixed the order of operations. I verified the stored result and reviewed the regression test. QA confirmed the fix. |
| [Production releases](https://simplyharbans.github.io/work/wallenius-wilhelmsen/#section-3) | I authorised four changes across two hotfixes. New schedule updates preserved both voyages at a shared stop. A second fix removed double counting on the planning screen. |
| [Forecast performance](https://simplyharbans.github.io/work/wallenius-wilhelmsen/#section-4) | We reduced a regional API request from about two minutes to **2.9 seconds on Test data**. All 69,888 weekly values matched. |
| [Independent AI review](https://simplyharbans.github.io/ai-engineering/#independent-review) | After **4,857 checks passed**, an independent agent found two defects in my delivery system. It could accept an earlier page’s response or a retry after its deadline. I held the release until a fresh review confirmed both fixes. |

[Explore the architecture](https://simplyharbans.github.io/ai-engineering/#architecture) · [Read the client case](https://simplyharbans.github.io/work/wallenius-wilhelmsen/) · [See how a missed defect changed future reviews](https://simplyharbans.github.io/ai-engineering/#fieldwork)

### Reproduce the failure patterns

These demonstrations use fictional records. Client code and data stay private.

| Try the investigation | What to look for | Code and tests |
| --- | --- | --- |
| [Two routes share one stop](https://simplyharbans.github.io/ai-engineering/#route-review) | Compare the operator rows. Reverse the updates, choose **Stop + route**, then [test a rollback](https://simplyharbans.github.io/ai-engineering/?key=route&first=west&writer=rollback#route-recovery). | [Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/routes.mjs) · [36 SQLite comparisons](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/routes.test.mjs) |
| [Six receipts, one missing booking](https://simplyharbans.github.io/ai-engineering/#integration) | A duplicate hides a lost booking. Compare a late message with an incomplete extract before trying a resend. | [Matcher](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/integration.mjs) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/integration.test.mjs) |
| [Eight hours reported, six sold](https://simplyharbans.github.io/ai-engineering/?delivery=missing&replays=2#room-hours) | A retry fixes the calendar but inflates the report. [Swapping two rooms](https://simplyharbans.github.io/ai-engineering/?delivery=swapped#room-hours) fools even the room totals. | [SQL](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/report.sql) · [SQLite cross-check](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/report-hours.test.mjs) |
| [The desk expects a band three hours early](https://simplyharbans.github.io/ai-engineering/#delivery-case) | A transaction commits two different times. Change the statement order, then check what another connection sees after rollback. | [Java and JDBC](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/test/java/studio/timbre/ScheduleExportTest.java) · [Test run](https://github.com/SimplyHarbans/studio-schedule-approvals/actions/runs/49462585782) |

## Selected work

My formal title at Cognizant Norge is Senior Software Engineer. My client roles since 2021 span shipping, aviation and insurance.

### [Wallenius Wilhelmsen](https://simplyharbans.github.io/work/wallenius-wilhelmsen/) · Technical Lead & Solutions Architect

I lead the Java, Angular and Azure platform that planners use to manage equipment across ports and voyages. I turned planning workbooks into forecast contracts and tests, defined the delivery standard and assessed application and cloud security. I take on Product Owner and Scrum Master responsibilities alongside architecture and release leadership.

### [Widerøe / Norwegian](https://simplyharbans.github.io/work/wideroe-norwegian/) · Lead Java Architect

With Norwegian’s team, I migrated Widerøe users to Norwegian’s sign-in platform using SAP Customer Data Cloud. I led the upgrades from Java 8 to 21 and Spring Boot 2 to 3, migrated MySQL to Aurora Serverless v2 and built reusable Jenkins pipelines. After the move, I resolved a slow lookup with an index, avoiding a read replica. [Check an account migration](https://simplyharbans.github.io/work/wideroe-norwegian/#identity-check).

### [Storebrand / SPP](https://simplyharbans.github.io/work/storebrand-spp/) · Backend Java Lead

I led the migration of an insurance data feed from IBM Integration Bus and MQ to Azure Data Factory, from design through production testing. Separately, I built a Java relay from IBM MQ to Azure Service Bus and automated certificate management. My Python tool migrated Maven packages to GitHub Packages in dependency order. [See which uploads can continue after a failure](https://simplyharbans.github.io/work/storebrand-spp/#migration-plan).

### [JPMorgan Chase](https://simplyharbans.github.io/work/jpmorgan-chase/) · Senior Full-Stack Engineer

I secured approval from architecture, operations and finance for an upgrade across six teams with more than 300 developers. I coordinated the migration and deployment time fell from 45 to 10 minutes. I made settlement instructions configurable, reducing product setup from three months to two weeks. I also cut a 10,000-record job from eight hours to two through parallel processing.

[Stack by project](https://simplyharbans.github.io/#stack) · [Earlier client work](https://simplyharbans.github.io/work/products-and-earlier-work/) · [Freelance products](https://simplyharbans.github.io/work/freelance-products/)

## How I designed the agents

In the [delivery workflow](https://simplyharbans.github.io/ai-engineering/#lifecycle), separate AI agents investigate, implement and review each change. I used the Model Context Protocol (MCP) to connect repositories, Azure DevOps builds, SQL queries and browser checks.

I separated project knowledge and permissions from model sessions. A coordinator uses a code dependency graph to divide work across agents. Each change has one writer. A replacement session checks the current source against the last decision before it resumes.

The system handles implementation, pull requests and Test deployment. An independent reviewer derives the expected outcome from the customer’s rule. A new patch requires a new review. QA owns test sign-off. I authorise production changes and verify the running build and the business result.

[Try the fictional release exercise](https://simplyharbans.github.io/ai-engineering/#walkthrough). A late clearance hides a newer hold. Would you expand the rollout if the approved build produced [one wrong forecast](https://simplyharbans.github.io/ai-engineering/?logic=version&release=drift#walkthrough)?

[Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/decision.mjs) · [Replay a trace](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/ai-engineering) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/decision.test.mjs)

## Three browser demos

These independent projects use fictional data.

| Demo | What to try | How to check it |
| --- | --- | --- |
| [Timbre Studio](https://simplyharbans.github.io/workspace/#/demo) | Recover a lost confirmation without booking twice. [Change either amount](https://simplyharbans.github.io/engineering/#microfrontends) to see how two matching records can hide a NOK 210 undercharge. | [Pass and hold](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/workspace/evidence/acceptance) · [Python checker](https://github.com/SimplyHarbans/timbre-acceptance/tree/master/workspace-review) |
| [Cargo Planner](https://simplyharbans.github.io/port-call/) | Start with four shipments carrying 48 containers. [Prioritise machinery](https://simplyharbans.github.io/port-call/?goal=orders&priority=B2#manifest). The totals stay the same, but [five assignments change](https://simplyharbans.github.io/blog/cargo-priority/). | [Optimiser](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/port-call/dispatch.mjs) · [729 assignments per scenario](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/dispatch.test.mjs) |
| [Clearing Desk](https://simplyharbans.github.io/banking/) | Find two offsetting NOK 300 errors in a batch that balances at NOK 12,480. | [Verify the decision in Python](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/banking) |

### Spring AI in Timbre Studio

My [authenticated Java 21 service](https://github.com/SimplyHarbans/studio-schedule-approvals/tree/main/intake) uses one model for [drafting and blind review](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/main/java/studio/timbre/DraftService.java). Staff approve bookings.

After [fixing a CPU packaging issue](https://simplyharbans.github.io/blog/ready-but-unavailable/), I revised the reviewer prompt. Correct drafts rose from **4/8 to 6/8** on the clear requests used for tuning. [English rose from 3/4 to 4/4 and Norwegian from 1/4 to 2/4](https://simplyharbans.github.io/studio-ai/#language-results). [Both working runs](https://github.com/SimplyHarbans/studio-schedule-approvals#what-the-live-container-actually-did) withheld all eight unsuitable requests. I kept manual review because two clear Norwegian requests still needed staff entry.

[Inspect 16 recorded traces](https://simplyharbans.github.io/studio-ai/) · [Run inference privately](https://simplyharbans.github.io/studio-ai/#launch) · [Compare React and Angular](https://simplyharbans.github.io/studio-workspace/) · [Count bookings in Kotlin](https://github.com/SimplyHarbans/submission-outcomes/tree/main/kotlin-review)

[All components](https://simplyharbans.github.io/#projects) · [Browser tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/workspace/evidence/guided-browser.cjs) · [CI](https://github.com/SimplyHarbans/simplyharbans.github.io/actions/workflows/portfolio.yml) · [AI experiments](https://simplyharbans.github.io/lab/)

The [cross-repository test](https://github.com/SimplyHarbans/timbre-studio/blob/main/verify_portfolio.py) follows one fictional shift through booking, billing and independent review. It checks that three activity records represent one reservation. A difference of **NOK 0.01** puts the invoice on hold. [Compare the recorded results](https://simplyharbans.github.io/decision-study/?case=invoice) or [inspect the price checks](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/invoice-review.test.mjs).

I play handpan. In [The Arc of Remembering](https://simplyharbans.github.io/#sound), one motif moves through D Kurd, B Celtic minor and D major.
