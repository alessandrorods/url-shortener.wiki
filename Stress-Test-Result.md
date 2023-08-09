![Stress Test Timeline RPS](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/stress-test-timeline-rps.png)

A StressTest will be performed in the current API implantation using Locust and the results.
## See also
- [Full Stress Test Report](https://htmlpreview.github.io/?https://github.com/alessandrorods/url-shortener/blob/main/docs/stress-test-report.html)

# Test definitions
- [Locust](https://locust.io/) was used to make test
- Spawn of 200 user
- 1 user spawn per second
- Just the shortUrl (generate a new short url) endpoint was tested, because the GET endpoint will redirect the stress test to destination

# Test main keys
- Peak of **509** requests per second (~30.000 RPM)
- **0%** error rate
- **85.487** requests done in 4 minutes
- **100%** of users was spawned