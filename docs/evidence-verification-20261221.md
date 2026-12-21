# 原文核验集成版本

本次仅更新后端，前端版本沿用[上次集成](main-integration-20261208.md)。在产品根目录执行以下命令。

```sh
git submodule update --init --recursive
python scripts/check-release.py
```

进入 workflow-agent-service，按[执行手册](../workflow-agent-service/docs/operations/remote-evidence-verification.md)运行。默认不切换旧 Agent，独立演示复用同一模型与凭据。需 V89、新发布的 LangGraph v2 和已审查的 memory v2 清单。

[本地定向回归](../workflow-agent-service/docs/quality/evidence-verification-regression.md)共 51 个 Java、102 个 Python 用例通过。真实核验、成本、误放和人工任务结果仍待远端验证，productionReady 保持 false。
