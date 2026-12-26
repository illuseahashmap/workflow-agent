# V91 版本工具策略与验收范围

产品分支为 `codex/integration-hardening`。按[接手指南](AI-BOOTSTRAP.md)初始化两个子模块并运行 `python scripts/check-release.py`。提交以 [release-manifest.json](../release-manifest.json) 为准。旧版审查见[上次集成记录](graph-review-20261226.md)。

## 本轮交付

- 后端 Flyway [V91](../workflow-agent-service/platform-migrations/src/main/resources/db/migration/platform/V91__store_agent_tool_policy.sql) 为 Agent 版本增加独立工具策略。旧输出契约仍可读，升级数据库不自动启用策略。使用本轮前端时先部署匹配的后端。
- 前端入口为 **Agent 中心 → 版本管理 → 配置 → 平台 Agent → 工具策略**。可选择公共工具、业务分组、必需回执、可选前置工具和缺项时允许的决策。发布需绑定 LangGraph v2。配置约束与兼容性见[工具策略手册](../workflow-agent-service/docs/operations/graph-tool-policy.md)。
- Java 负责权限、可用工具、必查回执和请求预算。LangGraph 组织路由、规划和恢复。模型在已获准的范围内选择工具。使用事实清单时按清单限定范围，不能再配置条件分组。
- Compose 可选传入 `WORKFLOW_AGENT_PROVIDER_CONTEXT_TOKENS`、`WORKFLOW_AGENT_PROVIDER_DEFAULT_OUTPUT_TOKENS` 和 `WORKFLOW_AGENT_PROVIDER_SAFETY_TOKENS`。全局窗口默认 0，保留单次请求自己的限制。确认目标模型规格后再配置。根 Compose 不包含完整图宿主与 Worker 部署。

## 验收与后续

本机已覆盖策略保存与发布、旧草稿、模型提案约束、计划修订重放、授权撤销、请求上限、空库迁移和原生演示。浏览器表单测试使用模拟 API，后端另以真实 HTTP 和独立数据库测试。MCP 绑定与草稿保存仍分两次请求，绑定失败时需核对草稿和授权再重试。

**[远端真实模型执行说明](../workflow-agent-service/docs/operations/remote-tool-policy-comparison.md)** 包含环境准备、两组部署、显式启动、只读采集和逐题回传。每组 5 个合成工单，使用相同回答与核验模型，唯一实验变量是工具策略。远端验证仍待执行。不要把离线通过记作真实模型成绩，或据此声称多工具选序和生产可靠性已经验证。
