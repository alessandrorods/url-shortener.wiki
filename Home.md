The URL Shortener is a REST API designed to support high RPM volume with a serverless based architecture. On these documentation we will see all details about these architecture.

## See Also
- [Stress Test Results](https://github.com/alessandrorods/url-shortener/wiki/Stress-Test-Result)
- [Cost Estimative](https://calculator.aws/#/estimate?id=dae3a7b74994984871472f090cddce8c994e22c5)
- [API Documentation](https://app.swaggerhub.com/apis-docs/ALESSANDRO72/shortener-url-docs/1.0.0)
- [Repository Readme.md](https://github.com/alessandrorods/url-shortener/blob/main/README.md)

## Overview
![Achitecture overview diagram](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/serverless-architecture-diagram.png)
All achitecture was designed based on AWS cloud.

### Lambdas
The entry-point of these architecture is a API Gateway with Lambda functions running HTTP Rest API endpoints.

The application have 5 main HTTP endpoints:
- shortUrl: generate a short URL for a destination
- resolveUrl: redirect the short URL to destination
- updateUrl: update a shorted URL changing destination and enabling or disabling
- auth *(not implemented)*: to authentication and get JWT token
- usage-metrics *(not implemented)*: serve usage business metrics (as timeseries data with number of clicks per time)

A additional Lambda function also exists to consume asynchronous business metrics (link clicks) and put into a database see [Usage Metrics (business metrics)](#usage-metrics-business-metrics).

**Lambda Alternative**

A alternative to serverless approach is the use of a EC2 cluster with auto-scalling. Is these case we need to use a Load Balancer to distribute the requests into replicas.
The main change is the use EC2 Cluster in place of Lambdas, all another architecture points keep same. Also can be used a container solution like Kubernetes or AWS ECS.

This part of architecture will look like the example bellow when using EC2 instances:

![Achitecture overview diagram](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/serverless-architecture-diagram-hosted.png)



### Database and Caching
DynamoDB is a AWS database managed service extremelly scalable and robust that can support milliions of requests, working with concurrency and scalling easily. The database store a serialized JSON payload into a Key-Value dataset and the Short Id generate from the API is used as Key. This approach can optimize consulting and fast retrieve the destination URL data.

Upfront the DynamoDB have a Cache running a REDIS cluster with AWS ElastiCache service.
REDIS is a in-memory Key-Value database and can retrieve data with a very low latency.

**High Cost Preventing:** REDIS is a very expensive recurse, so is extremely important set a TTL (time-to-leave) policy to remove data from the memory after determined time. These application uses *last-used* policy to keep in cache only URLs that will be created, updated or used in the last 1 hour.

**DynamoDB Alternative:** In alternative to DynamoDB a relational database running into a RDS Aurora instance was be a good option to use. RDS Aurora can horizontal scale database deploying new read replicas and managing overload.
The Short Id generate for the URL can be used as `PRIMARY KEY` into a relational database and a `INDEX` into ShortId column can help to retrieve the URL data very fast.

**CAP Theorem on the database choice:** DynamoDB offer Availabillity and Partition-Tolerance, while MySQL offer Availabillity and Consistence. The Availabillity attribute was a criteria into database choice to grantee support to high RPM volume and uptime rate.

### Authentication
![Achitecture authentication diagram](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/serverless-architecture-diagram-authentication.png)

AWS Cognito is a identity provider service that can help with users and user groups management. A HTTP Rest endpoint, running into a Lambda function can receive a username and password request and return a JWT token. So the requests into shortUrl, updateUrl and usageMetrics endpoints can be private.
With this approach the shorten url can have a `userId` attribute and only owner of shorten URL can update that and see usage metrics.

### Usage Metrics (business metrics)
![Achitecture overview diagram](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/serverless-architecture-diagram-async-usage-metrics.png)

These architecture was designed to collect clicks metrics from each redirect made and store it into a MySQL database. 
When a shortened URL is accessed, the resolveUrl endpoint publish a new message to a SQS topic with the short-id of URL and timestamp, a Lambda function is activated with Lambda-Trigger to consume these message and save into database.
A specific endpoint can be used to serve per time clicks for each shortened URL.

### Monitoring and Observability
![Achitecture observability diagram](https://github.com/alessandrorods/meli-shortener-api/blob/main/docs/assets/serverless-architecture-diagram-observability.png)

Grafana is a monitoring platform can serve application usage dashboards (like Requests, Errors Ratio, Cache Memory) and can monitoring alerts that can help to fast act when erros or downtimes occours. Grafana can uses CloudWatch as datasource, so is not necessary a complex achitecture to run these platform.
A single EC2 instance with installation of Grafana is just we need to start monitoring.

## Implemenntation
![Achitecture overview diagram](https://raw.githubusercontent.com/alessandrorods/url-shortener/main/docs/assets/serverless-architecture-diagram.-implanted-resources.png)

For demo purposes part of theese architecture was really implanted and will be available for use.
- Endpoint to short a URL
- Endpoint to resolve and redirect a shortened URL
- Cache and Database

See [API Documentation](https://app.swaggerhub.com/apis-docs/ALESSANDRO72/shortener-url-docs/1.0.0) to know how to invoke the endpoints