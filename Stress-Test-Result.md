A StressTest will be performed in the current API implantation using Locust and the results.

# Test definitions
- Spawn of 200 user
- 1 user spawn per second
- Just the shortUrl (generate a new short url) endpoint was tested, because the GET endpoint will redirect the stress test to destination

# Test main keys
![Stress Test Timeline RPS](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/stress-test-timeline-rps.png)

- Peak of 509 requests per second (30.000 RPM)
- 0% error rate
- 85487 in 4 minutes
- 100% of users was spawned

For more detailed overview see theese [Full Stress Test report](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/stress-test-report.html)