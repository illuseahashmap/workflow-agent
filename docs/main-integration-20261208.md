# main 开发基线集成

日期：2026-12-08。本次将前后端已验证的集成分支合入 main，保留提交历史，并用 release-manifest 锁定各自的合并提交。`productionReady` 继续为 `false`。

## 合并依据

- 前端 PR #1 的 Frontend Verify 成功，合并提交 `a9c691cfb8f377ef6d3b29cf9cdd9bbb23743a18` 的 main Actions `48020920706` 也成功。
- 后端 PR #1 的 API 契约、完整 Maven verify、RAG 工具与 LangGraph/Flowable 验证全部通过。Backend Verify `48020820621`，LangGraph Runtime Verify `48020820679`，RAG 工具 `48020820634`。
- 首轮 LangGraph CI 因 PostgreSQL 缺 pgvector 失败；已改为仓库测试使用的 pgvector PostgreSQL 18 镜像并增加扩展预检，修复后重跑通过。没有跳过失败测试。
- 后端合并提交 `45e792f705f325cf8a076d7ce1515e32a8940639`。聚合 PR #1 在更新锁定提交后须再次通过镜像构建与版本一致性验证，合并后继续检查 main Actions。

## 仍然开放

本轮 Actions 的确定性集成测试不是付费真实模型验收。输出预算修复后的真实模型对照、memory policy 2 部署的真实 B 矩阵、生产过滤准入继续按后端执行手册验收，不能由主线合并自动视为完成。

拉取本基线使用 `git submodule update --init --recursive`，不要用 `--remote` 混入未经锁定的提交。现有数据库按 Flyway 升级，不重置旧数据、密钥或检查点。
