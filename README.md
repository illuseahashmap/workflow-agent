# Workflow Agent

[简体中文](README.zh-CN.md)

Workflow Agent is a Java-first platform for business workflows that combine automation, AI agents, and human approvals. BPMN owns the business state and determines when an agent can act, when to wait for approval, and how work resumes after a failure.

[Quick start with Docker Compose](#quick-start) · [Java and agent engineering interview guide (Chinese)](https://github.com/illuseahashmap/workflow-agent-service/blob/main/docs/quality/agent-interview-guide.md)

<p><img src="docs/images/process-tracking.png" alt="Workflow Agent process execution tracking" width="860"></p>

Built with Flowable 8, Spring Boot 4, Java 25, Vue 3, PostgreSQL, and Redis.

> Development status: this project is under active development. The multi-tenant workflow platform, BPMN management UI, Agent definitions, Provider configuration, controlled tool execution, and durable Agent run ledger are available. Production hardening continues around recovery, quotas, and observability.
>
> To report an issue or suggest a change, see the [contribution guide](CONTRIBUTING.md).

## Why this project

Most agent builders treat the agent as the orchestrator. Workflow Agent takes the opposite approach: BPMN owns durable business state and governs when an agent may act, wait for a person, invoke a tool, or resume after failure.

The platform adds approvals, assignment rules, agent versioning and audit trails to Flowable OSS. Teams can trace a returned request to the original recommendation and the reviewer’s action.

See the [product positioning and goals](docs/product-positioning-and-goals.zh-CN.md) for the product boundary and staged objectives.

## Current capabilities

- BPMN definition import, modeling, deployment, version activation, and diagrams
- Process start, approval, rejection, transfer, termination, and execution tracking
- Tenant-aware users, roles, permissions, and service authentication
- Conditional node assignment rules and reusable rule evaluation
- Vue-based process management workspace powered by `bpmn-js`
- Versioned Agent definitions, encrypted Provider credentials, model execution, controlled tools, run/attempt/step history, and recovery decisions
- Workflow analytics by version, including completion times, returns, agent failures and agreement with reviewers, with links to individual cases
- Review disagreements, save synthetic regression cases and check model-only drafts before publication
- PostgreSQL persistence, Redis coordination, Flyway migrations, and architecture tests

## Product preview

### Why can finance return a request after a successful agent run?

The screenshots use synthetic data and aliases for accounts, process instances and trace IDs. The diagram above shows a purchase request awaiting review. Finance returned the first submission. Resubmitting it triggered a second run on the same process instance. Run #10 recommends approval, while finance retains the final decision.

![Run #10 with its recommendation and model output](docs/images/agent-run-detail.png)

[Compare the two runs](docs/images/agent-runs.png) · [Trace the return in the audit log](docs/images/operations-audit.png) · [Walkthrough in Chinese](docs/workflow-analytics.md)

### Compare workflow versions

In a separate purchase review sample, three V1 instances produced four successful runs. Reviewers acted on three recommendations and agreed with two. The pending task is excluded. These screenshots use synthetic data and a local mock model. V3 deliberately fails output validation.

![Workflow outcomes, human decisions and agent performance by version](docs/images/workflow-analytics.png)

[Workflow definitions](docs/images/workflow-definitions.png) · [Process instances](docs/images/process-instances.png) · [Agent center](docs/images/agent-center.png) · [Analytics guide in Chinese](docs/workflow-analytics.md)

## Architecture

```mermaid
flowchart LR
    User["User"] --> Web["workflow-agent-web"]
    Web --> Service["workflow-agent-service"]
    Client["Service client"] --> Service
    Service --> Flowable["Flowable 8"]
    Service --> PostgreSQL["PostgreSQL"]
    Service --> Redis["Redis"]
    Service --> Agent["Agent Runtime"]
    Service --> Analysis["Analytics and decision reviews"]
    Analysis --> PostgreSQL
    Agent --> Provider["LLM / local agent provider"]
    Agent --> Tools["Governed tools"]
```

The source remains split into independently releasable repositories. This repository is the product entry point and local composition layer.

| Component | Responsibility |
| --- | --- |
| [`workflow-agent-service`](https://github.com/illuseahashmap/workflow-agent-service) | Maven multi-module backend with Flowable, authentication, tenancy, rules, Agent definitions, Providers, controlled tools, reliable Agent runs, OpenAPI governance, and PostgreSQL RLS |
| [`workflow-agent-web`](https://github.com/illuseahashmap/workflow-agent-web) | Vue 3 management UI, BPMN modeler, Agent management, Provider configuration, and run diagnostics |

## Quick start

For AI handoff, environment installation, configuration, SQL initialization and troubleshooting, start with [AI bootstrap guide](docs/AI-BOOTSTRAP.md) and [AGENTS.md](AGENTS.md).

Requirements: Git, Docker Engine, and Docker Compose.

```bash
git clone --recurse-submodules https://github.com/illuseahashmap/workflow-agent.git
cd workflow-agent
cp .env.example .env
docker compose up --build
```

Open `http://localhost:5174`. The default local administrator values are read from `.env`.

The included credentials are only for local evaluation. Replace them before exposing the services to another machine. The backend API is available at `http://localhost:8080`, and its health endpoint is `http://localhost:8080/actuator/health`.

The backend currently provides the Agent management and execution foundation: versioned Agent definitions, encrypted Provider credentials, Mock/OpenAI-compatible adapters, Worker leases, Attempts, Steps, Checkpoints, controlled tools, state history, recovery decisions, and model invocation records. The remaining hardening work is to make recovery, cancellation, quotas, tool policy, and observability production-grade across failure and multi-tenant scenarios.

This aggregate repository pins the backend and frontend submodules to their respective `main` commits. Update the submodules together when changing the product baseline.

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

[Pinned versions](release-manifest.json) · [Analytics walkthrough (Chinese)](docs/workflow-analytics.md) · [Earlier integration checks (Chinese)](docs/integration-release-20261127.md)

## Repository layout

```text
workflow-agent
|-- compose.yaml
|-- deploy/
|-- docs/
|-- examples/
|-- workflow-agent-service/  Git submodule
`-- workflow-agent-web/      Git submodule
```

## Roadmap

1. Complete recovery, cancellation, quota, and observability hardening for the Agent Runtime.
2. Extend human review and task assistance to more complex asynchronous and parallel handoffs.
3. Build a testable Collaborative Process Generator.
4. Expand knowledge, tools, connectors, and process intelligence.

See [Agent collaboration architecture](docs/agent-collaboration-architecture.md) for the design constraints and implementation sequence.

The cross-repository quality baseline, unresolved risks, implementation order, and definition of done are maintained in the [Project governance and roadmap](docs/project-governance-roadmap.md).

## Contributing

The project is in its architecture and baseline phase. Start with a focused issue before proposing a broad change, and keep backend and frontend changes aligned with their independent release boundaries. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

A project license has not been selected yet. Do not treat the current public source as permission for production redistribution until a license is added.
