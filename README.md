# ai-projects

Java 转 AI 应用开发的**实战项目**仓库。学习笔记与练习代码在 [ai-learning](https://github.com/Kurt-95/ai-learning)。

- 仓库地址：https://github.com/Kurt-95/ai-projects
- 本地路径：`C:\Users\Administrator\ai-projects`

## 项目

| 项目 | 目录 | 技术栈 | 对应计划 | 状态 |
| --- | --- | --- | --- | --- |
| 本地知识库问答 | `kb-qa/` | Spring Boot + Spring AI（或 LangChain4j）+ pgvector + DeepSeek | W6–W11 | 未开始 |
| 工具型 Agent | `agent-mcp/` | kb-qa + Function Calling + ChatMemory + MCP Server | W12–W17 | 未开始 |

## 项目 README 必答六问

每个项目根目录的 README 都要回答这六条，缺一条不算交付：

1. 一句话：解决谁的什么问题。
2. 架构：请求从哪进、经过哪几层（文字版即可）。
3. 边界：哪些是我写的，哪些参考了开源项目（写清借鉴点）。
4. 难点：现象 → 排查 → 结论，至少 1 个完整故事。
5. 数字：准确率 / 首字延迟 / Token 成本，至少 1 项量化。
6. 对应 JD：勾中岗位能力清单里的哪几条。

## 硬规则

- 每个项目 clone 后按 README 能跑通。
- 不放截图代替代码、不放 PPT、不放没有 README 的空壳。
- key、连接串一律走环境变量或 `.env`（已加入 `.gitignore`）。
