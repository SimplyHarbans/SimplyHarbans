# Harbans Singh Grewal

**Technical Lead & Solutions Architect** · Oslo, Norway

I work directly with customers, lead engineering teams and write code. My 12+ years in enterprise software span logistics, aviation, insurance and banking. I take responsibility for what happens after release, from confirming that a fix worked to deciding when to roll back.

Open to senior roles in **forward deployed engineering, applied AI and solutions architecture**. Available for short client visits and business trips. No relocation.

[Portfolio](https://simplyharbans.github.io/) · [One-minute overview](https://simplyharbans.github.io/#overview) · [CV](https://simplyharbans.github.io/cv/) · [Two-page PDF](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf?v=20261215-062a1522) · [LinkedIn](https://www.linkedin.com/in/harbans-singh-grewal-19081991/)

[Three demos](#three-browser-demos) · [AI-assisted delivery](#ai-assisted-delivery) · [Engineering blog](https://simplyharbans.github.io/blog/) · [Play The Arc of Remembering](https://simplyharbans.github.io/#sound)

## Finding problems before customers report them

I architected and built **[Software Delivery Intelligence](https://simplyharbans.github.io/ai-engineering/)** to help my team trace faults across services and verify what happens after a release. I caught missing records between two systems before customers reported the problem and verified that new records arrived after the fix. In a separate investigation, I traced an inflated total to double counting and checked the correction on the screen planners use.

**[Try an integration investigation](https://simplyharbans.github.io/ai-engineering/#integration)** · [Implementation](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/integration.mjs) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/integration.test.mjs)

In this fictional studio, six bookings generate six receipts, but only five bookings reach the calendar. Work out whether to wait, ask a person or resend one booking. Send the same request twice and check that the calendar still holds exactly six bookings.

[Studio](https://simplyharbans.github.io/workspace/#/demo) · [Logistics](https://simplyharbans.github.io/port-call/) · [Banking](https://simplyharbans.github.io/banking/) · [Code by technology](https://simplyharbans.github.io/#projects)

## Selected work

My formal title at Cognizant Norge is Senior Software Engineer. My client roles since 2021 span shipping, aviation and insurance.

### [Wallenius Wilhelmsen](https://simplyharbans.github.io/work/wallenius-wilhelmsen/) · Technical Lead & Solutions Architect

I lead architecture and delivery for equipment planning on Azure with Java, Spring Boot and Angular. I work with planners to define when they can promise equipment to a customer. I turn those decisions into tests and lead releases and recovery. I also take on Product Owner and Scrum Master responsibilities.

### [Widerøe / Norwegian](https://simplyharbans.github.io/work/wideroe-norwegian/) · Lead Java Architect

With Norwegian’s team, I migrated Widerøe users to Norwegian’s sign-in platform using SAP Customer Data Cloud. I led Java 8 to 21 and Spring Boot 2 to 3 upgrades and migrated the database to Aurora Serverless v2 on AWS.

### [Storebrand / SPP](https://simplyharbans.github.io/work/storebrand-spp/) · Backend Java Lead

I led the migration of an insurance data feed from IBM Integration Bus and MQ to Azure Data Factory, from design through production testing. Separately, I built a Java relay from IBM MQ to Azure Service Bus and a Python tool to migrate Maven packages to GitHub Packages.

### [JPMorgan Chase](https://simplyharbans.github.io/work/jpmorgan-chase/) · Senior Software Engineer

I worked directly for the bank and coordinated a six-team migration that cut deployment time from 45 to 10 minutes. Configurable settlement instructions reduced product setup from three months to two weeks. Parallel processing cut a separate 10,000-record job from eight hours to two.

[Stack by project](https://simplyharbans.github.io/#stack) · [Earlier client work](https://simplyharbans.github.io/work/products-and-earlier-work/) · [Freelance products](https://simplyharbans.github.io/work/freelance-products/)

## AI-assisted delivery

In the [delivery workflow](https://simplyharbans.github.io/ai-engineering/#lifecycle), separate AI agents investigate, implement and review each change. MCP connects code changes to Azure DevOps builds, SQL queries and browser checks.

I used it from pull request through deployment to a test environment, checking the running version against the approved build. QA owns test sign-off. The client implementation stays private.

[Try the fictional release exercise](https://simplyharbans.github.io/ai-engineering/#walkthrough). A late clearance hides a newer hold. Would you expand the rollout if the approved build produced [one wrong forecast](https://simplyharbans.github.io/ai-engineering/?logic=version&release=drift#walkthrough)?

[Decision code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/decision.mjs) · [Replay a trace](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/ai-engineering) · [Tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/decision.test.mjs)

## Three browser demos

These independent projects use fictional data.

| Demo | What to try | How to check it |
| --- | --- | --- |
| [Timbre Studio](https://simplyharbans.github.io/workspace/#/demo) | Recover a lost confirmation and compare both NOK 330 billing records with the agreed NOK 540. | [Pass and hold](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/workspace/evidence/acceptance) · [Python checker](https://github.com/SimplyHarbans/timbre-acceptance/tree/master/workspace-review) |
| [Cargo Planner](https://simplyharbans.github.io/port-call/) | Choose four shipments carrying 48 containers or three carrying 50. See [who has to wait](https://simplyharbans.github.io/blog/cargo-priority/) if machinery has priority. | [Optimiser](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/port-call/dispatch.mjs) · [729 assignments per scenario](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/dispatch.test.mjs) |
| [Clearing Desk](https://simplyharbans.github.io/banking/) | Find two offsetting NOK 300 errors in a batch that balances at NOK 12,480. | [Verify the decision in Python](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/banking) |

### Spring AI in Timbre Studio

My [authenticated Java 21 service](https://github.com/SimplyHarbans/studio-schedule-approvals/tree/main/intake) uses one model for [drafting and blind review](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/main/java/studio/timbre/DraftService.java). Staff approve bookings.

After [fixing a CPU packaging issue](https://simplyharbans.github.io/blog/ready-but-unavailable/), I revised the reviewer prompt. Correct drafts rose from **4/8 to 6/8** on the clear requests used for tuning. [Both working runs](https://github.com/SimplyHarbans/studio-schedule-approvals#what-the-live-container-actually-did) withheld all eight unsuitable requests. Two Norwegian requests still needed manual entry.

[Inspect 16 recorded traces](https://simplyharbans.github.io/studio-ai/) · [Run inference privately](https://simplyharbans.github.io/studio-ai/#launch) · [Compare React and Angular](https://simplyharbans.github.io/studio-workspace/) · [Count bookings in Kotlin](https://github.com/SimplyHarbans/submission-outcomes/tree/main/kotlin-review)

[All components](https://simplyharbans.github.io/#projects) · [Browser tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/workspace/evidence/guided-browser.cjs) · [CI](https://github.com/SimplyHarbans/simplyharbans.github.io/actions/workflows/portfolio.yml) · [AI experiments](https://simplyharbans.github.io/lab/)

I play handpan. In [The Arc of Remembering](https://simplyharbans.github.io/#sound), one motif moves through D Kurd, B Celtic minor and D major.
