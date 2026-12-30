# Exam App · Test report

[Case study](README.md) · [Live app](https://smc.slt-exam.workers.dev/) · 30 December 2026 · Synthetic accounts

**How far did 100 people get?** On Cloudflare staging, all 100 signed in and the last response arrived after **13.85 seconds**. Locally, all 100 completed the exam in each of three runs. The online test stopped during dashboard loading, so a time for 100 online submissions is still unknown.

## Cloudflare staging

I used a temporary Worker, Durable Object and D1 database on the free plan. Production received no load test traffic. I removed the temporary resources after checking the stored results.

| Clients | Successful sign-ins | Median | p95 | p99 | Slowest |
|---|---:|---:|---:|---:|---:|
| All | **100/100** | 7.778 s | 13.309 s | 13.648 s | 13.669 s |
| Browser | 25/25 | 7.811 s | 12.430 s | 13.317 s | 13.317 s |
| API | 75/75 | 7.711 s | 13.630 s | 13.669 s | 13.669 s |

The 25 browser contexts used 8 Android Chromium, 8 iPhone WebKit, 4 iPad WebKit and 5 desktop profiles. These were emulated browser sessions. Physical devices remain a separate check.

![The 50th sign-in response arrived 8.31 seconds after the first request started. The 100th arrived after 13.85 seconds.](assets/cloud-sign-ins.png)

[Download the cumulative timing data (CSV)](data/cloud-sign-in.csv)

**Two clocks** · The table times each request from its own start, including transport and queueing. The chart starts the clock once, at the first request. Requests started within 536 ms of one another. That explains the difference between the slowest individual request (13.669 s) and the whole wave (13.846 s).

**Stopping point** · Two attempts ended during browser setup. On the third, all 100 sign-in requests returned HTTP 200 and D1 confirmed 100 distinct participants with sessions. During dashboard loading, one browser received no HTTP response to a session check. The runner stopped the group before exam entry. The available evidence does not identify where that response was lost.

**Separate two-person check** · One browser and one API client joined, saved four times and submitted. D1 held 20 answers per person with scores of 10/20 and 9/20. I also checked the coordinator's view and the review screen after release.

## Local exam journey

I ran the same 20-question scenario three times against a local Cloudflare runtime with D1 on an SSD. Each stage started as a group of 100 simulated API clients. All **2,400 operations** completed across the three runs.

| Stage | Completed | Median (s) | p95 (s) | p99 (s) | Max (s) |
|---|---:|---:|---:|---:|---:|
| Sign in | 300/300 | 5.115 | 8.313 | 8.612 | 8.733 |
| Join | 300/300 | 1.264 | 1.907 | 2.057 | 2.061 |
| Save 1 | 300/300 | 0.958 | 1.332 | 1.460 | 1.462 |
| Save 2 | 300/300 | 0.967 | 1.337 | 1.379 | 1.402 |
| Save 3 | 300/300 | 0.903 | 1.275 | 1.418 | 1.420 |
| Save 4 | 300/300 | 1.024 | 1.635 | 1.661 | 1.726 |
| Submit | 300/300 | 1.065 | 1.967 | 2.071 | 2.074 |
| Review | 300/300 | 0.865 | 1.218 | 1.231 | 1.316 |

[View the eight stages for each local run (CSV)](data/local-runs.csv)

In every run, 50 accounts scored 9/20 and 50 scored 10/20. This checked both sides of the 50% pass mark. I verified saved answers, successive revisions, result totals and the restriction on viewing the answer key until the coordinator released it.

Each row pools 300 measurements from the start of that stage. The p99 value is the time by which 99% finished, using nearest rank. Adding stage percentiles would mix different participants and would not give an individual journey time. The test excludes human reading and thinking time.

### What changed when I moved the local database?

With the same source code, the pooled sign-in p99 was **45.164 s** on a hard drive and **9.039 s** on an SSD. I used the SSD runs as the comparison point for later code changes. The runs were sequential and the sample sizes differed, so this comparison cannot isolate the effect of storage.

| Local configuration | Runs | Sign-in p99 | Queue wait p99 |
|---|---:|---:|---:|
| Initial code on HDD | 2 | 45.164 s | 38.299 s |
| Same code on SSD | 6 | 9.039 s | 7.573 s |
| 24 slots on SSD | 3 | 8.424 s | 6.136 s |
| Final 12 slots on SSD | 3 | 8.612 s | 7.445 s |

The 24-slot trial handled the sign-in wave fastest on SSD. I then checked what happened when existing participants needed to save or submit at the same time.

## How many sign-ins should run at once?

I tested a realistic conflict between people arriving late and people finishing early. Each run started 50 sign-ins, 25 saves and 25 submissions together.

![Local mixed workload. The final 12-slot configuration had faster last submissions than the 24-slot trial, with one run over three seconds.](assets/queue-tradeoff.png)

| Sign-in slots | Runs | Last save per run | Last submission per run |
|---|---:|---:|---:|
| 12, initial | 4 | 2.55–2.86 s | 2.66–2.87 s |
| 24, trial | 2 | 3.16–4.10 s | 3.65–4.10 s |
| **12, final** | **3** | **2.46–3.14 s** | **2.66–3.14 s** |

[Compare all nine mixed runs (CSV)](data/local-mixed.csv)

The bars show the range of the slowest response in each run. For groups of 25, nearest-rank p99 is the maximum. I kept 12 sign-in slots, preserved password verification and rate limits, and grouped small database writes only when work was waiting. The small samples and changes to batching limit what we can attribute to concurrency alone.

**Targets still open** · The staging sign-in p99 of 13.648 s exceeded the project's 10 s goal. Local sign-in queue wait reached 7.445 s at p99 against a 7 s goal. One of the three final mixed runs exceeded 3 s for both saves and submissions.

## Release and recovery checks

| Area | Evidence |
|---|---|
| Local release checks | 105/105 unit tests, 8/8 API subtests, a mixed authentication check and 16/16 Playwright recovery tests passed. |
| Data recovery | A synthetic database restore passed from a shorter Windows path after an initial migration failure in a deeply nested directory. A scheduled backup still needs a freshness check. |
| Responsive layout | 1,226 checks across 291 layout states found two instances of a sticky editor bar covering part of a field in WebKit at 320 × 568. |
| Sign-out | A second tab could still show the previous screen. The server refused the protected request with HTTP 401 and the tab returned to sign-in. |
| Production | Workers Builds deployed from `main`. The release checks covered the public portal, sign-up availability and protected routes. |

## Planned verification

1. **Online completion** · Run the isolated cohort from a stable connection. Record each participant's timestamps through submission and verify stored answers and scores. Keep a failed client's evidence while tracking the rest of the group, subject to quota and safety limits.
2. **Mobile and session recovery** · Clear stale screens across tabs on sign-out. Adjust the sticky editor bar and check actual iOS and Android keyboards.
3. **Operations** · Verify the latest scheduled backup, check the free quota before a repeat run and measure queue wait separately from transport and database time.

[Back to the case study](README.md)
