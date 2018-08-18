# Zeek Back-End v2.0
## Background
 - Zeek's backend code base was written ~4 years ago. Since then, we have been modifying and modernizing the code, but it's still a very big monolith.
 - There are many old/unmaintained/vulnerable libraries being used. This poses both a security risk as well as a functional risk (when we encounter bugs in a library and have to switch).
 - Adding new functionality usually means abstracting more code or wrapping old code to satisfy backwards compatibility.
 - Old patterns that are in use cause us to write outdated code, use outdated standards, because rewriting will cause breaking changes and introduce more risk.
 - Most of the code is not tested. Unit tests are in place for some of the code, but writing integration and e2e tests is a must.
 - Onboarding new developers, who don't have the context of what has changed or what the different components do, will cause more bugs to be written.
 - There is a very tight coupling between the various components, meaning that each change might break functionality in the others.

## End Goal
### Upgrade Zeek's backend to use an event sourced, secure, CQRS compatible distributed architecture.

## Important Reads/Views
 - [Matt Walters - How to CQRS in Node: Eventually Consistent, Unidirectional Systems with Microservices](https://www.youtube.com/watch?v=4k7bLtqXb8c)
 - [Event Sourcing in Node](https://www.youtube.com/watch?v=gpU8K27o3E4)
 - [Saga Pattern](http://microservices.io/patterns/data/saga.html)

## Technologies
 - NodeJS
 - [RabbitMQ](https://www.rabbitmq.com/)
 - MongoDB 3.6
 - Docker
 - JWT
 - [Monstache](https://rwynn.github.io/monstache-site/)
 - [Prometheus](https://prometheus.io/) and [Grafana](https://grafana.com/)
 - Jenkins
 - Kubernetes
 - [Swagger Tools](https://swagger.io/tools/open-source/)
 - [Artillery](https://artillery.io/)

## Concepts
### CQRS
 - All services will expose a set of commands to perform mutations and queries to return data.
 - Resulting state from mutations and/or queries will be stored in a database to be read by the clients. Clients will not query the services directly.
 - Events will be transported using RabbitMQ, allowing for replaying, retrying and scaling of the architecture.
 - Each service that needs to save state, will have its own separate store.
 - Using correlation IDs, we can trace an individual event through the different services for debugging and auditing purposes.
 - Services should be **idempotent, deterministic, and reactive**. This means that the different events will trigger the different functionalities. Having said that, events may be duplicated, or out of order - this should be handled by the application itself and not cause unwanted behavior.
### Event Sourcing
 - Auditing is a major part of any financial company.
 - Often we find ourselves working with BI trying to find why X happened to Y (why this credit was given to that user, etc.)
 - Event sourcing means that instead of saving the current state of an entity, we instead save an immutable list of changes, and that the current state of the entity is the reduction of all the state changes.
 - This way we can keep track of changes, pinpoint to a specific point in time, replay changes if needed and have better tracing.
 - To aid with response times, we can save the resulting reduction of events in a separate service that the clients can call.
### Moving to MongoDB
 - For years, MongoDB suffered from inferior performance to Couchbase.
 - However, in the past couple of years, due to increased market share, Mongo has rewritten almost all of the DB, and now it's performance is greater that CouchBase. Mongo's aggregation pipeline is far superior to CouchBase's N1QL. It's more understandable, has support for sharding results, and supports many features that N1QL is yet to support. Mongo also offers MapReduce, the same as Couch's views.
 - Our main pain point with Couchbase is that there is a lacking community support. Most of our questions go unanswered. This is not the case with Mongo, where the community is vibrant and every question will have many answers in a short period of time.
 - Today we also abuse the views mechanism, XDCR to a point where we put a lot of strain on our instances. We considered moving to N1QL, but at this point, Mongo's aggregation pipeline is far more performant.
 - Should we still need ElasticSearch (Mongo supports dynamic queries), we can use Monstache to connect Mongo to ES.
### API Gateway
 - Clients will no longer communicate directly with the backend services.
 - An API gateway will be used to forward requests onto the services.
 - REST endpoints in the gateway will emit commands to the different services.
 - The API gateway will enforce different authentication and authorization prerequisites (scopes, auth tokens)
### Moving to JWT
 - The current authentication method uses UUID tokens with long expiries.
 - We will move this to JWT signed with a changing signature, generated every 24 hrs.
 - Upon registering a device, clients will be given an authorization code **specific for that device** that will be used to generate the JWT access token.
 - When reaching expiry time, the clients will issue a _refresh token_ request to the authentication service, which will generate a new JWT valid for the next 24hrs.
 - The API gateway will handle verfiying the JWT for authenticated endpoints before letting any traffic go through.
### Metrics, Monitoring, Vulnerabilities and Immunisation
 - We will continue to use SumoLogic for logging our applications messages. We will separate the individual services to different categories.
 - Different metrics (summaries, gauges, counters) will be sent to either a hosted or on-prem Prometheus server, for monitoring and alerting. Dashboards can be made using Grafana for realtime monitoring of the systems.
 - Slack alerts and SumoLogic scheduled searches should still be used to alert the different teams of issues.
 - NPM Audits should be performed regularly to detect any vulnerable libraries. Those libraries should then either be updated or removed.
 - We can use [OWASP ZAP](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project) to perform automated pen-testing as part of a CI/CD pipeline.
### CI/CD - Moving to pipelines
 - Right now, deployment is a manual process and involves physically logging on to a machine and updating the code using `git pull`.
 - We should move on to a pipeline (or workflow) architecture.
 - Since we're doing running our automated (nightwatch) tests in Jenkins, I would recommend consolidating our CI/CD process to Jenkins.
 - You can see how to define a basic pipeline in Jenkins in [this video](https://www.youtube.com/watch?v=s73nhwYBtzE).
 - All commits should be ready to go to production, WIP commits should be marked, and their deployment should be disabled.
### Coding Standards
 - The code should be written in ES6, leveraging async/await, promises, etc.
 - Code written should be compatible with the latest Nodejs LTS version. Supported features can be checked using [node.green](https://node.green).
 - Styling should be uniform across all projects - using ESLint and Prettier is recommended.
### Testing
 - TDD is recommended. However, to save development time, we can just test exported functionality of the different modules.
 - Integration tests and e2e should be implemented by the developers with the aid of QA.
 - QA team should have a dedicated environment where they are able to run integration and e2e tests, without disturbing others or risking production stability.
### API Governance/Contracts
 - We can leverage Swagger Tools to design our API. It handles schema validation, authentication, as well as client side mocking, if necessary.
### Delivery/Deployment
 - All services will be containerized.
 - All merges to master should be tagged according to [SemVer](https://semver.org/).
 - Releases should be made in GitHub for each release.
 - The CI/CD pipeline will build a docker image with the latest changes pushed to `master` and tag the version in the company's registry. Only that way, after the code has passed through the different pipeline stages, may code be pushed to production.
 - It is also recommended that _staging_ should reflect the code in the `master` branch, and a separate _test_ environment would be used by the different dev teams to test their code.
 - Having said that, even code pushed to the _test_ environment should go through the pipelines.
 - Instances and containers should be managed using Kubernetes (either EKS, GCS).
### Runbooks
 - It's very likely that a third-party will be in charge of monitoring our system when we move to AWS (like xGlobe had their on-call team).
 - It's very important that we have a runbook associated with each service so that they will be able to remedy common issues (should such arise) without our intervention.
### Load Testing
 - We _must_ load test all forward facing endpoints.
 - We can use Artillery to do this
### App based integration
 - Apps should send a header with an app id to set a scope in the services
### Backwards compatibility
 - We will need to make a force upgrade in our mobile clients to support this change
## Basic app structure
![](https://i.imgur.com/8P0DXeO.png)


## Notable NPM Packages
 - [servicebus](https://github.com/mateodelnorte/servicebus)

## Known services needed
 - Marketplace web app
 - Shop web app
 - Sign in (User management/SSO)
 - Tasks Service
 - Related Users
 - Facets
 - Email Gateway
 - Purchase service
 - Credit/Promo service
 - Partner Integration Service
 - Inventory Management
 - Supply gateway
 - Risk model
 - Webhook Sink
 - feature flag service (control groups service)
 - Config server
 - DASH
 - Admin