+++
title = "Multi-Source Threat Detection and Risk Scoring in Kubernetes"
date = "2026-09-18"
author = "Rafael Moreira"
cover = "cover.png"
images = ["posts/kubernetes-multi-source-threat-detection/cover_og.png"]
tags = ["kubernetes", "security", "dissertation", "go", "python", "falco", "trivy", "wiz"]
description = "My MSc thesis on correlating Falco, Trivy, and Wiz alerts in a Kubernetes provenance DAG and turning them into an auditable integer risk score."
disableToc = false
+++

On September 18, 2026, I finished my Master's in Informatics Engineering (Cybersecurity and Systems Administration) at ISEP.

The thesis tackled a headache anyone who has run Kubernetes in production knows well: you install three good security tools, each one yells into its own void, and whoever is on call gets buried in alerts with no shared context.

I built a Kubernetes-native operator in Go and Python that pulls alerts from Falco, Trivy, and Wiz into a provenance graph and gives every workload a single integer risk score you can actually read and verify by hand.

Here is how it works, what the numbers showed, and where the prototype still falls short.

## Why single tools leave you guessing

Most clusters end up running at least three separate layers of security visibility:

- **Trivy** scans container images for static vulnerabilities (CVEs).
- **Wiz** checks cloud and cluster posture for things like exposed services or overprivileged service accounts.
- **Falco** watches kernel system calls at runtime for weird processes, shells, or outbound connections.

All three do their job well, but none of them talks to the others. An unpatched CVE in an image does not tell you if anyone is exploiting it. In my benchmarks, evaluating Trivy alone produced a **47.8% false positive rate** and an **AUROC of 0.564** (barely above a coin flip).

On the other side, runtime monitors love flagging normal maintenance. A backup job, a CI runner, or an engineer opening a debug shell can look suspicious to a kernel rule. When every tool fires independently, teams spend more time muting noise than spotting real multi-stage attacks.

## How the operator is put together

The prototype runs as a single Kubernetes pod (`graph-correlation-controller`) with two containers sharing local `emptyDir` volumes:

![Single-pod Kubernetes risk scoring operator architecture](./architecture.svg)

### Ingestion, DAG, and correlation in Go

The main container is a Go operator that owns the cluster interaction and hot path:

- **Ingestion:** Receives Falco and Wiz alerts over webhooks on `:8443` into a bounded 10,000-alert queue with backpressure, and watches Trivy `VulnerabilityReport` CRDs using the Kubernetes dynamic client.
- **Normalization:** Maps raw payloads from all three tools into one `NormalizedAlert` format with unified severities and target entity references.
- **Provenance DAG:** Inserts cluster resources (Pods, Services, Namespaces, Nodes) and alerts into a directed acyclic graph persisted locally in BadgerDB, rejecting any edge that would introduce a cycle.
- **Temporal correlation:** Groups alerts that share a key (namespace, pod, service account, or network endpoint) inside a configurable 300-second window and prunes dense subgraphs with Kruskal's Minimum Spanning Tree algorithm.

The operator also exports the graph in Graphviz DOT format and serves per-workload scores over a REST API at `:9090` (`/api/v1/scores`).

### Scoring in a Python sidecar

Instead of cramming statistical tooling into the Go controller, I put scoring in a small Python sidecar. Both containers mount the same `emptyDir` volume and talk over a Unix domain socket (`/var/run/scorer/scorer.sock`).

No external message broker, no exposed scorer port. And if the sidecar hangs, Kubernetes restarts just that container without touching the Go operator's BadgerDB graph state.

## Keeping the math simple enough to audit

When you are deciding whether to isolate a production pod, a black-box probability like `0.87` is not very helpful. Exact integer-programming scorecards like Risk-SLIM solve this, but they pull in commercial solvers.

Instead, I adapted the **AutoScore baseline division heuristic** from medical risk scoring, using only `scikit-learn`:

1. **Offline fit:** Fit an L2-regularized logistic regression on 220 balanced synthetic observations (110 malicious, 110 benign) across 32 binary features (21 from Falco, 9 from Wiz, 2 from Trivy).
2. **Scale to integers:** Divide every continuous coefficient $\beta_j$ by the smallest absolute non-zero coefficient $\beta_{\min}$, round, and clamp to $[-10, +10]$:

$$\lambda_j = \text{clip}\left(\text{round}\left(\frac{\beta_j}{\beta_{\min}}\right), -10, 10\right)$$

3. **Score at runtime:** Sum the active integer weights for a workload and floor at zero:

$$S_i = \max\left(0, \sum_{j=1}^{d} \lambda_j x_{ij}\right)$$

The trained weights load into the sidecar through the `SCORER_COEFFICIENTS` environment variable at startup.

### Why negative weights matter

Out of the 32 features, **25 ended up positive** (attack indicators) and **7 ended up negative** (benign operational noise). Eighteen saturated at `+10` and five at `-10`, leaving nine in the `-7` to `+8` range.

Clear attack behaviors like reverse shells, database dumps, and mining pool connections get `+10`. Routine infrastructure traits like high CPU usage, running as root, or missing resource limits get `-10`. When a legitimate batch job hits high CPU, those negative points push generic warnings back down toward zero.

The REST API returns the full breakdown, so you can check the addition yourself:

```json
{
  "namespace": "production",
  "workload": "database-0",
  "score": 30,
  "breakdown": [
    {"feature": "falco_database_dump_detected", "coefficient": 10},
    {"feature": "falco_large_outbound_data_transfer", "coefficient": 10},
    {"feature": "trivy_critical_cve", "coefficient": 10}
  ]
}
```

## What the benchmarks showed

I evaluated the pipeline offline across **130 scenarios** (63 malicious spanning eight MITRE ATT&CK container categories, and 67 benign operational workloads).

At the default threshold ($\tau = 1$):

| Configuration | Precision | Recall | FPR | AUROC |
|---|:---:|:---:|:---:|:---:|
| **Full pipeline** | **0.814** | **0.905** | **0.194** | **0.931** |
| Falco only | 0.844 | 0.857 | 0.149 | 0.901 |
| Wiz only | 0.778 | 0.556 | 0.149 | 0.734 |
| Trivy only | 0.500 | 0.508 | 0.478 | 0.564 |

The full pipeline caught **57 of 63** attacks (3 more than Falco alone). Those extra 3 were static posture and credential-exposure scenarios that left no weird syscall footprint.

![AUROC comparison and threshold tuning results across 130 scenarios](./benchmarks.svg)

### Tuning the threshold

Sweeping $\tau$ from `1` to `50` (26,000 classification decisions across all four configurations) put peak F1 at **$\tau = 10$**:

| Configuration | Optimal $\tau$ | F1 | Precision | Recall | FPR |
|---|:---:|:---:|:---:|:---:|:---:|
| **Full pipeline** | **10** | **0.889** | **0.963** | **0.825** | **0.030** |
| Falco only | 6 | 0.857 | 0.911 | 0.810 | 0.075 |
| Wiz only | 1 | 0.648 | 0.778 | 0.556 | 0.149 |
| Trivy only | 1 | 0.504 | 0.500 | 0.508 | 0.478 |

At $\tau = 10$, false alarms dropped from **13 out of 67** benign workloads (`19.4%`) down to **2 out of 67** (`3.0%`), while precision jumped to **96.3%**. The tradeoff is 6 missed low-signal attacks that scored between 1 and 9.

It also lines up nicely with the weight scale: a workload only hits `10` if there is either one unmistakable signal (like a reverse shell at `+10`) or several weaker ones reinforcing each other (like token access at `+5` plus namespace enumeration at `+6`).

## Honest limitations

> [!WARNING]
> Treat these numbers as controlled-benchmark upper bounds, not production guarantees.

A few real caveats worth calling out directly from Chapter 5 of the thesis:

- **Synthetic data:** Both the 220 training observations and the 130 evaluation scenarios were built manually from documented attack and operational profiles, not captured from live production traffic.
- **In-sample threshold:** $\tau = 10$ was picked by maximizing F1 on the same 130-scenario evaluation set used to report precision, recall, and FPR.
- **Coefficient saturation:** With only 220 training rows, 23 of the 32 weights hit the `+10` or `-10` clamp. Real telemetry should spread those out much more naturally.
- **Single-node Minikube:** Everything ran on Minikube (`v1.34.0`, Podman). I did not benchmark CPU, memory, or queue backpressure under production alert storms.
- **No dynamic window or ablation tests yet:** The 300-second correlation window was not tested against overlapping multi-stage attacks, and I did not run pairwise ablations (e.g., Falco + Trivy without Wiz) or compute bootstrap confidence intervals.
- **Static config:** The CRD schemas (`IngestionSource`, `NormalizationMapping`, `CorrelationConfig`, `ScoringModel`) are deployed in the cluster, but the operator still reads its runtime config from environment variables rather than reconciling them live.
- **Omitted intercept and coupled adapters:** The sidecar drops the logistic regression intercept ($\beta_0$) to keep the scorecard strictly additive integers, and adding a tool beyond Falco, Trivy, or Wiz requires a new adapter and retraining.

## Where this goes next

The natural next step is running it against live, anonymized cluster telemetry instead of synthetic vectors, adding more adapters (Kubernetes audit logs, Cilium/Calico flow logs, GuardDuty), backing BadgerDB with a PVC instead of `emptyDir`, and wiring up CRD reconciliation so rules can change without redeploying the pod.

Writing this thesis was a long haul, and it taught me a lot about both security engineering and keeping the math honest.
