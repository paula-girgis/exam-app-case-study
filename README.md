# Exam App · Protecting answers during a live exam

**Paula Girgis** · [Live app](https://smc.slt-exam.workers.dev/) · [Test report and data](test-report.md) · [Next steps](#next-steps)

I built a bilingual exam platform for the St. Mark theatre team to practise sound and lighting. The hardest question was what to do when a participant changes an answer in two tabs, or loses the connection just after pressing **Submit**.

I wrote the product requirements and technical decision records, implemented the app with AI coding assistance, and designed tests for those failure cases.

## Results at a glance

| Environment | Result | What I verified |
|---|---:|---|
| Local API | **300/300** exam journeys | Three runs of 100 accounts. Every saved answer and score matched the test data. |
| Local browsers | **16/16** recovery tests | Conflicting edits, expired sessions and lost responses. |
| Cloudflare staging | **100/100** sign-ins | 100 distinct sessions. The last sign-in response arrived **13.85 s** after the first request started. |
| Cloudflare staging | **2/2** submissions | A separate browser and API check returned the expected scores of 10/20 and 9/20. |
| Production | **Deployed** | Workers Builds deployed from `main`. Public pages and access controls passed the release checks. |

![Cloudflare staging sign-ins over time. The first response arrived at 2.59 seconds, the 50th at 8.31 seconds and the last at 13.85 seconds.](assets/cloud-sign-ins.png)

**What remains unknown** · In the 100-account staging run, one client received no response while loading the dashboard. The test runner stopped the group before anyone joined the exam. The full online journey at that load remains unmeasured.

[Explore the timing breakdown, client mix and test limits →](test-report.md)

## Two tabs, one set of answers

A participant saves a correction on a phone. An older tab on a laptop still holds the previous answer. The queue can control how many requests run together, but it cannot tell which copy the participant meant to keep.

Each save carries the revision the tab last saw. The Worker checks the session and attempt owner. D1 applies the write only if the stored revision still matches. If the revision has changed, the participant can choose which copy to keep.

```mermaid
flowchart LR
  A["React · answers + revision"] --> B["Cloudflare Worker"]
  B --> C["Durable Object · bounded queue"]
  C --> D{"D1 · revision matches?"}
  D -->|Yes| E["Save and return new revision"]
  D -->|No| F["Ask which answers to keep"]
```

![A conflict screen lets the participant keep the current answers or load the saved copy.](assets/answer-conflict.png)

## Did my submission go through?

The server may have recorded an exam even if the browser never received the reply. The app locks editing while it checks the submission status. If the network is still down, the participant can check again without sending another submission.

![The participant can check a submission after a lost reply while editing stays locked.](assets/check-submission.png)

## Why I kept 12 sign-in slots

A faster login queue can make someone else's submission slower. I tested 50 sign-ins alongside 25 saves and 25 submissions. With 24 sign-in slots, the last submission took **3.65–4.10 s** across two local runs. With the final 12-slot configuration, it took **2.66–3.14 s** across three. I kept 12 slots and batched small writes when requests were waiting.

[Compare the three configurations and the missed latency targets →](test-report.md#how-many-sign-ins-should-run-at-once)

## What shipped

- **Exam creation** · Coordinators can import questions from CSV, open entry with a rotating code and see results by exam.
- **Taking an exam** · The English and Arabic interfaces support phones and desktops. Question and answer order stays stable when a participant resumes a shuffled attempt.
- **Results** · Participants see a score immediately. Detailed review requires the coordinator to close entry, wait for all attempts to finish and release the answers.
- **Operations** · GitHub `main` feeds Cloudflare Workers Builds. The app runs on Workers, Durable Objects and D1 with a scheduled weekly backup. I verified recovery using synthetic data.

## Next steps

1. Complete the 100-account online journey on isolated staging and measure the full time to submission per person.
2. Fix the narrow-screen editor overlap and refresh open tabs immediately after sign-out.
3. Check backup freshness after a scheduled run and track queue wait against the free plan's limits.

[Read the test report](test-report.md) · [Open the live app](https://smc.slt-exam.workers.dev/)

*Evidence through 30 December 2026. This public case study contains aggregate measurements and test screenshots. The application source and account data remain private.*
