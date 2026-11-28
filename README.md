# Canary Deployment Platform

A Kubernetes progressive delivery platform implementing **automated canary deployments**, traffic shifting, metric-driven release validation, and rollback using Argo Rollouts, Istio, and Prometheus.

Instead of exposing every release to all users immediately, this platform gradually introduces new versions, evaluates their performance, and uses automated analysis to determine whether a rollout should proceed or be aborted.

---

## Architecture

The platform separates infrastructure and application code from Kubernetes deployment configuration, while integrating progressive delivery, traffic management and metric-based release validation.

```mermaid
flowchart TB
    subgraph REPOS["Project Repositories"]
        CORE["canary-deployment<br/>Application + Terraform"]
        GITOPS["canary-gitops<br/>Kubernetes + Rollout Config"]
    end

    subgraph INFRA["Infrastructure Layer"]
        TF["Terraform"]
        CLUSTER["Kubernetes Cluster"]
    end

    subgraph DELIVERY["Progressive Delivery"]
        RO["Argo Rollouts"]
        VS["Istio<br/>Traffic Routing"]
        STABLE["Stable Version"]
        CANARY["Canary Version"]
    end

    subgraph OBS["Observability & Validation"]
        PROM["Prometheus"]
        ANALYSIS["AnalysisTemplate<br/>Metric Evaluation"]
    end

    CORE --> TF
    TF --> CLUSTER
    GITOPS --> RO
    CLUSTER --> RO

    RO --> VS
    VS --> STABLE
    VS --> CANARY

    STABLE --> PROM
    CANARY --> PROM
    PROM --> ANALYSIS
    ANALYSIS --> RO

    RO --> PROM
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Terraform | Infrastructure provisioning |
| Kubernetes | Container orchestration |
| GitOps repository | Declarative deployment configuration |
| Argo Rollouts | Canary rollout orchestration and release progression |
| Istio | Traffic routing between stable and canary versions |
| Prometheus | Collect rollout-related telemetry |
| AnalysisTemplate | Evaluate configured metrics to support rollout decisions |





## Deployment Workflow

The platform uses a progressive delivery workflow in which a new application version is introduced gradually, evaluated against defined metrics, and either promoted or aborted based on the rollout analysis.

### Release Lifecycle

```mermaid
flowchart TD
    A["New application version"] --> B["Update deployment configuration"]
    B --> C["Argo Rollouts detects rollout"]
    C --> D["Create canary ReplicaSet"]
    D --> E["Istio routes traffic"]
    
    E --> F["Stable version"]
    E --> G["Canary version"]
    
    F --> H["Prometheus telemetry"]
    G --> H
    
    H --> I["Argo Rollouts Analysis"]
    
    I -->|Analysis passes| J["Continue rollout progression"]
    I -->|Analysis fails| K["Abort rollout"]
    
    J --> L["Promote new version"]
    K --> M["Restore stable traffic routing"]
```

### 1. Release Initiation

A new application version is introduced through the project's deployment workflow. Argo Rollouts manages the progressive rollout process based on the configured rollout specification.

### 2. Canary ReplicaSet Creation

Argo Rollouts creates a ReplicaSet for the new version while maintaining the existing stable version. This allows both versions to coexist during the release process.

### 3. Traffic Management

Istio manages traffic distribution between the stable and canary versions according to the configured traffic-routing strategy.

Traffic distribution is adjusted during rollout progression, allowing the new version to receive controlled traffic exposure.

### 4. Metrics Collection

Prometheus collects telemetry generated during application traffic. These metrics provide the data source for the configured automated rollout analysis.

### 5. Automated Release Analysis

Argo Rollouts executes configured analysis checks using the project's AnalysisTemplate.

The analysis evaluates metrics against predefined conditions to determine whether rollout progression should continue or be aborted.

### 6. Promotion or Abort

- **Successful analysis:** Rollout progression continues toward promotion of the new version.
- **Failed analysis:** The rollout is aborted according to the configured rollout strategy, allowing traffic routing to return to the stable version.

This workflow integrates release validation into the deployment process, reducing reliance on manual post-deployment verification.


---

## Overview

Traditional deployments introduce a new application version with limited opportunities to detect issues before the release impacts users.

This project implements a progressive delivery approach where a new version is deployed alongside the existing stable version. Traffic is gradually routed toward the canary while metrics are evaluated against configured release criteria.

The platform combines Kubernetes, Argo Rollouts, Istio, and Prometheus to demonstrate controlled deployment progression, automated validation, and failure handling.

### Key Capabilities

- **Progressive delivery:** Deploy new application versions using canary rollout strategies.
- **Traffic management:** Control traffic distribution between stable and canary versions using Istio.
- **Automated release analysis:** Evaluate rollout metrics using Prometheus-backed analysis.
- **Failure-driven rollback:** Abort rollout progression when configured analysis criteria fail.
- **GitOps-based deployment management:** Manage deployment configuration through a dedicated GitOps repository.
- **Infrastructure provisioning:** Use Terraform to provision the project's infrastructure.
- **Resource-aware deployment:** Account for Kubernetes resource constraints during rollout progression.

---

## Technology Stack

| Technology    | Purpose                                        |
| ------------- | ---------------------------------------------- |
| Kubernetes    | Container orchestration                        |
| Terraform     | Infrastructure provisioning                    |
| Argo Rollouts | Progressive delivery and rollout orchestration |
| Istio         | Traffic management and routing                 |
| Prometheus    | Metrics collection and analysis                |
| GitOps        | Declarative deployment configuration           |
| Docker        | Application containerization                   |

---

## Repository Structure

The project is maintained across two repositories to separate core project components from deployment configuration.

### 1. Core Project — Application & Infrastructure

[**canary-deployment**](https://github.com/Arshmehar213/canary-deployment)

Contains the application and Terraform infrastructure code used by the project.

Responsibilities:

- Application code
- Containerization
- Terraform infrastructure configuration
- Core project components

### 2. GitOps Repository — Deployment Configuration

[**canary-gitops**](https://github.com/Arshmehar213/canary-gitops)

Contains the Kubernetes and GitOps configuration used to manage application deployment and progressive delivery.

Responsibilities:

- Kubernetes deployment configuration
- Argo Rollouts resources
- Canary rollout configuration
- Analysis templates
- Traffic routing configuration
- Deployment-related Kubernetes resources

---

## How Canary Deployment Works

The platform uses a stable version and a canary version during a progressive rollout.

1. **Stable version:** The currently promoted version continues serving traffic.
2. **Canary deployment:** A new version is deployed alongside the stable version.
3. **Traffic shifting:** Istio controls traffic distribution between the stable and canary versions.
4. **Metric evaluation:** Prometheus provides metrics used by Argo Rollouts analysis.
5. **Release decision:** Configured analysis determines whether the rollout can progress or should be aborted.
6. **Promotion or rollback:** The new version is promoted if the rollout succeeds, or rollout progression is aborted if validation fails.

---

## Automated Canary Analysis

The platform integrates Prometheus-based metric analysis with Argo Rollouts to validate a new application revision before promotion.

An `AnalysisTemplate` defines the release validation criteria. During a canary rollout, Argo Rollouts evaluates metrics associated with the canary ReplicaSet and uses the analysis result to determine whether rollout progression should continue or be aborted.

### Validation Gates

The canary is evaluated against three independent validation gates:

| Metric | Acceptance Criteria | Purpose |
|---|---|---|
| HTTP error rate | ≤ 5% | Detect elevated HTTP error rates |
| P95 response latency | ≤ 500 ms | Detect performance degradation |
| Minimum request volume | ≥ 20 requests | Ensure sufficient traffic for meaningful evaluation |

### Analysis Configuration

| Parameter | Value |
|---|---:|
| Initial analysis delay | 60 seconds |
| Measurement interval | 30 seconds |
| Measurement count | 3 |
| Failure limit | 1 |
| Consecutive error limit | 1 |

The analysis is scoped to the canary revision using the `latest-hash` argument, allowing metric queries to distinguish the targeted canary ReplicaSet from other revisions.

### Release Decision

- **Successful analysis:** The configured validation gates pass and rollout progression can continue.
- **Failed metric evaluation:** A validation condition is violated, causing the analysis to fail and the rollout to abort according to its configured strategy.
- **Analysis error:** A query or measurement error is handled according to the configured analysis error limits.

### Failure Handling

When the analysis fails, Argo Rollouts aborts the canary rollout. In the tested scenario, rollout abortion scales down the failed canary and restores traffic routing toward the stable version.

This approach makes release validation an automated part of the deployment lifecycle, reducing the risk of promoting a revision that violates the platform's defined reliability or performance criteria.

---
### Prometheus Query Implementation

The automated analysis uses PromQL queries to evaluate the canary revision's HTTP error rate, response latency and request volume.

Each query is scoped to the canary ReplicaSet using the `rollouts_pod_template_hash` label and the `latest-hash` argument supplied by Argo Rollouts.

#### HTTP 5xx Error Rate

The error-rate query calculates the ratio of HTTP 5xx requests to total requests over a two-minute window.

The query uses `rate()` to calculate request rates, aggregates matching series and applies a denominator safeguard using `clamp_min()` to avoid division by zero.

The analysis passes when the calculated error rate is less than or equal to 5%.

#### P95 Response Latency

The latency query uses Istio histogram bucket metrics and `histogram_quantile()` to estimate the 95th percentile response latency.

The query aggregates histogram bucket rates while preserving the `le` bucket boundary label.

The analysis passes when the estimated P95 latency is less than or equal to 500 milliseconds.

#### Minimum Request Volume

The request-volume query uses `increase()` to estimate the total number of requests received during a two-minute window.

The analysis passes when at least 20 requests have been observed during the measurement window.

This prevents the rollout from relying on insufficient traffic when evaluating the canary's health.

#### Canary Validation Criteria

| Metric | Threshold |
|---|---:|
| HTTP 5xx error rate | ≤ 5% |
| P95 response latency | ≤ 500 ms |
| Request volume | ≥ 20 requests |

All three validation gates are evaluated as part of the automated release analysis. Failed analysis prevents successful rollout progression and triggers the configured abort behavior.

---

## Failure Scenarios & Reliability

A key part of this project was testing how the deployment platform behaves under failure conditions and troubleshooting issues encountered during real Kubernetes operations.

Rather than focusing only on successful deployments, the project explores resource constraints, application-level failures, telemetry validation, traffic distribution, and cluster availability.

### 1. Kubernetes ResourceQuota Exhaustion

**Problem**

During a canary rollout, Kubernetes reported `ReplicaFailure` because the namespace ResourceQuota could not accommodate the requested resources for the new ReplicaSet.

Investigation revealed that the injected Istio Envoy sidecar had relatively high resource limits, increasing the total resource requirements of each Pod.

**Root cause**

The original Envoy sidecar limits were:

| Resource | Original limit |
|---|---:|
| CPU | 2 cores |
| Memory | 1 GiB |

**Resolution**

Reduced the Envoy sidecar resource limits:

| Resource | Updated limit |
|---|---:|
| CPU | 500m |
| Memory | 256Mi |

This reduced the resource footprint of each injected Pod and allowed the new canary ReplicaSet to be created successfully.

**Verified outcome**

- The `ReplicaFailure` condition was resolved.
- The new canary revision became healthy.
- The rollout progressed through all three steps.
- The new revision was promoted to 100% traffic.
- The final stable revision had 2/2 Pods ready.

This demonstrated the importance of accounting for service-mesh sidecar overhead when designing Kubernetes resource quotas and rollout capacity.

### 2. Application Failure Injection — HTTP 500 Errors

**Objective**

Validate whether Prometheus could detect application-level failures generated by the canary revision.

**Test configuration**

The canary application was configured with:

```bash
FAILURE_MODE=http_500
FAILURE_RATE=1.0
```

This intentionally caused every request handled by the injected failure mode to return HTTP 500.

**Observed telemetry**

| Metric | Observed result |
|---|---:|
| HTTP 5xx error rate | 100% |
| P95 response latency | ~0.998 ms |
| Canary revision hash | `68c5fdbf6` |

The Prometheus error-rate query correctly isolated the targeted canary revision and reported a 100% HTTP 5xx error rate.

The latency measurement also demonstrated that a fast response does not necessarily mean a healthy application: failed requests can return quickly.

**Verified outcome**

Prometheus successfully detected the injected application failures and provided revision-specific telemetry for canary analysis.

### 3. Stable and Canary Traffic Distribution

**Objective**

Verify that Istio could distribute application traffic between stable and canary versions during progressive delivery.

**Test**

The rollout was paused at a 50% canary traffic weight while the stable and canary versions were running simultaneously.

Traffic distribution was tested using 100 requests.

**Verified outcome**

- Stable and canary destinations were configured for traffic splitting.
- A 50/50 traffic distribution was verified.
- The rollout subsequently progressed to 100% canary traffic.
- The new revision was successfully promoted.

This demonstrated controlled traffic shifting during progressive delivery.

### 4. Automated Analysis Failure Handling

The platform defines automated release validation through an Argo Rollouts AnalysisTemplate backed by Prometheus.

The configured validation gates evaluate:

- HTTP 5xx error rate.
- P95 response latency.
- Minimum request volume.

When a validation gate fails, the analysis is designed to prevent successful rollout progression and trigger the configured abort behavior.

The automated failure-to-abort and stable-traffic recovery scenario is a separate end-to-end validation item and will be documented with execution evidence once verified.

---

### Reliability Engineering Lessons

The implementation and troubleshooting process demonstrated several important Kubernetes and Platform Engineering concepts:

- **Resource-aware scheduling:** Sidecar containers contribute to total Pod resource consumption.
- **Progressive delivery:** New revisions can receive controlled traffic exposure before promotion.
- **Observability-driven validation:** Prometheus telemetry provides measurable evidence for release decisions.
- **Revision isolation:** Canary metrics must be scoped to the correct application revision.
- **Failure injection:** Deliberately introducing application failures helps validate monitoring and analysis logic.
- **Infrastructure troubleshooting:** Local cluster availability must be considered when diagnosing Pod failures.
- **Automated recovery:** Failed releases should be prevented from progressing and should preserve the stable serving version.



---

## Architecture & Demonstrations

\<!-- Add screenshots from the actual running platform -->

| Demonstration                     | Evidence                           |
| --------------------------------- | ---------------------------------- |
| Canary rollout progression        | `screenshots/canary-rollout.png`   |
| Stable and canary traffic routing | `screenshots/traffic-routing.png`  |
| Prometheus metrics                | `screenshots/prometheus.png`       |
| Analysis failure                  | `screenshots/analysis-failure.png` |
| Rollout abort                     | `screenshots/rollout-abort.png`    |
| Resource constraint scenario      | `screenshots/resource-quota.png`   |

---

## Engineering Goals

This project explores practical Platform Engineering and Cloud Native deployment concepts:

- Progressive delivery instead of traditional all-at-once releases
- Observability-driven deployment decisions
- Infrastructure as Code
- GitOps-based configuration management
- Traffic management using service mesh capabilities
- Automated release validation
- Kubernetes failure analysis and troubleshooting

---

## Future Improvements

- Expand automated rollout validation scenarios.
- Improve deployment dashboards and observability.
- Extend infrastructure automation and environment management.
- Improve automated testing of failure and recovery scenarios.

---

## Project Repositories

- **Core application & infrastructure:** [canary-deployment](https://github.com/Arshmehar213/canary-deployment)
- **GitOps & deployment configuration:** [canary-gitops](https://github.com/Arshmehar213/canary-gitops)

---

> This project is a hands-on implementation exploring progressive delivery, Kubernetes operations, observability, infrastructure automation, and GitOps practices.
