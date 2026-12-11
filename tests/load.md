# Load test

Target on one server with 1 CPU and 1 GB of memory, Redis store:

| Measure | Target |
|---|---|
| Challenges per second | 100 or more |
| Time to make one challenge (median) | Under 15 ms |
| Time to make one challenge (99th percentile) | Under 50 ms |
| Verify calls per second | 2,000 or more |
| Memory after one hour at full load | Stays flat |

How: send challenge requests from many fake IPs (the rate limit would stop a single
one), answer half of them, verify the tokens, and record the times. Turn off the rate
limit only on the test server and only for this test.
