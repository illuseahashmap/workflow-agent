# AI 接手入口

本版使用 Flyway V96。[整组模型预算](workflow-agent-service/docs/operations/agent-family-budget.md)默认关闭，启用前需确认受信网关、价格和单次计量上界。[可信外呼核销](workflow-agent-service/docs/operations/version-runtime-and-call-reconciliation.md#v94-签名核销)默认关闭。主子 Agent 第一版已锁定在产品清单。先读[版本范围](docs/agent-delegation-v1.md)和[真实模型验收](workflow-agent-service/docs/operations/remote-agent-delegation.md)。真实模型仅在远端显式启动。

V91 工具策略的两组真实模型执行与回传请读[远端验收说明](workflow-agent-service/docs/operations/remote-tool-policy-comparison.md)。

首次安装、配置、启动或排障，先读 [docs/AI-BOOTSTRAP.md](docs/AI-BOOTSTRAP.md)。以代码、锁文件和 `release-manifest.json` 为准，不依赖之前的聊天记录或某台电脑的绝对路径。

维护依赖版本、配置键、端口、迁移、初始化数据或启动命令时，同步更新该文档及相关 `.env.example`。平台表和基础数据由后端 Flyway 管理，Flowable 本地表由 local profile 初始化，Python 检查点使用独立数据库。不要把开发数据直接插入业务账本。

先检查工作区和现有服务；不要为启动项目重置已有数据库、密码、密钥、检查点或 Git 历史。已有库升级先读后端的分支升级说明。真实 Provider 调用与脚本化验收分别记录，跳过项不计为通过。
