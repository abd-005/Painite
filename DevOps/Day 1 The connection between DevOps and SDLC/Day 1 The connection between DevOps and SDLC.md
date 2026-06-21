# Core Concepts

> Notes on Software Development Life Cycle (SDLC) models and the fundamentals of DevOps.

---

## 1. Software Product Development

A **software product** is built to solve a specific problem for users or a business. Developing software isn't a single step — it's a **structured set of processes** that take an idea from concept to a working, maintained product.

---

## 2. Software Development Life Cycle (SDLC)

SDLC is the standard sequence of phases a software project goes through:

| Phase | Description |
|---|---|
| **Planning** | Define scope, goals, resources, and timeline. |
| **Analysis** | Gather and study requirements from stakeholders. |
| **Design** | Architect the system — data models, UI, infrastructure. |
| **Implementation** | Write the actual code based on the design. |
| **Testing & Integration** | Verify functionality, fix bugs, merge components. |
| **Maintenance** | Monitor, patch, and improve the product post-release. |

---

## 3. SDLC Models

Different models define **how** and **when** updates/changes are delivered during these phases.

| Model | How It Works | Update Frequency |
|---|---|---|
| **Waterfall** | Strictly linear — each phase must finish before the next starts. | Delivered once, at the very end. |
| **Iterative** | The product is built in repeating cycles, each refining a subset of requirements. | After each iteration/subset. |
| **Spiral** | Combines Waterfall's structure with Iterative's repetition — risk analysis is repeated every cycle. | After each spiral loop (linear + repetitive). |
| **Agile** | Combines the strengths of the above into short, fast cycles called **sprints**. | After each feature/sprint. |

> **Note:** Agile is the most widely used model in modern software teams because it allows continuous feedback and fast delivery — which is exactly the gap DevOps was built to support.

**Waterfall vs Agile:**

![Waterfall model vs Agile Model](./Images/Water_vs_Agile.png)

---

## 4. The Need for Speed: Why DevOps?

As businesses demand faster releases, traditional development processes struggle to keep up. This created the need for **DevOps**.

### Problems Before DevOps

| Problem | Description |
|---|---|
| **Slow Software Delivery** | Testing and deployment were handled manually, slowing releases. |
| **Frequent Errors & Failures** | Manual processes are error-prone and cause software failures. |
| **Communication Gaps** | Dev and Ops teams worked in silos, with little collaboration. |
| **Inconsistent Environments** | Dev, test, and production environments often differed, causing "works on my machine" issues. |
| **Manual Configuration** | Setting up or changing configurations required heavy manual effort. |
| **Limited Visibility** | Hard to trace events/issues across the software and infrastructure. |

---

## 5. What DevOps Offers

**DevOps** is a culture and organizational movement that improves collaboration, communication, and integration between **Development (Dev)** and **IT Operations (Ops)** teams — closing the gap that caused the problems above.

![DevOps](./Images/DevOps.png)

### Three Pillars of Modern Applications

- **Agile** — fast, iterative development
- **Microservices** — independently deployable services
- **DevOps** — automated, collaborative delivery
- **Serverless** *(supporting trend)* — infrastructure abstraction for scalability

---

## 6. Key Principles of DevOps

| Principle | What It Means |
|---|---|
| **Culture** | Shared ownership and collaboration between Dev and Ops, rather than separate silos. |
| **Automation** | Removing manual, repetitive tasks (builds, tests, deployments) to reduce errors and save time. |
| **CI/CD** (Continuous Integration & Continuous Deployment) | Automatically building, testing, and deploying code changes frequently and reliably. |
| **Infrastructure as Code (IaC)** | Managing and provisioning infrastructure through code/config files instead of manual setup. |
| **Monitoring & Feedback** | Continuously tracking system health and using insights to improve the product. |
| **Security** ("DevSecOps") | Integrating security checks throughout the pipeline, not just at the end. |

---

## 7. DevOps Process

### Modern Process Flow

![DevOps Process](./Images/DevOpsProcess.png)

### Core Concepts & Tools by Category

| Category | Tools / Technologies |
|---|---|
| Operating System | Linux |
| Version Control System | Git & GitHub |
| Scripting & Programming Languages | Python, Bash, Go |
| Infrastructure as Code | Terraform, Ansible |
| Containerization & Orchestration | Docker, Kubernetes |
| CI/CD | Jenkins, GitHub Actions, CircleCI |
| Monitoring & Logging | Prometheus, Grafana, ELK Stack |
| Cloud Computing Platforms | AWS, Azure, GCP |
| Networking & Security | — |
| Collaboration & Communication | Slack, Jira, Confluence |

---

## 8. Agenda: Bridging Two Worlds

DevOps exists to bridge two traditionally separate teams:

| Dev | Ops |
|---|---|
| Writes and ships code | Runs and maintains infrastructure |
| Focused on features & speed | Focused on stability & uptime |

> **Goal:** Make these two "different parts" work as one connected pipeline — faster releases, fewer failures, better visibility.
