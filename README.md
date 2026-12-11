# Harbans Singh Grewal

**Technical lead & solutions architect · Oslo, Norway**

The part of forward deployed engineering I enjoy most is sitting down with the people who run a process, finding out where it breaks and staying with the problem through release.

[Portfolio and case studies](https://harbans-grewal.jocundkoi8192.chatgpt.site/) · [Try Timbre in your browser](https://harbans-grewal.jocundkoi8192.chatgpt.site/#timbre)

## What happens if the confirmation never arrives?

A musician approves a rehearsal room. The network drops. When the desk retries, how can it tell whether the booking went through?

In [**Timbre**](https://github.com/SimplyHarbans/timbre-studio), SQLite commits the reservation and its receipt together. Tests exercise simultaneous requests, lost replies and process restarts. The same fictional studio provides two more engineering problems. When should a policy search withhold an answer? How can we grade English and Norwegian booking requests before connecting a model?

| Project | Engineering question |
| --- | --- |
| [React scheduling desk](https://github.com/SimplyHarbans/reactjs-) | How do we give a coordinator three clear choices when two bands want one room? |
| [Spring Security approvals](https://github.com/SimplyHarbans/SpringSecurity-) | Can a second person approve a change if the schedule has moved on? |
| [Java geometry](https://github.com/SimplyHarbans/Kadme) | When does floating-point arithmetic turn two disjoint segments into an apparent intersection? |
| [Angular invoice enquiry](https://github.com/SimplyHarbans/Angular2-) | How do we keep every cent and include the whole last day of a billing period? |
| [Python dependency planning](https://github.com/SimplyHarbans/DataStructures_DesignPatterns_Python3) | Which jobs can run together, and which are blocked by a cycle? |

## Customer work

- **Logistics** · I built Software Delivery Intelligence to help investigate defects and evaluate proposed changes. In one case, we traced a stale arrival time to a read that ran before a write finished. I checked the regression test and database comparison before raising the fix.
- **Aviation** · I led a middleware upgrade from Java 8 to 21 and Spring Boot 2 to 3, including the release pipelines.
- **Insurance** · I built a relay between IBM MQ and Azure Service Bus and automated its deployment.
- **Banking** · I coordinated an infrastructure migration across six teams. Deployment time fell from 45 minutes to 10.

The repositories here are independent examples. I work with Java, Spring Boot, Python, TypeScript, React and Angular across Azure and AWS.

Outside engineering, I play handpan and tongue drums. The short [sound study on my portfolio](https://harbans-grewal.jocundkoi8192.chatgpt.site/#sound) is synthesised in the browser.
