# Technical Task Answers

## Task 1: Traffic Spike, Database CPU 100%, Web Servers Timing Out

I would treat this as a production incident and first focus on stabilizing the service. The most important thing is to confirm the actual bottleneck using metrics, logs, and traces before making changes blindly. In this case, since the database CPU is already at 100%, my immediate goal would be to reduce database pressure rather than simply scaling the web servers.

Scaling the web layer alone could make the situation worse. More web servers may accept more requests, but those requests still depend on the same database. If the database is already saturated, adding more application instances can increase the number of database queries and open connections, which can lead to even slower responses, more queueing, and more timeouts.

First, I would check request latency, error rates, slow queries, database connection count, application CPU and memory, request volume, and traffic source. This would help me understand whether the issue is caused by legitimate traffic growth, inefficient queries, too many database connections, background jobs, overloaded application servers, or abnormal traffic such as bots or abuse.

For immediate mitigation, I would reduce load on the database by enabling or increasing caching for repeated read-heavy requests, applying rate limits to excessive or suspicious traffic, temporarily pausing non-critical background jobs, and tightening database connection pool limits. If the application servers are also overloaded, I would scale them carefully, but only while monitoring the impact on database load.

I would also apply graceful degradation and load shedding. For example, I would temporarily disable expensive non-critical endpoints, return cached, stale, partial, or simplified responses where possible, queue or reject low-priority requests, and use circuit breakers to stop overloaded dependencies from causing cascading failures. On the database side, I would check and terminate long-running or blocking queries, inspect slow query logs, and apply a temporary hotfix for the most expensive query if one is clearly causing the spike.

Caching helps reduce repeated database reads. Rate limiting protects the system from abusive or excessive traffic. Pausing background jobs gives capacity back to user-facing requests. Connection pool control prevents too many simultaneous database requests from overwhelming the database. Circuit breakers and graceful degradation are important because they protect the core user experience even when some non-critical parts of the system are under stress.

This matches how I approach infrastructure in practice. In my own Docker-based PaaS environment, I worked with centralized routing, reverse proxying and SSL automation through Traefik, relational databases such as PostgreSQL and MariaDB, Redis caching, and Grafana monitoring. That experience taught me to look at the full request path: routing, application instances, caching, database pressure, and observability, instead of only increasing the number of servers.

After stabilizing the service, I would investigate the root cause and focus on prevention. I would review slow queries, optimize indexes, improve the caching strategy, add alerts before critical thresholds are reached, run load tests, configure autoscaling carefully, and consider read replicas if the workload is read-heavy. In Kubernetes, I would use Horizontal Pod Autoscaling for the application layer, but combine it with database-aware limits, connection pooling, and proper readiness/liveness probes so that scaling does not overload the database.

For automated infrastructure improvements, I would implement monitoring and alerting with tools such as Prometheus and Grafana, define clear SLO-based alerts for latency, error rate, database CPU, connection count, queue depth, and consumer lag, and use infrastructure-as-code or GitOps practices to keep deployment configuration consistent. I would also include load testing in the release process so that capacity problems are found before production traffic reaches the system.

The main principle is to stabilize first, then remove the root cause. Immediate mitigation protects users during the outage, while monitoring, caching, autoscaling, database optimization, graceful degradation, circuit breakers, and load testing reduce the chance of the same issue happening again.

## Task 2: Python Microservice Works Locally but Fails in Staging with "No module" Errors

If a Python microservice runs on a developer's laptop but fails in staging with `No module named ...` errors, I would first assume that the local environment and staging environment are not identical. The most common causes are missing dependencies, incomplete `requirements.txt`, different Python versions, incorrect Docker image build steps, wrong working directory, `PYTHONPATH` issues, or the application being started with a different import path.

My first step would be to reproduce the problem in a clean environment instead of relying on the developer's laptop. Local machines often contain globally installed packages, cached dependencies, or virtual environments that hide missing dependency problems. Staging should only use dependencies that are explicitly declared and installed during the build.

I would check:

- whether the missing module is listed in `requirements.txt` or another dependency file
- whether dependencies are pinned with exact versions or managed with a lockfile
- whether the correct Python version is used locally, in Docker, and in staging
- whether the developer uses a local virtual environment while staging uses system Python or a container
- whether dependencies are installed during the Docker image build
- whether the Dockerfile copies the correct files into the image
- whether the service is started from the correct working directory
- whether `PYTHONPATH`, relative imports, package structure, and the module entrypoint are correct
- whether staging is actually running the newly built image

A common example is that the developer installed a package locally with `pip install`, but forgot to add it to `requirements.txt`. It works on the laptop because the module exists locally, but fails in staging because staging only installs what is declared in the project. Another common issue is that the service is started from a different working directory in the container, so relative imports that work locally fail after deployment.

To resolve this, I would first identify the missing module, add it to the dependency definition, rebuild the Docker image, and redeploy the service. I would also verify that the Dockerfile installs dependencies in the same way every time. In this repository, the Dockerfile is:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN python -m pip install --upgrade pip \
 && pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "-m", "app"]
```

The reason for copying `requirements.txt` before copying the full source code is Docker layer caching. Dependencies are only reinstalled when the dependency file changes, which makes builds faster and more predictable. The `--no-cache-dir` option keeps the image smaller, and `python -m app` helps avoid some import-path issues compared with running a random file directly.

For package management, I would make sure that dependencies are clearly defined and versioned. For a simple service, `requirements.txt` is acceptable, but for better reproducibility I would prefer exact version pins or a lock-based approach such as pip-tools, Poetry, or another dependency management tool. The important principle is that staging should not depend on manually installed packages or anything that exists only on a developer's laptop.

I would also add a CI verification step before building and deploying the Docker image:

```yaml
verify_dependencies:
  stage: verify
  image: python:3.12-slim
  script:
    - python -m pip install --upgrade pip
    - pip install --no-cache-dir -r requirements.txt
    - python -m compileall .
    - python -c "import app"
```

This is useful because it tests the service in a clean container. The pipeline installs only the dependencies declared in `requirements.txt`, compiles the Python files, and checks whether the application can be imported. If a module is missing, the pipeline fails before the image is deployed to staging.

The key principle is to make the staging environment reproducible and independent from the developer's laptop. Dependencies should be declared, pinned or locked, installed during the Docker image build, verified in CI, packaged into a versioned Docker image, and then deployed through a controlled process.

My immediate mitigation would be to identify the missing module, update the dependency file or Docker build process, rebuild the image, and redeploy it. For long-term prevention, I would use clean container-based dependency checks, consistent Python versions, correct package or module structure, versioned dependencies, Dockerized builds, and CI validation before deployment.

## Task 3: Mitigating Message-Based Data Exchange Risk of Data Loss in Microservices

In a microservice architecture, message-based communication can fail in many ways: a service can crash while processing a message, the broker can be temporarily unavailable, a deployment can interrupt a consumer, or a downstream system can reject the data. Because of this, I would not rely on direct fire-and-forget communication between services. For important business data, I would use a durable message broker such as RabbitMQ, Kafka, or a managed queue service.

In the context of this role, RabbitMQ would be a very relevant choice. I would configure durable queues, persistent messages, manual acknowledgements, retry handling, and dead-letter queues. The goal is that a message is not lost just because a consumer restarts, crashes, or is temporarily unavailable.

The first important principle is to acknowledge a message only after successful processing. A bad pattern is to receive a message, acknowledge it immediately, and then process it. If the service crashes during processing, the broker considers the message completed and it can be lost.

A safer pattern is:

```text
receive message
process message successfully
commit database transaction
acknowledge message
```

If the consumer crashes before the acknowledgement, the broker can redeliver the message.

The second principle is to use retries with backoff. Temporary failures such as database unavailability, network issues, or downstream service timeouts should not immediately cause data loss. I would configure retries with increasing delay, for example after 5 seconds, 30 seconds, 2 minutes, and 10 minutes. This avoids tight retry loops that can overload the system even more during an incident.

If a message still fails after several retries, I would not delete it. I would move it to a dead-letter queue. A dead-letter queue allows engineers to inspect failed messages, understand the reason for failure, fix the issue, and replay the messages later if needed. This is important because silent message loss is much more dangerous than visible failure.

Another important principle is idempotency. Most real systems provide at-least-once delivery, not perfect exactly-once delivery. This means a message may be delivered more than once. Therefore, consumers must be safe to run twice. For example, each event should have a unique `message_id` or `event_id`, and the consumer should check whether that event has already been processed before applying changes. This prevents duplicated database writes, duplicated emails, duplicated payments, or duplicated integrations.

In practice, exactly-once delivery is usually achieved through idempotency, deduplication, and transactional design rather than relying only on broker guarantees. Because of that, I would normally choose at-least-once delivery with idempotent consumers for business systems.

I would also use the transactional outbox pattern for services that both update their own database and publish events. A common risk is this flow:

```text
save order to database
publish OrderCreated event
```

If the database write succeeds but message publishing fails, other services never receive the event. With the outbox pattern, the service saves both the business data and the event in the same database transaction:

```text
begin transaction
save business data
save event to outbox table
commit transaction
background publisher reads outbox
publish event to broker
mark event as published
```

This ensures that the business data change and the event are saved together in the same database transaction. As a result, the system avoids a situation where the database is updated but the event is never published to other services.

I would also include metadata in every message, for example:

```json
{
  "message_id": "uuid",
  "correlation_id": "request-trace-id",
  "event_type": "OrderCreated",
  "schema_version": 1,
  "created_at": "2026-05-04T10:00:00Z"
}
```

`message_id` helps with deduplication, `correlation_id` helps with tracing, `schema_version` helps with compatibility between independently deployed services, and `created_at` helps with auditing and latency monitoring. For schema evolution, I would use JSON Schema, Avro, or Protobuf with a schema registry where appropriate. The important rule is to avoid breaking consumers when services are deployed independently.

For deployments, I would make sure that message consumers shut down gracefully. A service should stop accepting new messages, finish the message it is currently processing, acknowledge only after success, and then exit cleanly. In Kubernetes this can be supported with readiness probes, liveness probes, `terminationGracePeriodSeconds`, and `preStop` hooks. This reduces the risk of losing or duplicating work during rolling deployments.

Monitoring is also essential. I would monitor queue depth, consumer lag, message age, retry count, dead-letter queue size, publish failures, broker availability, and processing latency. Tools such as Prometheus, Grafana, OpenTelemetry, and Elastic Stack can help detect problems before they become data loss incidents. For example, I would alert if the dead-letter queue has messages, if consumer lag keeps increasing, or if the oldest unprocessed message is older than an acceptable threshold.

In summary, I would mitigate message data loss by using durable queues, persistent messages, manual acknowledgements, retries with backoff, dead-letter queues, idempotent consumers, transactional outbox, message IDs, schema versioning, monitoring, and graceful deployment practices. The main idea is that failures should be recoverable, visible, and safe to retry instead of causing silent data loss.

## Task 4: GitLab CI/CD Pipeline for Docker, Artifactory, and Argo CD

Below is the GitLab CI/CD pipeline currently used in this repository. It verifies a local Python project, builds a Docker image, scans the image, pushes it to Artifactory, and deploys the new image using Argo CD. This example assumes that the repository contains a Dockerfile and a `requirements.txt`, and that the Argo CD application already exists.

```yaml
stages:
  - verify
  - build
  - scan
  - deploy

variables:
  IMAGE_NAME: "$ARTIFACTORY_DOCKER_REGISTRY/$ARTIFACTORY_DOCKER_REPO/$CI_PROJECT_NAME"
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"
  DOCKER_HOST: "tcp://docker:2375"
  DOCKER_TLS_CERTDIR: ""

verify_dependencies:
  stage: verify
  image: python:3.12-slim
  script:
    - python -m pip install --upgrade pip
    - pip install --no-cache-dir -r requirements.txt
    - python -m compileall .
    - python -c "import app"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

build_image:
  stage: build
  image: docker:27
  services:
    - name: docker:27-dind
  script:
    - echo "$ARTIFACTORY_PASSWORD" | docker login -u "$ARTIFACTORY_USER" --password-stdin "$ARTIFACTORY_DOCKER_REGISTRY"
    - docker build --pull --cache-from "$IMAGE_NAME:buildcache" -t "$IMAGE_NAME:$IMAGE_TAG" -t "$IMAGE_NAME:buildcache" .
    - docker push "$IMAGE_NAME:$IMAGE_TAG"
    - docker push "$IMAGE_NAME:buildcache"
  needs:
    - verify_dependencies
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

scan_image:
  stage: scan
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL "$IMAGE_NAME:$IMAGE_TAG"
  needs:
    - build_image
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

deploy_with_argocd:
  stage: deploy
  image: argoproj/argocd:v2.11.3
  script:
    - argocd login "$ARGOCD_SERVER" --username "$ARGOCD_USERNAME" --password "$ARGOCD_PASSWORD" --grpc-web
    - argocd app set "$ARGOCD_APP" --kustomize-image "$IMAGE_NAME=$IMAGE_NAME:$IMAGE_TAG"
    - argocd app sync "$ARGOCD_APP" --prune --timeout 300
    - argocd app wait "$ARGOCD_APP" --health --sync --timeout 300
  needs:
    - scan_image
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

I separated the pipeline into verify, build, scan, and deploy stages. The reason for this separation is safety and traceability. The application is first checked, then packaged, then scanned for known vulnerabilities, and only after that deployed. If dependency verification or image scanning fails, the pipeline stops before deploying a broken or risky Docker image.

The `verify_dependencies` stage uses a clean `python:3.12-slim` image to install dependencies from `requirements.txt`, compile the Python files, and test importing the application. This is important because it catches missing Python modules before deployment. It also avoids relying on the developer's laptop, where some packages may already be installed globally. The staging environment should be reproducible and should only use explicitly declared dependencies.

The `build_image` stage uses Docker-in-Docker to build the image and push it to Artifactory. The image is tagged with `CI_COMMIT_SHORT_SHA` so that every image is traceable to a specific Git commit. If a deployment fails, it is easier to identify which version caused the issue and roll back to a previous image.

I also included a simple Docker layer cache image. The build pulls a previous `buildcache` image if available and pushes an updated cache tag after the build. This can speed up repeated builds because unchanged layers do not need to be rebuilt every time.

The `scan_image` stage uses Trivy to scan the built image for `HIGH` and `CRITICAL` vulnerabilities before deployment. This is important because CI/CD should not only automate delivery, but also reduce operational and security risk before the image reaches staging or production.

The pipeline logs in to Artifactory using GitLab CI/CD variables such as `ARTIFACTORY_USER` and `ARTIFACTORY_PASSWORD`. Credentials should not be hardcoded in the repository. They should be stored as protected and masked CI/CD variables. This is safer and easier to manage.

The `deploy_with_argocd` stage logs in to Argo CD, updates the image tag, synchronizes the application, and waits until it becomes healthy. This makes deployment controlled and observable. The pipeline does not only push an image; it also verifies that Argo CD has synced the application and that the deployment has reached a healthy state.

The deployment step is manual on the `main` branch. This gives the team control before changing the staging or production environment. The verification, build, and scan can happen automatically, but deployment can still require human approval.

In this example, I use `argocd app set --kustomize-image`, so the example assumes that the Argo CD application is based on Kustomize. If the application uses Helm, I would update the image repository and tag through Helm values instead. In a production setup, I would usually avoid changing the Argo CD application directly from the pipeline. Instead, I would update a GitOps repository, for example a Helm values file or Kustomize overlay, and let Argo CD reconcile automatically from Git. This keeps Git as the single source of truth and makes changes easier to review, audit, and roll back.

Overall, this pipeline follows the principle of failing early, building reproducibly, scanning before deployment, storing a versioned artifact, and deploying in a controlled Argo CD-based process.