# Roadmap

This document defines the order in which SecOpsCore is built: the phases, the milestones
inside them, and the exit criteria that tell us a milestone is finished. The requirements
say *what* the system does, the architecture says *how* it is built, and the roadmap says
*in which order* it is built.

- **Status:** Draft
- **Last updated:** 2026-11-29

## 1. Purpose and how to read this document

### 1.1 What a milestone is

A milestone is a slice of work that ends with something runnable that can be demonstrated.
Every milestone states:

- the **repositories** it creates or changes,
- the **requirements** it satisfies, with their MoSCoW priority,
- what must be **written first**, because a document is cheaper to fix than code,
- the **decisions to record** as ADRs,
- the **exit criteria**: observable facts that must hold before the milestone is Done.

Exit criteria are written as things you can see or run ("a request without a token gets
401"), not as activities ("implement authentication"). An activity can be finished without
the system working. An observable criterion cannot.

### 1.2 Why there are no dates

Time is not a constraint for this project (see section 6 of `REQUIREMENTS.md`), and dates
for a one-person learning project would be invented and go stale. The order and the exit
criteria carry the information instead.

The trade-off: the roadmap cannot show slippage. For a solo project that is acceptable,
because progress is measured by milestone status, not by a calendar.

### 1.3 Status values and sprints

| Status      | Meaning                                                                           |
|-------------|-----------------------------------------------------------------------------------|
| Planned     | Not started.                                                                      |
| In progress | Work has started and at least one exit criterion is not yet met.                  |
| Done        | Every exit criterion holds, and the release, if the milestone has one, is tagged. |

A **sprint** is a batch of work that ends with a coherent set of commits and, usually, a
release. It is not a time box. Sprints 1 and 2 make up Phase 0. From Phase 1 onward, a
sprint normally covers one milestone.

## 2. Phases and milestones at a glance

The phases follow the development order in `CLAUDE.md`: documentation and contracts first, a
walking skeleton, features one vertical slice at a time, then hardening, then machine
learning. Phase 5 collects the optional work.

```mermaid
flowchart LR
    P0["📚 Phase 0<br/>Documentation<br/>and contracts"]
    P1["🦴 Phase 1<br/>Walking skeleton"]
    P2["🧩 Phase 2<br/>Core slices"]
    P3["🛡️ Phase 3<br/>Platform and DevSecOps<br/>hardening"]
    P4["🤖 Phase 4<br/>Machine learning"]
    P5["✨ Phase 5<br/>Extensions"]

    P0 --> P1
    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> P5

    classDef pipeline fill:#F1F5F9,stroke:#64748B,color:#1E293B,stroke-width:1.5px

    class P0,P1,P2,P3,P4,P5 pipeline

    linkStyle default stroke:#94A3B8,stroke-width:2px
```

| Phase   | Goal                                                        | Status      |
|---------|-------------------------------------------------------------|-------------|
| Phase 0 | Agree what to build, how, and through which interfaces      | In progress |
| Phase 1 | Prove the foundations with the thinnest end-to-end service  | Planned     |
| Phase 2 | Deliver every Must feature, one vertical slice at a time    | Planned     |
| Phase 3 | Make the platform deployable, secure, observable and robust | Planned     |
| Phase 4 | Add anomaly detection and its evaluation                    | Planned     |
| Phase 5 | Add the optional extras, in the order that adds most value  | Planned     |

| ID   | Milestone                         | Depends on | Status      |
|------|-----------------------------------|------------|-------------|
| M0.1 | Documentation baseline            | None       | Done        |
| M0.2 | Process and contracts             | M0.1       | In progress |
| M1.1 | Walking skeleton: ingestion       | M0.2       | Planned     |
| M2.1 | Store and search                  | M1.1       | Planned     |
| M2.2 | Secure the edge                   | M2.1       | Planned     |
| M2.3 | Simulator                         | M2.2       | Planned     |
| M2.4 | Rule-based detection              | M2.3       | Planned     |
| M2.5 | Incidents                         | M2.4       | Planned     |
| M2.6 | Notifications                     | M2.5       | Planned     |
| M2.7 | Dashboard                         | M2.2, M2.5 | Planned     |
| M2.8 | Ingestion extensions              | M2.2       | Planned     |
| M3.1 | CI/CD and DevSecOps pipeline      | Phase 2    | Planned     |
| M3.2 | Kubernetes and GitOps             | M3.1       | Planned     |
| M3.3 | Secrets and service identity      | M3.2       | Planned     |
| M3.4 | Observability                     | M3.2       | Planned     |
| M3.5 | Resilience, performance, runbooks | M3.3, M3.4 | Planned     |
| M4.1 | Training data and ML documents    | M3.5       | Planned     |
| M4.2 | Anomaly scoring                   | M4.1       | Planned     |
| M5   | Extensions                        | M4.2       | Planned     |

## 3. Principles

These choices shape the order. Each one has a cost, stated here so the plan can be
challenged.

- **Documents and contracts first.** Services are built against interfaces that were agreed
  before any code existed. The cost is a slower start and the risk of designing in the dark.
  Phase 1 tests the documents against real code, and contracts are versioned, so a mistake
  can be corrected.
- **A walking skeleton before features.** A walking skeleton is the thinnest possible
  implementation that runs end to end and exercises the build, the tests, the container, the
  pipeline and the messaging. The first service looks trivial, but every later service
  copies its foundations, so mistakes are found once and early.
- **Vertical slices, not horizontal layers.** A vertical slice delivers a behaviour through
  every service it touches. The alternative, finishing all of ingestion and then all of
  storage, postpones integration to the end, where problems are most expensive. The cost of
  slices is more cross-repository changes per step (see
  [ADR-0002](adr/0002-use-a-multi-repository-layout.md)), which contracts-first work reduces.
- **Must before Should before Could, unless a dependency says otherwise.** The priorities
  in `REQUIREMENTS.md` decide the order. Where a lower-priority item blocks a higher one, it
  moves forward and keeps its priority. Phase 4 needs labelled training data, so
  FR-SIM-03 is delivered there although it is a Could.
- **Security from the first slice, hardening later.** Authentication and role checks arrive
  in M2.2, before most services exist, so later services are built secure from their first
  line. Adding them after every service existed would mean changing every service. The
  platform-level work (TLS, secrets, scanning, network policy) is Phase 3.
- **Docker Compose first, Kubernetes later.** Compose gives a fast daily loop while the
  services are small. Kubernetes with GitOps arrives in Phase 3, when there is something
  worth deploying. The cost is that surprises of the real environment appear late. The
  mitigation is in section 14.
- **Documents just in time.** A document is written shortly before the work that needs it,
  so it is tested by use and does not go stale (section 12).
- **Master is always green.** Every milestone leaves the system building and its tests
  passing.

## 4. Definition of done for a service

These conditions apply to every service repository from its first milestone. They are the
reason Phase 3 is hardening and not repair work.

- It builds and tests in CI on every push.
- It has unit, integration and contract tests. Integration tests use real dependencies in
  containers (NFR-MNT-02).
- It exposes health and metrics endpoints and writes structured logs that carry a trace
  identifier (NFR-OBS-01, NFR-OBS-02).
- It runs as a non-root container, takes its configuration from the environment, and keeps
  no secret in the repository or the image (NFR-SEC-02, NFR-SEC-04).
- It validates all input (NFR-SEC-03).
- Its interfaces are described in `contracts` (NFR-MNT-05).
- It runs in the Docker Compose setup (NFR-OPS-02).
- It has a `README.md`, a short `docs/` folder that links back to this repository, and a
  `CHANGELOG.md` with the change under `Unreleased`.
- Its commits follow the conventions and name the requirement IDs they implement
  (NFR-MNT-04).

The trade-off: the first service takes longer to finish. In return, no later phase has to
go back and add basics to services that already exist.

## 5. Phase 0: documentation and contracts

| ID   | Milestone              | Outcome                                                                                                                                                    | Status      |
|------|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| M0.1 | Documentation baseline | Requirements, glossary, architecture, ADR-0001 to ADR-0008, `docs` released as `v0.1.0`.                                                                   | Done        |
| M0.2 | Process and contracts  | This roadmap, the branching ADR and `GIT_WORKFLOW.md`, the schema format ADR, `EVENT_CATALOG.md`, the `contracts` repository, `docs` released as `v0.2.0`. | In progress |

**M0.2 exit criteria**

- The branching strategy, the commit, versioning and tagging rules, and the changelog and
  release flow are written down and linked from the README.
- The schema format and the compatibility policy are decided and recorded in an ADR.
- The event catalog defines every topic and queue with its key, retention, producer,
  consumers and schema, plus the event envelope and the rule for unique event identifiers.
- The `contracts` repository holds the schemas for the envelope and the first event types,
  can be validated with one documented command, and is tagged `v0.1.0`.

## 6. Phase 1: walking skeleton

### M1.1 Walking skeleton: ingestion

**Goal.** One service, running end to end on a developer machine. An event enters over REST,
is validated and normalized, and lands on the event stream. It is built, tested and
containerized the way every later service will be. There is no authentication yet. The
service is open on localhost, and this is stated in its documentation.

**Repositories.** New: `ingestion-service` and `platform`. At this stage `platform` holds only
the Docker Compose setup and the broker. `contracts` receives its first OpenAPI
specification, written before the code (contract-first).

**Requirements.** FR-ING-01, FR-ING-03, FR-ING-05, NFR-REL-01, NFR-OBS-01, NFR-OBS-02,
NFR-MNT-01, NFR-MNT-02, NFR-MNT-05, NFR-OPS-02, NFR-SEC-02. All are Must except NFR-OPS-02.

**Written first.** `API_GUIDELINES.md`, `CODING_STANDARDS.md` (Java part),
`TESTING_STRATEGY.md`, `DEVELOPMENT.md`, then the OpenAPI specification.

**Decisions to record.** Java version and build tool in `CODING_STANDARDS.md`, or in an ADR
if alternatives are weighed.

**Exit criteria**

- A valid event posted to the service is acknowledged only after it is durably on the stream.
  A console consumer shows the normalized event with the original payload inside it
  ([ADR-0008](adr/0008-carry-the-original-payload-inside-the-normalized-event.md)).
- An invalid event is rejected with a descriptive error, and nothing is published.
- CI builds the service, runs unit, integration (with a real broker in a container) and
  contract tests, and builds the container image.
- Health and metrics endpoints respond, and logs are structured with a trace identifier.
- `docker compose up` in `platform` starts the broker and the service.

**Releases proposed.** `ingestion-service` `v0.1.0`, `platform` `v0.1.0`, `contracts` `v0.2.0`.

## 7. Phase 2: core slices

Each slice adds a behaviour that can be demonstrated. At the end of the phase, one scenario
runs through the whole platform: the simulator attacks, a detection rule raises an alert,
an incident is opened, a notification is sent, and an analyst resolves the incident in the
dashboard.

A Should item may be moved to Phase 5 by a commit that says so and names the item. Nothing
is dropped silently.

### M2.1 Store and search

**Goal.** Every accepted event is stored in its original form and can be found again.

**Repositories.** New: `search-service`. `platform` adds MongoDB and Elasticsearch to the
Compose setup. `contracts` receives the search API specification.

**Requirements.** FR-STO-01, FR-STO-03, FR-STO-04 (Must). FR-STO-02 (Should). NFR-REL-02
(Must).

**Written first.** The MongoDB and Elasticsearch parts of `DATA_MODEL.md`.

**Decisions to record.** Give every service its own database (planned in section 11.3 of
`ARCHITECTURE.md`).

**Exit criteria**

- Events published by the ingestion service are stored in their original form and are found
  by text, field, time range, source and type, with pagination.
- Delivering the same event twice leaves one stored copy.
- Restarting the service loses no events.
- Events older than the configured retention period are deleted.

### M2.2 Secure the edge

**Goal.** Only known clients and users reach the platform, and each service still enforces
its own roles ([ADR-0006](adr/0006-keep-the-api-gateway-as-the-single-http-entry-point.md)).

**Repositories.** New: `api-gateway`. `platform` adds Keycloak and Redis. `ingestion-service`
and `search-service` validate tokens and enforce roles.

**Requirements.** FR-IAM-01 (token flow), FR-IAM-02, FR-IAM-03, FR-ING-04 (Must). FR-IAM-04,
FR-ING-06 (Should). NFR-SEC-03 (Must).

**Written first.** The threat model for the exposed surface and the authentication and
authorization document, both under `security/`.

**Decisions to record.** Use Keycloak as identity provider (planned in section 11.3 of
`ARCHITECTURE.md`).

**Exit criteria**

- An event source with its own client credentials can submit events.
- A request without a token gets 401. A token without the required role gets 403 from the
  service itself, even when the gateway let the request through.
- A client that exceeds its rate limit gets 429, and a different client is not affected.
- Users and roles exist only in Keycloak.

**Known exception.** Traffic stays on localhost over plain HTTP in Compose. TLS arrives with
the ingress in M3.2. Until then this is a documented exception to NFR-SEC-01.

### M2.3 Simulator

**Goal.** A source of realistic and attack traffic, so everything after this milestone can
be tested and demonstrated
([ADR-0007](adr/0007-keep-the-simulator-in-its-own-repository.md)).

**Repositories.** New: `simulator`. Its language is decided here and recorded.

**Requirements.** FR-SIM-01, FR-SIM-02 (Should).

**Exit criteria**

- The simulator sends normal traffic at a configurable rate through the gateway, using its
  own client identity.
- It injects labelled brute-force and port-scan scenarios.
- The generated events can be found through the search API, with their labels.

### M2.4 Rule-based detection

**Goal.** Attacks in the event stream become alerts.

**Repositories.** New: `detection-service`. `platform` adds PostgreSQL for rules. `contracts`
receives the alert schema.

**Requirements.** FR-DET-01, FR-DET-02, FR-DET-03, FR-DET-05 (Must). FR-DET-04 (Should).
NFR-REL-02, NFR-SCA-02.

**Written first.** The rules part of `DATA_MODEL.md` and the meaning of each built-in rule.

**Decisions to record.** How rule changes reach `detection-service` (open decision in
section 11.1 of `ARCHITECTURE.md`).

**Exit criteria**

- The simulator's brute-force scenario produces an alert that references the events that
  triggered it. Port scanning and impossible travel do the same.
- A defined run of normal traffic produces no alerts.
- Replaying the same events does not produce duplicate alerts.
- A rule threshold changed by an administrator takes effect without a redeployment.

### M2.5 Incidents

**Goal.** Alerts become incidents that can be handled and audited.

**Repositories.** New: `incident-service`. `platform` adds RabbitMQ.

**Requirements.** FR-INC-01, FR-INC-02, FR-INC-03, FR-INC-05 (Must). FR-INC-04, FR-INC-06
(Should). NFR-REL-02.

**Exit criteria**

- Every alert is stored with its severity, source and related events.
- Related alerts are grouped into one incident, and replaying alerts creates no duplicate
  incident.
- An incident moves through open, investigating, resolved and false positive.
- Every change is in the audit trail with who made it and when.
- A notification request is published after the database commit, even when the service
  crashes between the commit and the publish (outbox pattern).

### M2.6 Notifications

**Goal.** An analyst is told when something serious happens.

**Repositories.** New: `notification-service`. `platform` adds a local test mail server.

**Requirements.** FR-NOT-01 (Must). FR-NOT-02 (Should). NFR-REL-03.

**Exit criteria**

- An incident at or above the configured severity triggers an email or a webhook.
- A failing delivery is retried with increasing delay and ends in the dead-letter queue.
- Stopping `notification-service` does not stop ingestion.

### M2.7 Dashboard

**Goal.** Analysts and administrators use the platform through a web interface.

**Repositories.** New: `dashboard`.

**Requirements.** FR-IAM-01 (browser flow), FR-DSH-02, FR-DSH-03, FR-DSH-04 (Must).
FR-DSH-01, FR-DSH-05, FR-DSH-06, FR-STO-05 (Should).

**Written first.** The TypeScript part of `CODING_STANDARDS.md` and a learning note on the
authorization code flow with PKCE.

**Exit criteria**

- A user signs in through the standard flow and sees only what the role allows.
- An analyst searches events, triages alerts, and opens an incident with its alerts, events
  and history on a timeline.
- An administrator manages detection rules.
- The live feed and the summary charts work, or their move to Phase 5 is recorded.

### M2.8 Ingestion extensions

**Goal.** More ways to send events.

**Repositories.** `ingestion-service`.

**Requirements.** FR-ING-02, FR-ING-07 (Should).

**Decisions to record.** How syslog senders authenticate (open decision in section 11.1 of
`ARCHITECTURE.md`).

**Exit criteria**

- Events sent over syslog (RFC 5424) are authenticated, normalized and published exactly like
  REST events.
- A batch request is accepted, and the handling of a batch that contains invalid events is
  specified and tested.

## 8. Phase 3: platform and DevSecOps hardening

The services already run in Compose. This phase makes the platform deployable, secure,
observable and robust, in the order each step needs the previous one.

### M3.1 CI/CD and DevSecOps pipeline

**Repositories.** Every service repository, plus shared workflow definitions in `platform`.

**Requirements.** NFR-SEC-06, NFR-SEC-03 (dynamic testing), NFR-MNT-02 (coverage gate). All
Must.

**Decisions to record.** The choice of scanning tools.

**Exit criteria**

- Every push builds, tests, and scans code, dependencies and container images.
- A high-severity finding fails the pipeline.
- Images are published to a container registry with version tags.
- A dynamic scan runs against the running platform.
- The coverage gate on domain logic is enforced.

### M3.2 Kubernetes and GitOps

**Repositories.** `platform`: Helm charts, Argo CD applications, namespaces, ingress.

**Requirements.** NFR-OPS-01, NFR-OPS-03, NFR-SEC-01, NFR-SCA-01 (Must). NFR-SEC-04
(Should).

**Written first.** `DEPLOYMENT.md`.

**Decisions to record.** Use Helm and Argo CD for deployment (planned in section 11.3 of
`ARCHITECTURE.md`).

**Exit criteria**

- On a clean machine, one command creates the local cluster, and committing to Git brings the
  whole platform up. Nobody runs `kubectl apply` by hand.
- External traffic uses TLS.
- Scaling a stateless service to two replicas works.
- A workload in one namespace cannot reach a namespace that policy does not allow.
- Services run as non-root with resource limits.

### M3.3 Secrets and service identity

**Repositories.** `platform`, plus every service for secret loading.

**Requirements.** NFR-SEC-02 (completed), NFR-SEC-05, NFR-SEC-07 (Should).

**Decisions to record.** Use Vault for secrets (planned). The mechanism for service-to-service
authentication (open decision in section 11.1 of `ARCHITECTURE.md`).

**Exit criteria**

- Services read their secrets from Vault at start-up.
- Secret scanning in CI finds no secret in Git or in an image.
- A service-to-service call without valid credentials is rejected.
- The audit log cannot be modified through the application.

### M3.4 Observability

**Repositories.** `platform`: collector, metrics, logs, traces, dashboards and alert rules
([ADR-0005](adr/0005-use-the-grafana-stack-with-alloy-for-observability.md)).

**Requirements.** NFR-OBS-03, NFR-OBS-04 (Should). NFR-OBS-01 and NFR-OBS-02 are verified
across all services.

**Written first.** `OBSERVABILITY.md` and `SLOs.md`.

**Exit criteria**

- One event can be followed as a single trace from the gateway through the broker to every
  consumer.
- Logs can be found by trace identifier.
- Dashboards show the health and the main service level indicators of each service.
- Breaking a service level objective raises an alert.

### M3.5 Resilience, performance and runbooks

**Repositories.** All.

**Requirements.** NFR-PERF-01, NFR-PERF-02, NFR-PERF-03, NFR-REL-04, NFR-OPS-04 (Should).
NFR-REL-01 and NFR-REL-03 are verified under failure.

**Written first.** `INCIDENT_RESPONSE.md` and the first runbooks.

**Exit criteria**

- A load test using the simulator reports measured throughput and latency against the
  targets. Targets that turn out unrealistic are changed through the normal requirements
  change process, not ignored.
- Killing a service, the broker or a database in turn loses no accepted event.
- Each failure mode that was tested has a runbook.
- Services handle unavailable dependencies with timeouts, retries and circuit breakers.

## 9. Phase 4: machine learning

### M4.1 Training data and ML documents

**Repositories.** `simulator`, and the `ml/` folder in `docs`.

**Requirements.** FR-SIM-03 (Could, delivered here because M4.2 depends on it).

**Exit criteria**

- The simulator produces labelled data sets that are reproducible from a seed.
- The data set description in `ml/` states how the data was generated and its limits.

### M4.2 Anomaly scoring

**Goal.** Behaviour that no rule describes is still flagged.

**Repositories.** New: `anomaly-service` (Python).

**Requirements.** FR-ANO-01, FR-ANO-02 (Must). FR-ANO-03 (Should). NFR-SCA-02.

**Decisions to record.** Where model files are stored, and how per-entity ordering is kept
(both open decisions in section 11.1 of `ARCHITECTURE.md`).

**Exit criteria**

- Behaviour aggregated per user or source address over a time window receives a score.
- A score above the configured threshold produces an alert that becomes an incident.
- Every score records the model version that produced it.
- The model card in `ml/` reports precision and recall on held-out labelled scenarios, and
  states that the model was trained on synthetic data.

## 10. Phase 5: extensions

These items are optional. They are taken in the order that adds the most value at the time,
and every one is a Could or a Should that was moved here by a recorded commit.

| Item                                                                 | Requirement |
|----------------------------------------------------------------------|-------------|
| Rules defined in a documented rule format                            | FR-DET-06   |
| Retraining a model offline and deploying it as a new version         | FR-ANO-04   |
| Notification channels and thresholds configured by an administrator  | FR-NOT-03   |
| Masking of sensitive fields before storage and display               | NFR-SEC-08  |
| An accessibility review of the dashboard                             | NFR-USA-01  |
| Whether `search-service` should be split (review after the skeleton) | None        |

## 11. Repositories and releases

A repository is created in the milestone that first needs it. Each version is a proposal:
a tag is created only after approval, with the reasoning stated.

| Repository             | Created in | First release proposed                     |
|------------------------|------------|--------------------------------------------|
| `docs`                 | Exists     | `v0.1.0` done, `v0.2.0` at the end of M0.2 |
| `.github`              | Exists     | None, it is a profile page                 |
| `contracts`            | M0.2       | `v0.1.0` at the end of M0.2                |
| `ingestion-service`    | M1.1       | `v0.1.0` at the end of M1.1                |
| `platform`             | M1.1       | `v0.1.0` at the end of M1.1                |
| `search-service`       | M2.1       | `v0.1.0` at the end of M2.1                |
| `api-gateway`          | M2.2       | `v0.1.0` at the end of M2.2                |
| `simulator`            | M2.3       | `v0.1.0` at the end of M2.3                |
| `detection-service`    | M2.4       | `v0.1.0` at the end of M2.4                |
| `incident-service`     | M2.5       | `v0.1.0` at the end of M2.5                |
| `notification-service` | M2.6       | `v0.1.0` at the end of M2.6                |
| `dashboard`            | M2.7       | `v0.1.0` at the end of M2.7                |
| `anomaly-service`      | M4.2       | `v0.1.0` at the end of M4.2                |

Release rules, as a proposal:

- Repositories stay on `0.x` while their interface can still change. A repository moves to
  `1.0.0` when its Must requirements are met and it has been deployed through the full
  pipeline of Phase 3.
- `docs` is tagged at the end of each phase, and moves to `1.0.0` when Phase 4 is done.
- A change to `contracts` that breaks compatibility is a major version, according to the
  compatibility policy that the schema format ADR defines.

## 12. Documents by phase

Documents are written just before the first work that needs them. Any `learning/` note is
written when its technology is first used.

| Document                            | Written before | Why then                                                               |
|-------------------------------------|----------------|------------------------------------------------------------------------|
| `GIT_WORKFLOW.md`                   | M0.2           | The first new repository needs the rules.                              |
| `EVENT_CATALOG.md`                  | M0.2           | The first schemas encode its decisions.                                |
| `API_GUIDELINES.md`                 | M1.1           | The first OpenAPI specification follows it.                            |
| `CODING_STANDARDS.md`               | M1.1           | The first Java code follows it. The TypeScript part comes before M2.7. |
| `TESTING_STRATEGY.md`               | M1.1           | The first service needs the test levels defined.                       |
| `DEVELOPMENT.md`                    | M1.1           | The first Compose setup needs setup instructions.                      |
| `DATA_MODEL.md`                     | M2.1           | The first datastore design. Extended per service.                      |
| `security/`                         | M2.2           | The first exposed surface needs a threat model.                        |
| `DEPLOYMENT.md`                     | M3.2           | The first Kubernetes deployment.                                       |
| `OBSERVABILITY.md`, `SLOs.md`       | M3.4           | The observability stack and its targets.                               |
| `INCIDENT_RESPONSE.md`, `runbooks/` | M3.5           | The first failure drills.                                              |
| `ml/`                               | M4.1           | The first training data.                                               |

## 13. Requirements coverage

Every requirement has a milestone. Requirements marked "from M1.1" are part of the
definition of done in section 4 and apply to every service afterwards.

| Requirements                       | Milestone                              |
|------------------------------------|----------------------------------------|
| FR-ING-01, FR-ING-03, FR-ING-05    | M1.1                                   |
| FR-ING-04, FR-ING-06               | M2.2                                   |
| FR-ING-02, FR-ING-07               | M2.8                                   |
| FR-STO-01 to FR-STO-04             | M2.1                                   |
| FR-STO-05                          | M2.7                                   |
| FR-DET-01 to FR-DET-05             | M2.4                                   |
| FR-DET-06                          | M5                                     |
| FR-ANO-01 to FR-ANO-03             | M4.2                                   |
| FR-ANO-04                          | M5                                     |
| FR-INC-01 to FR-INC-06             | M2.5                                   |
| FR-NOT-01, FR-NOT-02               | M2.6                                   |
| FR-NOT-03                          | M5                                     |
| FR-DSH-01 to FR-DSH-06             | M2.7                                   |
| FR-IAM-01                          | M2.2 (token flow), M2.7 (browser flow) |
| FR-IAM-02 to FR-IAM-04             | M2.2                                   |
| FR-SIM-01, FR-SIM-02               | M2.3                                   |
| FR-SIM-03                          | M4.1                                   |
| NFR-PERF-01 to NFR-PERF-03         | M3.5                                   |
| NFR-REL-01                         | M1.1, verified in M3.5                 |
| NFR-REL-02                         | M2.1, M2.4, M2.5                       |
| NFR-REL-03                         | M2.6, verified in M3.5                 |
| NFR-REL-04                         | M3.5                                   |
| NFR-SCA-01                         | M3.2                                   |
| NFR-SCA-02                         | M2.4, M4.2                             |
| NFR-SEC-01, NFR-SEC-04             | M3.2                                   |
| NFR-SEC-02                         | From M1.1, completed in M3.3           |
| NFR-SEC-03                         | From M1.1, M2.2, M3.1                  |
| NFR-SEC-05, NFR-SEC-07             | M3.3                                   |
| NFR-SEC-06                         | M3.1                                   |
| NFR-SEC-08                         | M5                                     |
| NFR-OBS-01, NFR-OBS-02             | From M1.1, verified in M3.4            |
| NFR-OBS-03, NFR-OBS-04             | M3.4                                   |
| NFR-MNT-01, NFR-MNT-02, NFR-MNT-05 | From M1.1, coverage gate in M3.1       |
| NFR-MNT-03, NFR-MNT-04             | Continuous                             |
| NFR-OPS-01, NFR-OPS-03             | M3.2                                   |
| NFR-OPS-02                         | From M1.1                              |
| NFR-OPS-04                         | M3.5                                   |
| NFR-USA-01                         | M5                                     |

## 14. Risks to the plan

| Risk                                                      | Impact                                  | Mitigation                                                                                                                    |
|-----------------------------------------------------------|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Kubernetes arrives late, in Phase 3                       | Surprises that need rework in services  | Container images and environment-based configuration from M1.1. A throwaway check on the local cluster before Phase 3 starts. |
| Compose and Kubernetes drift into two different platforms | Bugs that only appear in one of them    | The same images and configuration in both. Compose is for development only.                                                   |
| A slice grows too large                                   | A milestone that never finishes         | Exit criteria as a checklist. Should items can move to Phase 5 by a recorded commit.                                          |
| Security added late to services                           | Changes in every service                | Authentication and roles in M2.2, before most services exist.                                                                 |
| The anomaly model learns the simulator, not real attacks  | A flattering but meaningless evaluation | Reproducible seeds, held-out scenarios, and a model card that states the limits of synthetic data.                            |
| The plan becomes outdated                                 | A roadmap nobody trusts                 | Update this document whenever a milestone changes status.                                                                     |

## 15. Change process

The roadmap changes through a normal commit. Reordering milestones, adding one or moving an
item to Phase 5 is recorded in the commit message. Milestone IDs are never reused, in the
same way as requirement IDs. A removed milestone is marked withdrawn. Once a milestone is
Done, only its status changes, so the exit criteria remain a true record of what was
delivered. A change that reverses a significant decision also requires an ADR.

## 16. Concepts introduced here

Each concept deserves a short note in `learning/` (planned).

| Concept                    | Where it appears | Question it answers                                                |
|----------------------------|------------------|--------------------------------------------------------------------|
| Walking skeleton           | 3, 6             | What is the smallest thing that proves the foundations work?       |
| Vertical slice             | 3, 7             | Why build a feature through every layer instead of layer by layer? |
| Contract-first development | 3, 6             | Why write the interface before the code that implements it?        |
| Definition of done         | 4                | What does "finished" mean for a service?                           |
| Exit criteria              | 1.1              | How do I know a milestone is done without arguing about it?        |
| MoSCoW with dependencies   | 3                | What do I do when a Could blocks a Must?                           |
