# 运行时审查集成版本

本次采用后端主线 49a4ae3 加本轮修复，前端保留 a9c691cf。产品仓库与子模块提交以 release-manifest.json 为准。运行 `python scripts/check-release.py` 校验当前检出。

- [审查记录和回归边界](../workflow-agent-service/docs/quality/graph-review-20261226.md)
- [远端原文核验和修复验收](../workflow-agent-service/docs/operations/remote-evidence-verification.md)
- [远端上轮真实五例](../workflow-agent-service/docs/quality/verifier-v4-tool-repair-full-flow-20261223.md)

测试环境需平台库 V90 和独立的检查点库。原文核验与参数修复分别配置，旧版本不自动开启。上轮五例均首次给出合法工具参数，修复分支的真实全流程、负向裁决和本次代码的模型表现仍待远端复测。
