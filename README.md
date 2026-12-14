# Harbans Singh Grewal

**Technical Lead & Solutions Architect · Forward deployed engineering · Oslo, Norway**

[Portfolio](https://simplyharbans.github.io/) · [CV](https://simplyharbans.github.io/cv/) · [Two-page PDF](https://simplyharbans.github.io/Harbans-Grewal-CV.pdf?v=20261214-3fa14902) · [Writing](https://simplyharbans.github.io/blog/) · [LinkedIn](https://www.linkedin.com/in/harbans-singh-grewal-19081991/)

I work with customers to decide what the software has to get right. I then design the system, write and review code, and own the release and recovery decisions. Over 12 years that has taken me from banking and insurance to airline platforms and equipment planning.

## Software Delivery Intelligence

At **Wallenius Wilhelmsen**, I challenged a forecasting rule that could count equipment too early. A planner can see an asset on a screen long before they can promise it to a customer. That distinction changes the data contract, the tests and the rollout.

I architected and built [Software Delivery Intelligence](https://simplyharbans.github.io/ai-engineering/) for my work on the Equipment Management System. A coordinator reconstructs a task from project knowledge, checkpoints and a code graph. Builders get a bounded change. Independent reviewers examine the patch and regression evidence. I use MCP tools across repositories, Azure DevOps, SQL and browser checks to trace the change through deployment. The release decision applies to one reviewed build. Runtime checks tell me what actually landed.

**[Try a public example](https://simplyharbans.github.io/ai-engineering/#walkthrough)** · [Read the code](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/ai-engineering/decision.mjs) · [Replay the trace](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/ai-engineering) · [Inspect the tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/decision.test.mjs)

In this synthetic example a late message reverses a maintenance hold. Change the ordering rule, then [introduce an incorrect canary result](https://simplyharbans.github.io/ai-engineering/?logic=version&release=drift#walkthrough). Even with the reviewed build running, the rollout should pause. The enterprise implementation is private. [The EMS voyage case](https://simplyharbans.github.io/ai-engineering/#delivery-case) describes a separate Java and SQL investigation.

## Engineering you can run

### [Timbre Studio](https://simplyharbans.github.io/workspace/#/demo) · Java 21, Spring Boot, Spring Security, Spring AI

A musician agrees to NOK 540. The reservation commits, the reply disappears and two billing records still say NOK 330. Recover the booking and show finance which record to trust.

- **Inference.** A [proposal and blind review](https://github.com/SimplyHarbans/studio-schedule-approvals/blob/main/intake/src/main/java/studio/timbre/DraftService.java) use the same local model. Java verifies supporting text. Staff approve the request. Inspect [16 recorded traces](https://simplyharbans.github.io/studio-ai/) or [start the authenticated service](https://simplyharbans.github.io/studio-ai/#launch).
- **Evaluation.** After I fixed a CPU packaging issue, I refined the reviewer prompt. Clear requests matched went from 4/8 to 6/8 on the same synthetic examples. Both runs withheld all eight unsuitable requests. Two Norwegian messages still needed a human. [Compare the runs](https://github.com/SimplyHarbans/studio-schedule-approvals#what-the-live-container-actually-did).
- **Acceptance.** [React and Angular](https://simplyharbans.github.io/studio-workspace/) display one booking. A [separate Python check](https://github.com/SimplyHarbans/timbre-acceptance/tree/master/workspace-review) reconstructs the tariff and checks the timeline. [Reproduce a pass and a hold](https://github.com/SimplyHarbans/simplyharbans.github.io/tree/main/workspace/evidence/acceptance).

### [Port Call](https://simplyharbans.github.io/port-call/) · Optimisation and recovery

Six shipments compete for fifty places. Maximising containers moves three shipments, while first-fit moves four. Change the goal or withdraw a loading permit. The [planner](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/port-call/dispatch.mjs) is checked against [729 assignments per scenario](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/dispatch.test.mjs). Both browser demos use fictional records.

[All 11 engineering components](https://simplyharbans.github.io/#projects) · [AI experiments](https://simplyharbans.github.io/lab/) · [Browser tests](https://github.com/SimplyHarbans/simplyharbans.github.io/blob/main/workspace/evidence/guided-browser.cjs) · [CI](https://github.com/SimplyHarbans/simplyharbans.github.io/actions/workflows/portfolio.yml)

## Selected work

- **[Wallenius Wilhelmsen](https://simplyharbans.github.io/work/wallenius-wilhelmsen/)** · Technical Lead & Solutions Architect through Cognizant Norge. I lead Java, Angular and Azure delivery, work with planners, take on Product Owner and Scrum Master responsibilities and own production recovery decisions.
- **[Widerøe / Norwegian](https://simplyharbans.github.io/work/wideroe-norwegian/)** · Lead Java Architect. I led the Java 8 to 21 and Spring Boot upgrades, Aurora Serverless migration and airline identity work. I built reusable deployment pipelines and Kotlin tooling.
- **[Storebrand / SPP](https://simplyharbans.github.io/work/storebrand-spp/)** · Backend Java Lead. I led an Azure Data Factory migration, built the IBM MQ to Azure Service Bus relay and automated certificate management with Key Vault.
- **[JPMorgan Chase](https://simplyharbans.github.io/work/jpmorgan-chase/)** · Senior Full-Stack Engineer. I coordinated an infrastructure upgrade across six teams. Deployments fell from 45 to 10 minutes. Reusable services reduced product onboarding from three months to two weeks. Parallel processing reduced an eight-hour job for 10,000 records to two hours.

## Writing

- [The unit came back. Can I promise it to a customer?](https://simplyharbans.github.io/blog/availability/)
- [The health check passed. All 16 requests timed out.](https://simplyharbans.github.io/blog/ready-but-unavailable/)
- [One intelligence, many AI pilots. What survives a model change?](https://simplyharbans.github.io/blog/model-change/)
- [RAG retrieves knowledge. Who decides what is true?](https://simplyharbans.github.io/blog/retrieval/)
- [The model changes. The project keeps delivering.](https://simplyharbans.github.io/blog/delivery/)

I also play handpan. [The Arc of Remembering](https://simplyharbans.github.io/#sound) is a browser instrument and three connected movements exploring sound, silence and presence.
