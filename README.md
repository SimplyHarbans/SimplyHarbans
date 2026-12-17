# Harbans Singh Grewal

**Technical Lead & Solutions Architect** · Oslo, Norway · 12+ years in software

I architected and built **[Software Delivery Intelligence](https://simplyharbans.github.io/ai-engineering/)**. Its AI agents found and resolved multiple integration failures while every service health check was green. I lead teams from the first conversation with a customer through release and recovery.

Open to **Senior Forward Deployed Engineer**, applied AI and solutions architecture roles. Available for EU/UK client visits and business trips. No relocation.

[Portfolio](https://simplyharbans.github.io/) · [One-minute overview](https://simplyharbans.github.io/#overview) · [CV](https://simplyharbans.github.io/cv/) · [Two-page PDF](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf?v=20261215-e064143a) · [LinkedIn](https://www.linkedin.com/in/harbans-singh-grewal-19081991/)

## What a green dashboard missed

**New bookings were failing.** Updates to existing bookings made the dashboard look healthy. My agents compared what each system sent with what the next one saved across [13 integration paths](https://simplyharbans.github.io/ai-engineering/#fieldwork). They caught the problem before a customer reported it. I led the response with partner teams and verified that new bookings reached the right voyages.

- **From discovery to delivery** · I turned planners’ workbooks into [forecast rules, an API contract and acceptance tests](https://simplyharbans.github.io/work/wallenius-wilhelmsen/#section-4). We cut the regional request from about two minutes to **2.9 seconds on Test data**. All 69,888 weekly values matched.
- **Release decisions** · After 4,857 checks passed, [an independent AI reviewer](https://simplyharbans.github.io/ai-engineering/#independent-review) caught a stale browser response and a retry that could succeed after its deadline. I held the release until fresh reviewers verified both fixes.
- **Production ownership** · I authorised four changes across two hotfixes. At a shared port call, [I chose a forward fix](https://simplyharbans.github.io/work/wallenius-wilhelmsen/#section-3) because the previous writer could lose a voyage even after we repaired the data.

[Selected work](#selected-work) · [Agent architecture](#how-i-designed-the-agents) · [Three demos](#three-browser-demos) · [Engineering blog](https://simplyharbans.github.io/blog/) · [Play The Arc of Remembering](https://simplyharbans.github.io/#sound)

## Try a release decision

These public exercises use fictional records. Client data and code stay private.

- **[Would you roll back a Spring AI prompt?](https://simplyharbans.github.io/studio-ai/#rollback)** Both versions passed the original checks. Rolling back would send an English and a Norwegian request back to manual entry. [Compare all 16 enquiries](https://simplyharbans.github.io/studio-ai/#prompt-check) · [Run the Python check](https://github.com/SimplyHarbans/simplyharbans.github.io#compare-two-prompts) · [Regression tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/eval-gate.test.mjs)
- **[Would you expand the rollout?](https://simplyharbans.github.io/ai-engineering/?gate=wrong#release-check)** Both forecasts show one unit. Check which equipment a planner can promise, then try [a stale response](https://simplyharbans.github.io/ai-engineering/?gate=stale#release-check). [Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/release.mjs) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/sdi.test.mjs) · [Run the suite](https://github.com/SimplyHarbans/simplyharbans.github.io#review-the-engineering-in-five-minutes)

<details>
<summary>How the team verified the changes, from diagnosis through production</summary>

- [A stale arrival time](https://simplyharbans.github.io/work/wallenius-wilhelmsen/#section-2). A second update hid the failure. My agents traced it to a pending JPA write and fixed the order of operations. I verified the stored result and reviewed the regression test. QA confirmed the fix.
- [Two production hotfixes](https://simplyharbans.github.io/work/wallenius-wilhelmsen/#section-3). I verified that new schedule updates preserved both voyages at a shared stop and that a separate fix removed double counting from the planning screen.
- [A missed defect](https://simplyharbans.github.io/ai-engineering/#fieldwork). We added a check that caught both faulty queries on replay.

[Agent architecture](https://simplyharbans.github.io/ai-engineering/#architecture) · [Full client case](https://simplyharbans.github.io/work/wallenius-wilhelmsen/)

</details>

<details id="reproduce-the-failure-patterns">
<summary>Reproduce four failure patterns with Java, SQL and JavaScript</summary>

| Try the investigation | What to look for | Code and tests |
| --- | --- | --- |
| [Two routes share one stop](https://simplyharbans.github.io/ai-engineering/#route-review) | Compare the operator rows. Reverse the updates, choose **Stop + route**, then [test a rollback](https://simplyharbans.github.io/ai-engineering/?key=route&first=west&writer=rollback#route-recovery). | [Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/routes.mjs) · [36 SQLite comparisons](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/routes.test.mjs) |
| [Six receipts, one missing booking](https://simplyharbans.github.io/ai-engineering/#integration) | A duplicate hides a lost booking. Compare a late message with an incomplete extract before trying a resend. | [Matcher](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/integration.mjs) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/integration.test.mjs) |
| [Eight hours reported, six sold](https://simplyharbans.github.io/ai-engineering/?delivery=missing&replays=2#room-hours) | A retry fixes the calendar but inflates the report. [Swapping two rooms](https://simplyharbans.github.io/ai-engineering/?delivery=swapped#room-hours) fools even the room totals. | [SQL](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/report.sql) · [SQLite cross-check](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/report-hours.test.mjs) |
| [The desk expects a band three hours early](https://simplyharbans.github.io/ai-engineering/#delivery-case) | A transaction commits two different times. Change the statement order, then check what another connection sees after rollback. | [Java and JDBC](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/test/java/studio/timbre/ScheduleExportTest.java) · [Test run](https://github.com/SimplyHarbans/studio-schedule-approvals/actions/runs/49462585782) |

</details>

## Selected work

Since 2021 I’ve worked at Cognizant Norge as a Senior Software Engineer. My client roles span shipping, aviation and insurance.

### [Wallenius Wilhelmsen](https://simplyharbans.github.io/work/wallenius-wilhelmsen/) · Technical Lead & Solutions Architect

I lead architecture and delivery for the Java, Angular and Azure platform that planners use to manage equipment across ports and voyages. I set the delivery standard and assessed application and cloud security. I also take on [Product Owner and Scrum Master responsibilities](https://simplyharbans.github.io/work/wallenius-wilhelmsen/#section-5).

### [Widerøe / Norwegian](https://simplyharbans.github.io/work/wideroe-norwegian/) · Lead Java Architect

With Norwegian’s team, I migrated Widerøe users to Norwegian’s sign-in platform using SAP Customer Data Cloud. I led the upgrades from Java 8 to 21 and Spring Boot 2 to 3, migrated MySQL to Aurora Serverless v2 and built reusable Jenkins pipelines. After the move, I resolved a slow lookup with an index, avoiding a read replica. [Check an account migration](https://simplyharbans.github.io/work/wideroe-norwegian/#identity-check).

### [Storebrand / SPP](https://simplyharbans.github.io/work/storebrand-spp/) · Backend Java Lead

I led the migration of an insurance data feed from IBM Integration Bus and MQ to Azure Data Factory, from design through production testing. Separately, I built a Java relay from IBM MQ to Azure Service Bus and automated certificate management. My Python tool migrated Maven packages to GitHub Packages in dependency order. [See which uploads can continue after a failure](https://simplyharbans.github.io/work/storebrand-spp/#migration-plan).

### [JPMorgan Chase](https://simplyharbans.github.io/work/jpmorgan-chase/) · Senior Full-Stack Engineer

I secured approval from architecture, operations and finance for an upgrade across six teams with more than 300 developers. I coordinated the migration and deployment time fell from 45 to 10 minutes. I made settlement instructions configurable, reducing product setup from three months to two weeks. I also cut a 10,000-record job from eight hours to two through parallel processing.

[Stack by project](https://simplyharbans.github.io/#stack) · [Earlier client work](https://simplyharbans.github.io/work/products-and-earlier-work/) · [Freelance products](https://simplyharbans.github.io/work/freelance-products/)

## How I designed the agents

I connected Git, Azure DevOps, SQL and browser checks through the Model Context Protocol (MCP). In my [delivery workflow](https://simplyharbans.github.io/ai-engineering/#lifecycle), a coordinator uses a dependency graph to split work across agents. Each change has one writer. I keep project knowledge and permissions separate from model sessions. A new session checks the source against the last decision before resuming.

Agents implement changes, open pull requests and deploy to Test. A separate reviewer checks each patch against the customer’s rule. QA owns test sign-off. I authorise production changes and verify both the running build and the business result.

[Try a late clearance that hides a newer hold](https://simplyharbans.github.io/ai-engineering/#walkthrough) · [Test a wrong forecast](https://simplyharbans.github.io/ai-engineering/?logic=version&release=drift#walkthrough) · [Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/decision.mjs) · [Replay a trace](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/ai-engineering) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/decision.test.mjs)

## Three browser demos

These independent projects use fictional data.

| Demo | What to try | How to check it |
| --- | --- | --- |
| [Timbre Studio](https://simplyharbans.github.io/workspace/#/demo) | Recover a lost confirmation without booking twice. [Change either amount](https://simplyharbans.github.io/engineering/#microfrontends) to see how two matching records can hide a NOK 210 undercharge. | [Pass and hold](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/workspace/evidence/acceptance) · [Python checker](https://github.com/SimplyHarbans/timbre-acceptance/tree/master/workspace-review) |
| [Cargo Planner](https://simplyharbans.github.io/port-call/) | [Give machinery priority](https://simplyharbans.github.io/port-call/?goal=orders&priority=B2#priority-review). Both plans carry 48 containers in four shipments. [Five assignments change](https://simplyharbans.github.io/blog/cargo-priority/). | [Optimiser](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/port-call/dispatch.mjs) · [Check all 729 assignments in Python](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/port-call#check-a-downloaded-plan) |
| [Clearing Desk](https://simplyharbans.github.io/banking/) | Find two offsetting NOK 300 errors in a batch that balances at NOK 12,480. | [Verify the decision in Python](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/banking) |

### Spring AI in Timbre Studio

My [authenticated Java 21 service](https://github.com/SimplyHarbans/studio-schedule-approvals/tree/main/intake) uses one model for [drafting and blind review](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/main/java/studio/timbre/DraftService.java). Staff approve bookings.

After [fixing a CPU packaging issue](https://simplyharbans.github.io/blog/ready-but-unavailable/), I revised the reviewer prompt. On the tuning set, [correct drafts rose from 3/4 to 4/4 in English and 1/4 to 2/4 in Norwegian](https://simplyharbans.github.io/studio-ai/#language-results). [Both runs](https://github.com/SimplyHarbans/studio-schedule-approvals#what-the-live-container-actually-did) withheld all eight unsuitable requests. The [Python check](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/scripts/compare_runs.py) catches a lost draft even when the overall score improves.

<details>
<summary>Run the service, check the billing workflow or inspect the code</summary>

[Inspect 16 recorded traces](https://simplyharbans.github.io/studio-ai/) · [Run inference privately](https://simplyharbans.github.io/studio-ai/#launch) · [Compare React and Angular](https://simplyharbans.github.io/studio-workspace/) · [Count bookings in Kotlin](https://github.com/SimplyHarbans/submission-outcomes/tree/main/kotlin-review)

[All components](https://simplyharbans.github.io/#projects) · [Browser tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/workspace/evidence/guided-browser.cjs) · [CI](https://github.com/SimplyHarbans/simplyharbans.github.io/actions/workflows/portfolio.yml) · [AI experiments](https://simplyharbans.github.io/lab/)

The [cross-repository test](https://github.com/SimplyHarbans/timbre-studio/blob/main/verify_portfolio.py) follows one fictional shift through booking, billing and independent review. It checks that three activity records represent one reservation. A difference of **NOK 0.01** puts the invoice on hold. [Compare the recorded results](https://simplyharbans.github.io/decision-study/?case=invoice) or [inspect the price checks](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/invoice-review.test.mjs).

</details>

I play handpan. In [The Arc of Remembering](https://simplyharbans.github.io/#sound), one motif moves through D Kurd, B Celtic minor and D major.
