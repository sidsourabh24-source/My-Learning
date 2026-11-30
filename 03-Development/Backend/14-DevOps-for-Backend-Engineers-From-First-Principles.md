# ⚙️ Backend Engineering Day 14 — DevOps for Backend Engineers from First Principles

> **Lecture Reference**: [30. DevOps for backend engineers](https://youtu.be/_E8X5RIJfQ4)  
> **Instructor**: Sriniously (K Srinivas Rao) | **Series**: *Backend from First Principles* (Final Installment)  
> **Core Focus**: Bridging the gap between writing backend code and running it reliably in production. Containers (Docker), CI/CD pipelines, Zero-Downtime Deployment Strategies (Blue-Green, Canary), Kubernetes primitives, Infrastructure as Code (IaC), GitOps, and SRE basics (SLI/SLO/Error Budgets).

---

## 🗂️ Table of Contents

```
                   ┌─────────────────────────────────────────────────────────┐
                   │             THE BACKEND DEVOPS LIFECYCLE                │
                   ├────────────────────────────┬────────────────────────────┤
                   │  PART 1: BUILD & SHIP      │  PART 2: INFRA & SRE       │
                   │  • The Wall of Confusion   │  • Kubernetes Primitives   │
                   │  • Docker & Multi-Stage    │  • IaC (Stop ClickOps!)    │
                   │  • CI/CD Pipeline Flow     │  • GitOps (Git = Truth)    │
                   │  • Zero-Downtime Rollouts  │  • SLI / SLO / Error Budget│
                   └────────────────────────────┴────────────────────────────┘
```

| # | Section | Core Focus & Simple Example |
|---|---------|-----------------------------|
| 1 | **What is DevOps for Backend Engineers?** | Breaking the "Wall of Confusion". *"You build it, you run it."* |
| 2 | **Containers & Docker (No More "Works on My Machine")** | Images vs Containers, Linux isolation, and Multi-Stage Dockerfiles. |
| 3 | **CI/CD Pipelines Demystified** | Continuous Integration (Automated Tests) vs Continuous Delivery/Deployment. |
| 4 | **Zero-Downtime Deployment Strategies** | Recreate vs Rolling Update vs Blue-Green vs Canary Releases. |
| 5 | **Kubernetes (K8s) Mental Model** | Pods, Deployments, Services, Ingress, and Self-Healing Probes. |
| 6 | **Infrastructure as Code (IaC) & GitOps** | Why "ClickOps" fails. Terraform & declarative Git-driven clusters. |
| 7 | **SRE Basics: SLIs, SLOs, SLAs & Error Budgets** | Measuring reliability mathematically and knowing when to freeze features. |
| 8 | **Master Cheatsheet & Production Rules** | Quick mental models and backend-to-prod checklist. |

---

## 1️⃣ What is DevOps for Backend Engineers?

> 💡 **First Principle**: *Code that sits on your laptop generates zero value. DevOps is the culture and automation that takes code from `git push` to serving millions of users reliably.*

```
                      BREAKING THE "WALL OF CONFUSION":

  ❌ Old World (Silos):
  [ Developers ] ──"Code works on my laptop!"──► | WALL | ──► [ Ops Team ] "Server crashed!"
  (Goal: Ship features fast)                                   (Goal: Keep prod stable)

  ✅ DevOps Mindset ("You build it, you run it"):
  [ Code ] ──► [ Build & Test ] ──► [ Deploy ] ──► [ Monitor & Observe ] ──► [ Feedback ]
```

---

## 2️⃣ Containers & Docker (No More "Works on My Machine")

### 📦 Why Docker?
- **Problem**: Your laptop runs Node 20 on macOS; Production runs Node 18 on Ubuntu with a missing C++ PDF library $\rightarrow$ Instant crash on deploy!
- **Solution**: Package your code + runtime + OS libraries into one immutable **Docker Image**.

```
┌─────────────────────────────────┬───────────────────────────────────────────────┐
│ Concept                         │ Simple Real-World Analogy                     │
├─────────────────────────────────┼───────────────────────────────────────────────┤
│ **Dockerfile**                  │ The **Recipe** (Text instructions to build)   │
│ **Docker Image**                │ The **Compiled Blueprint** (Immutable package)│
│ **Docker Container**            │ A **Running Process** isolated via OS cgroups │
└─────────────────────────────────┴───────────────────────────────────────────────┘
```

### 🚀 Multi-Stage Builds (Production Rule):
Don't ship compilers (`tsc`, `gcc`, `devDependencies`) to production!
- **Stage 1 (Builder)**: Uses heavy 1GB Node/Go SDK image to compile TypeScript/Go binary.
- **Stage 2 (Runtime)**: Copies *only* the compiled binary into a tiny **50MB Alpine/Distroless image**. Faster pulls, tiny attack surface!

---

## 3️⃣ CI/CD Pipelines Demystified

Every `git push` triggers an automated assembly line (GitHub Actions, GitLab CI):

```
                           THE CI/CD ASSEMBLY LINE:

  [ git push ]
       │
       ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ CI (Continuous Integration) — The Automated Gatekeeper           │
  │ 1. Linter & Typecheck (`eslint`, `tsc`)                          │
  │ 2. Run Unit & Integration Tests (with Testcontainers)            │
  │ 3. Build & Scan Docker Image ➔ Push to Registry (ECR / DockerHub)│
  └──────────────────────────────┬───────────────────────────────────┘
                                 │ (All checks GREEN ✅)
                                 ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ CD (Continuous Delivery / Deployment)                            │
  │ • Continuous Delivery: Auto-deploys to Staging; 1-click Prod.    │
  │ • Continuous Deployment: Auto-deploys directly to Production!    │
  └──────────────────────────────────────────────────────────────────┘
```

---

## 4️⃣ Zero-Downtime Deployment Strategies

How do you upgrade from `v1.0` to `v2.0` while 10,000 active users are using your API?

```
┌──────────────────┬─────────────────────────────┬───────────────────────────────────────────┐
│ Strategy         │ How Traffic Shifts          │ Pros & Cons                               │
├──────────────────┼─────────────────────────────┼───────────────────────────────────────────┤
│ **1. Recreate**  │ Kill all v1 ➔ Start all v2  │ ❌ Causes downtime! Never use in prod.    │
├──────────────────┼─────────────────────────────┼───────────────────────────────────────────┤
│ **2. Rolling**   │ Replace 1 pod at a time     │ ✅ Zero downtime, low cost.               │
│ *(K8s Default)*  │ (v1 & v2 coexist briefly)   │ ⚠️ DB migrations must be backward-compat. │
├──────────────────┼─────────────────────────────┼───────────────────────────────────────────┤
│ **3. Blue-Green**│ Run v1 (Blue) + v2 (Green). │ ✅ Instant switch & **1-sec rollback**!   │
│                  │ Flip Load Balancer 100%.    │ ⚠️ Expensive (needs 2x server capacity).  │
├──────────────────┼─────────────────────────────┼───────────────────────────────────────────┤
│ **4. Canary**    │ Route 5% traffic to v2.     │ 🌟 **Safest**: Limits blast radius to 5%  │
│                  │ Watch errors ➔ Ramp to 100%.│ if v2 has a hidden bug!                   │
└──────────────────┴─────────────────────────────┴───────────────────────────────────────────┘
```

---

## 5️⃣ Kubernetes (K8s) Mental Model

Managing 3 Docker containers manually is easy. Managing **200 containers across 15 cloud servers** (auto-restarting crashed ones, scaling up during traffic spikes, routing traffic) is impossible without an orchestrator like **Kubernetes**.

```
                        KUBERNETES CORE PRIMITIVES:

  [ Internet ] ──► [ Ingress (HTTP/HTTPS Router & SSL) ]
                         │
                         ▼
                   [ Service (Stable Internal DNS & Load Balancer) ]
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
      [ Pod 1 ]      [ Pod 2 ]      [ Pod 3 ]   ◄── Managed by a [ Deployment ]
      (App v2)       (App v2)       (App v2)        (Guarantees 3 replicas always!)
```

- **Pod**: Smallest deployable unit (wraps 1 container + its IP). Ephemeral (dies and gets replaced).
- **Deployment**: Declarative controller (*"Keep 3 healthy replicas of `api:v2` running at all times"*).
- **Service**: Gives dynamic Pods a permanent internal IP/DNS name (`http://order-service:3000`).
- **Probes (Self-Healing)**:
  - **Liveness Probe** (`/healthz`): *"Is the app frozen/deadlocked?"* (If fails $\rightarrow$ K8s restarts Pod).
  - **Readiness Probe** (`/ready`): *"Is DB connected & ready for traffic?"* (If fails $\rightarrow$ Remove Pod from Service LB).

---

## 6️⃣ Infrastructure as Code (IaC) & GitOps

### 🛑 Stop "ClickOps"!
- Manually clicking buttons in the AWS Console to create VPCs, EC2 instances, and RDS databases is **ClickOps**:
  - Zero audit history (Who opened port 22 to the world?!).
  - Impossible to recreate an identical Staging environment.
- **IaC (Terraform / Pulumi)**: Write your cloud infrastructure in `.tf` code files, peer-review it in Git Pull Requests, and apply reproducibly!

### 🔄 GitOps (ArgoCD / Flux):
- **Rule**: No engineer has `kubectl apply` access to production!
- **Git is the Single Source of Truth**: An agent inside the Kubernetes cluster watches your `infra-repo` on GitHub. When a PR merges to `main`, the cluster automatically pulls and syncs itself to match Git.

---

## 7️⃣ SRE Basics: SLIs, SLOs, SLAs & Error Budgets

How do you measure if production is "reliable enough"?

```
┌───────────┬──────────────────────────┬─────────────────────────────────────────────────┐
│ Term      │ Meaning                  │ Concrete Example                                │
├───────────┼──────────────────────────┼─────────────────────────────────────────────────┤
│ **SLI**   │ **Indicator** (Real Metric)│ *"99.95% of `/checkout` requests < 200ms today"*│
│ **SLO**   │ **Objective** (Internal) │ *"Target: 99.9% uptime over 30 days"*           │
│ **SLA**   │ **Agreement** (Contract) │ *"If uptime < 99.5%, refund customer 10% bill"* │
└───────────┴──────────────────────────┴─────────────────────────────────────────────────┘
```

### 💰 The Error Budget Concept:
- $\text{Error Budget} = 100\% - \text{SLO}$.
- If your SLO is **99.9% uptime/month**, your Error Budget is **0.1% downtime $\approx 43$ minutes/month**.
- **How it aligns Dev & Ops**:
  - Budget remaining? **Ship features fast!**
  - Budget exhausted (too many outages)? **Freeze new features** and focus 100% on reliability, tests, and debt until budget recovers!

---

## 🧠 Master Cheatsheet & DevOps Golden Rules

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                            DEVOPS RULES FOR BACKEND ENGINEERS                               │
├─────────────────────┬───────────────────────────────────────────────────────────────────────┤
│ Area                │ Golden Rule                                                           │
├─────────────────────┼───────────────────────────────────────────────────────────────────────┤
│ **Docker**          │ Use multi-stage builds & `.dockerignore`; never run as `root` user.   │
│ **CI/CD**           │ Every PR must pass lint, typecheck, and tests before building images. │
│ **Rollouts**        │ Never use Recreate in prod; use Rolling, Blue-Green, or Canary.       │
│ **Kubernetes**      │ Always implement `/healthz` (Liveness) & `/ready` (Readiness) probes. │
│ **Infrastructure**  │ Zero ClickOps. All cloud resources live in Terraform/IaC in Git.      │
│ **Reliability**     │ Track SLIs/SLOs; use Error Budgets to balance speed vs stability.     │
└─────────────────────┴───────────────────────────────────────────────────────────────────────┘
```

---

> 🎉 **Backend from First Principles — Curriculum Complete!** You now have end-to-end mastery across Networking, Auth, Architecture, REST, PostgreSQL, Caching, Security, Scaling, Concurrency, Testing, and Production DevOps!
