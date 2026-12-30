# Exam App · Local test report

30 December 2026 · Windows · Node.js 22.23.1 · Local Cloudflare runtime and D1 · Synthetic data only

I ran the Playwright burst test against a local API with a separate connection per request. Account setup ran in batches of five. Each timed stage started together for 100 participants. The timings below measure elapsed time from the start of each stage, in milliseconds.

| Stage | Completed | Failures | Median | p95 | Maximum |
|---|---:|---:|---:|---:|---:|
| Sign in | 100 | 0 | 18267 | 30054 | 31022 |
| Join | 100 | 0 | 9210 | 15594 | 15606 |
| Save 1 | 100 | 0 | 12388 | 22679 | 23109 |
| Save 2 | 100 | 0 | 16078 | 28705 | 29057 |
| Save 3 | 100 | 0 | 17536 | 25972 | 26954 |
| Save 4 | 100 | 0 | 13430 | 22171 | 22386 |
| Submit | 100 | 0 | 12358 | 19163 | 20088 |
| Review | 100 | 0 | 11174 | 19532 | 20027 |

The test checked every answer and score. I used two answer patterns to test the pass mark. Half the accounts scored 9/20 and half scored 10/20, exactly as expected.

The test checked that answers were saved at successive revisions, result rows matched all 100 participants, and the answer key was hidden until release.

**Browser recovery suite** · 16 tests passed. The two screenshots in the [case study](README.md) come from these local tests.

**Limits** · Timing was the weak point. Sign-in took 30.1s at p95. The slowest save round took 28.7s at p95. These local API timings do not predict live capacity or simulate 100 open browsers. I would measure queue wait and database time separately before changing concurrency limits. This is a summary of my own run. The application source and test fixtures remain private.
