# Harbans Singh Grewal

**Technical lead & solutions architect · Oslo, Norway · Open to customer travel**

I work with the people who run a process, find out where it breaks and build software their team can operate. My focus is forward deployed engineering, enterprise integration and applied AI.

[Selected work](https://simplyharbans.github.io/#work) · [Run the studio desk](https://simplyharbans.github.io/#timbre) · [Download the pilot and checks](https://simplyharbans.github.io/Timbre.zip)

## Timbre · Did the booking go through?

A group needs a step-free rehearsal room. Another band takes the first offer. The next room costs NOK 210 more. The musician approves the change, but the calendar stops before the confirmation arrives. How can the desk recover without booking or billing twice?

[**Timbre**](https://github.com/SimplyHarbans/timbre-studio) is my independent studio engineering project. The Python service processes a fictional bilingual inbox, records each approval and commits the reservation and receipt together in SQLite. A test stops the process after commit, restarts it and retries the original command. The same booking ID comes back.

- **Try it.** At the [desk](https://simplyharbans.github.io/#timbre), let another band take Birch. Try the original approval, make a new price decision and reload before recovering the receipt. This version saves its own state in your browser.
- **Check the numbers.** Open **Pilot report** for the recorded Python run. Increase the invoice by one øre. The [TypeScript reconciliation](https://github.com/SimplyHarbans/Angular2-/blob/main/reconcile.ts) flags the mismatch. The [cross-project test](https://github.com/SimplyHarbans/timbre-studio/blob/main/verify_shift.py) also verifies that the [acceptance checks](https://github.com/SimplyHarbans/DataStructures_DesignPatterns_Python3/blob/master/check_pilot.py) and [invoice register](https://github.com/SimplyHarbans/timbre-studio/tree/main/billing) reject it.
- **Examine the mistakes.** The [offline classifier](https://github.com/SimplyHarbans/timbre-studio/tree/main/routing) matched 29 of 36 synthetic English and Norwegian messages. Four cases needing staff went to booking. The model runs after processing, so its errors cannot trigger a reservation.

## Related engineering work

These are separate studies. Each explores one decision a product team might encounter.

| Question | Working example |
| --- | --- |
| Can a coordinator move one booking and fill its old slot without an intervening write? | [React change proposal](https://github.com/SimplyHarbans/reactjs-) and [Spring approval](https://github.com/SimplyHarbans/SpringSecurity-) share an offline review format. |
| Can a late availability response overwrite a newer calendar revision? | [JavaScript cache](https://github.com/SimplyHarbans/DataStructures_DesignPatterns_JS) with expiry and revision checks |
| Which reservations overlap when one ends as another starts? | [Java interval checks](https://github.com/SimplyHarbans/DataStructures_DesignPatterns_Java) against an exhaustive small-calendar reference |
| Is an imported rehearsal room boundary valid? | [Java geometry](https://github.com/SimplyHarbans/Kadme) with rotated and reversed outlines |
| When do repeated successes overstate distinct outcomes? | [React scoreboard](https://github.com/SimplyHarbans/spring-boot-fullstack-react-with-maven) with an explicit unknown state for missing task identifiers |

## Customer work

- **Logistics** · I built Software Delivery Intelligence to help investigate defects and evaluate proposed changes. In one case, we traced a stale arrival time to a read that ran before a write finished. I checked the regression test and database comparison before raising the fix.
- **Aviation** · I led a middleware upgrade from Java 8 to 21 and Spring Boot 2 to 3, including the release pipelines.
- **Insurance** · I built a relay between IBM MQ and Azure Service Bus and automated its deployment.
- **Banking** · I coordinated an infrastructure migration across six teams. Deployment time fell from 45 minutes to 10.

The repositories here are independent examples. I work with Java, Spring Boot, Python, TypeScript, React and Angular across Azure and AWS.

Outside engineering, I play handpan and tongue drums. The short [sound study on my portfolio](https://simplyharbans.github.io/#sound) is synthesised in the browser.
