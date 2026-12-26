# 主子 Agent 第一版交接

本次产品锁定后端 Flyway V96 和配套 Web。应用入口、依赖与启动见 [AI 接手指南](AI-BOOTSTRAP.md)。检出后运行 `git submodule update --init --recursive` 和 `python scripts/check-release.py`，确保使用清单中锁定的两个版本。

## 如何使用

1. 先发布同租户的专家版本，选用 LangGraph v2，配置输入对象与结构化输出。主子使用相同的输入契约、部署制品、模型和 Provider。
2. 在主 Agent 版本表单中选择“委派子 Agent”，配置专家别名、版本、职责、时限、父收尾预留和最多一或两次串行委派。旧版不会被自动启用。流程节点如有限定工具范围，也要允许委派。
3. 在运行详情查看主子任务、专家别名、状态和各自的调用记录。父等待时让出执行权。串行子复用同一个根准入名额，实际发出的模型调用仍受账户限制。主任务停止会同时停止未完成的子任务。
4. 白名单内的已确认技术失败、任务到期或明确不适用时可在原预算内改派一次不同专家。子任务不能继续派发。第一版不支持并行、多层、跨租户、切换模型以及通用计划重写。授权丢失和未确认的外部结果不能被当作安全改派。

[设计、故障恢复和两轮审查](../workflow-agent-service/docs/architecture/agent-delegation-recovery.md)列出交接边界、预算和对应测试。原有 [V91 工具策略](tool-policy-v91.md) 仍可独立使用。

## 结果与运行保护

本版可在工具策略中选择专家与主管必须一致的输出字段，沿用原有 V93 表结构。旧版本默认不增加字段绑定。详情区分专家是否适用和主任务是否已收到回执，运行审计可按规则命中和兜底选择查询。详见[本轮约束和验收记录](../workflow-agent-service/docs/architecture/agent-delegation-hardening.md)。

## 主子整组模型预算

可在根版本的运行引擎配置里同时设置 Token 总量和人民币费用上限。子任务、改派、重试及独立核验模型共用一份账本，未决用量持续冻结。启用前需要支持发送绑定和计量上界的受信网关。见[设计及两轮交叉审查](../workflow-agent-service/docs/architecture/agent-family-budget.md)和[价格配置、离线复验与真实账单核对](../workflow-agent-service/docs/operations/agent-family-budget.md)。旧版默认不启用。

## 未知外呼对账

平台管理员在「租户管理 → 外呼对账」按主任务或子任务 ID 查找被隔离的模型请求。启用发送绑定后，当前任务和主任务都已结束且受信网关已提供终态证明时，可导入签名文件。只释放对应许可，不改写工作流结果。未绑定请求继续支持双人核销。详见[设计和两轮审查](../workflow-agent-service/docs/architecture/trusted-call-reconciliation.md)及[启用条件和远端验收](../workflow-agent-service/docs/operations/version-runtime-and-call-reconciliation.md#v94-签名核销)。

## 验收入口

[远端真实模型执行与回传](../workflow-agent-service/docs/operations/remote-agent-delegation.md)包含无需模型的检查、制品更新、资源预检、独立测试版本、显式启动和重入条件。本轮真实模型只在远端执行。目标用例为远郊上门服务，预期 `MANUAL_REVIEW`、`AREA-R7`。常规路径共 3 次模型调用，上限 5 次。独立手动用例不验证 RAG 准确率。

新 Worker 代码要求更新制品指纹。先排空旧任务或保留匹配旧指纹的 Worker。根 Compose 不会自动启动 LangGraph Worker。生成的清单、凭据和状态应在仓库外保存。此版本仍处于验收阶段。
