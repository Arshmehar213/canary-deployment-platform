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





### Deployment Lifecycle

```mermaid
flowchart TD
    A[Developer changes application] --> B[Build and deploy application]
    B --> C[Infrastructure provisioned using Terraform]
    C --> D[GitOps repository manages deployment configuration]
    D --> E[Argo Rollouts initiates canary rollout]
    E --> F[Istio distributes traffic]
    F --> G[Prometheus collects metrics]
    G --> H[Automated rollout analysis]

    H -->|Metrics pass| I[Progress canary rollout]
    H -->|Metrics fail| J[Abort rollout]
    I --> K[Promote new version]
    J --> L[Return traffic to stable version]
```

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

## Monitoring & Release Validation

Prometheus is used as the metrics source for automated canary analysis.

Rollout analysis evaluates configured metrics against defined thresholds and conditions. These checks provide a validation mechanism before a new version is fully promoted.

The release validation workflow is designed to demonstrate how observability can be integrated directly into deployment decisions instead of being limited to post-deployment monitoring.

\<!-- Add actual analysis metrics and thresholds here after documenting the final configuration -->

---

## Failure Scenarios & Reliability

The platform is designed to explore deployment failure scenarios and Kubernetes operational constraints, including:

- Canary analysis failures
- Rollout abort behavior
- Traffic routing during progressive delivery
- Kubernetes resource quota constraints
- ReplicaSet creation and scheduling failures
- Stable version availability during rollout failure

\<!-- Add verified test results, screenshots and recovery evidence here -->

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
