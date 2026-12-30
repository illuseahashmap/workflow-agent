# Workflow Agent

[English](README.md)

Workflow Agent 是一个面向企业业务流程的 Java 工作流平台，将自动化处理、AI Agent 和人工审批纳入同一流程。BPMN 负责保存业务状态，并决定 Agent 何时执行、何时等待审批，以及失败后如何恢复。

[用 Docker Compose 快速启动](#快速启动) · [Java 与 Agent 面试题册](https://github.com/illuseahashmap/workflow-agent-service/blob/main/docs/quality/agent-interview-guide.md) · [模拟面试](https://github.com/illuseahashmap/workflow-agent-service/blob/main/docs/quality/agent-mock-interview.md)

<p><img src="docs/images/process-tracking.png" alt="Workflow Agent 流程执行跟踪" width="860"></p>

技术栈包括 Flowable 8、Spring Boot 4、Java 25、Vue 3、PostgreSQL 和 Redis。

> 开发状态：项目正在持续开发中。多租户工作流平台、BPMN 管理界面、Agent 定义、Provider 配置、受治理的工具执行和持久化 Agent 运行账本已经具备；恢复、配额和可观测性等生产级能力仍在持续加固。
>
> 欢迎通过[贡献指南](CONTRIBUTING.md)反馈问题或提出改进建议。

## 项目定位

多数 Agent 编排产品让 Agent 成为总控。Workflow Agent 采用不同边界：由 BPMN 持有可持久化的业务状态，并明确控制 Agent 何时执行、等待人工、调用工具，以及如何在失败后恢复。

平台在 Flowable OSS 上提供审批、派单、Agent 版本管理和运行审计。团队可以从一次退回追溯到当时的 Agent 建议和人工操作。

完整定位、产品边界和阶段目标见[《Workflow Agent 产品定位与目标》](docs/product-positioning-and-goals.zh-CN.md)。

## 当前能力

- BPMN 定义导入、建模、部署、版本启用与流程图查看
- 流程发起、审批、驳回、转办、终止与执行跟踪
- 租户级用户、角色、权限以及服务间鉴权
- 条件化节点派单规则与可复用规则计算
- 基于 Vue 3 和 `bpmn-js` 的流程管理工作台
- 版本化 Agent 定义、加密 Provider 凭据、模型执行、受治理工具、运行/尝试/步骤历史与恢复决策
- 按流程版本分析办结耗时、人工驳回、Agent 失败与人机一致率，从差异记录追到流程实例
- 人工归类决策差异，保存合成回归样例，发布前验证纯模型草稿
- PostgreSQL 持久化、Redis 协调、Flyway 迁移与架构约束测试

## 产品预览

### 为什么 Agent 执行成功，申请仍被退回？

截图使用模拟数据，账号、流程实例和追踪标识已替换为演示别名。顶部流程图展示了一笔采购申请。财务第一次退回后，申请人重新提交，触发了同一实例的第二次 Agent 执行。下图的 #10 给出通过建议，流程仍在等待财务确认。

![Agent 运行详情和模型输出](docs/images/agent-run-detail.png)

[查看两次执行](docs/images/agent-runs.png) · [查看该实例的审计记录](docs/images/operations-audit.png) · [跟随示例排查一次退回](docs/workflow-analytics.md)

### 比较不同版本的业务表现

另一组采购样本中，V1 的 3 个流程实例触发 4 次成功执行。财务已处理 3 次，其中 2 次与建议一致。待复核的 1 次不进入分母。截图来自隔离环境和本地模拟模型，V3 的失败用于验证输出校验。

![运行分析中的流程、人工复核和 Agent 版本对比](docs/images/workflow-analytics.png)

[流程定义](docs/images/workflow-definitions.png) · [流程实例](docs/images/process-instances.png) · [Agent 中心](docs/images/agent-center.png) · [运行分析说明](docs/workflow-analytics.md)

## 总体架构

```mermaid
flowchart LR
    User["用户"] --> Web["workflow-agent-web"]
    Web --> Service["workflow-agent-service"]
    Client["服务调用方"] --> Service
    Service --> Flowable["Flowable 8"]
    Service --> PostgreSQL["PostgreSQL"]
    Service --> Redis["Redis"]
    Service --> Agent["Agent Runtime"]
    Service --> Analysis["运行分析与差异复核"]
    Analysis --> PostgreSQL
    Agent --> Provider["LLM / 本地 Agent"]
    Agent --> Tools["受治理工具"]
```

前后端源码继续保持独立仓库和独立发布边界。本仓库只负责统一产品入口、本地编排和跨仓库版本关系。

| 组件 | 职责 |
| --- | --- |
| [`workflow-agent-service`](https://github.com/illuseahashmap/workflow-agent-service) | Maven 多模块后端，包含 Flowable、认证、租户、规则、Agent 定义、Provider、受治理工具、可靠运行账本、OpenAPI 治理和 PostgreSQL RLS |
| [`workflow-agent-web`](https://github.com/illuseahashmap/workflow-agent-web) | Vue 3 管理界面、BPMN 设计器、Agent 管理、Provider 配置和运行诊断 |

## 快速启动

AI 接手请先读 [环境安装与首次启动指南](docs/AI-BOOTSTRAP.md) 和 [AGENTS.md](AGENTS.md)，涵盖配置、SQL/基础数据初始化、旧库升级、可选 LangGraph 与验收。

环境要求：Git、Docker Engine、Docker Compose。

```bash
git clone --recurse-submodules https://github.com/illuseahashmap/workflow-agent.git
cd workflow-agent
cp .env.example .env
docker compose up --build
```

浏览器访问 `http://localhost:5174`，默认本地管理员账号从 `.env` 读取。

示例凭据只能用于本机评估，对外暴露服务前必须替换。后端 API 地址为 `http://localhost:8080`，健康检查地址为 `http://localhost:8080/actuator/health`。

当前后端已经具备 Agent 管理和执行基础：版本化 Agent 定义、加密 Provider 凭据、Mock/OpenAI Compatible Adapter、Worker 租约、Attempt、Step、Checkpoint、受治理工具、状态历史、恢复决策和模型调用记录。剩余重点是让恢复、取消、配额、工具策略和可观测性在故障及多租户场景下达到生产级要求。

本聚合仓库将前后端子模块固定到各自 `main` 分支的提交。产品基线发生变化时，应同步更新两个子模块引用。

如果克隆时没有拉取子模块：

```bash
git submodule update --init --recursive
```

[当前版本清单](release-manifest.json) · [运行分析与效果评估](docs/workflow-analytics.md) · [历史集成验收](docs/integration-release-20261127.md)

## 仓库结构

```text
workflow-agent
|-- compose.yaml
|-- deploy/
|-- docs/
|-- examples/
|-- workflow-agent-service/  Git 子模块
`-- workflow-agent-web/      Git 子模块
```

## 路线图

1. 完成 Agent Runtime 的恢复、取消、配额和可观测性加固。
2. 扩展人工复核和用户任务辅助，覆盖更复杂的异步交接与并行分支。
3. 实现可测试的人机协作流程生成器。
4. 扩展知识、工具、连接器和流程智能。

详细约束和落地顺序见[《Agent 协作架构》](docs/agent-collaboration-architecture.md)。

跨仓库质量基线、潜在风险、实施顺序和完成标准统一记录在[《项目治理与演进路线》](docs/project-governance-roadmap.md)。

## 参与贡献

项目当前处于架构与基础能力建设阶段。大范围改动前应先创建聚焦的问题，并维持前后端独立发布边界，具体见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

项目尚未选定许可证。在许可证文件加入前，公开可见的源码不代表已经授予生产再分发权利。
