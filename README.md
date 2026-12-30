# Exam App
**Paula Girgis** · [Open the live app](https://smc.slt-exam.workers.dev/) · [Local test report](test-report.md)

What happens if you change an answer in one tab while an older tab is still open? I built Exam App for a theatre team to practise sound and lighting in English and Arabic. Keeping answers safe across tabs was one of the hardest parts.

I wrote the product requirements and technical decisions, built the app with AI coding assistance and tested it locally with synthetic accounts.

## Two tabs, one set of answers

Each save includes the revision the tab last saw. If another tab has saved a newer version, the app asks which answers to keep. The older tab cannot silently overwrite the newer answers.

![Two tabs disagree. The student can use saved answers or keep the current answers.](assets/answer-conflict.png)

## How a save works

```mermaid
flowchart LR
  A["React · answers + revision"] --> B["Cloudflare Worker"]
  B --> C["Durable Object · bounded queue"]
  C --> D["D1 · conditional write"]
  D -->|Current| E["Confirm new revision"]
  D -->|Stale| F["Ask which answers to keep"]
```

The Worker routes requests to a Durable Object. Its bounded queue limits how much work can run at once. D1 stores the answers and checks the revision on write. That check still matters because an old tab can send a request much later.

## Did my submission go through?

A missing response can mean the server already accepted the exam. The app locks editing while it checks the result. If the connection is still down, the student can check again without submitting a second time.

![The student can check the submission while editing remains locked.](assets/check-submission.png)

## Verification

I ran a 20-question exam with 100 synthetic accounts. Each account signed in, joined, saved four times, submitted and reviewed its answers. All eight stages completed without a failed operation.

The test checked every answer and score. I used two answer patterns to test the pass mark. Half the accounts scored 9/20 and half scored 10/20, exactly as expected.

All 16 Playwright recovery tests passed, including lost replies, expired sessions and conflicting edits.

Timing was the weak point. Sign-in took 30.1s at p95. The slowest save round took 28.7s at p95. These local API timings do not predict live capacity or simulate 100 open browsers.

[See timings and test scope](test-report.md)
