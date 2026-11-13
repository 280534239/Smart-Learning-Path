# AI 协同演进材料

本目录用于说明智学路径如何通过真实 AI 会话完成需求拆解、代码修改、问题定位和验证。

## 材料入口

- [核心 Prompt 链](core-prompt-chains.md)
- [完整 Prompt 记录](../prompts/all-prompt-records.md)
- [提交与 Prompt 映射](../git-history/commit-prompt-map.md)
- [复现指南](../reproduction/README.md)
- [证据截图目录说明](evidence/README.md)

## 真实性说明

- Prompt 原文来自项目 `docs/prompts` 和本机 Codex 历史线程。
- 能对应到原始线程的 AI 回复标注为“原始回复摘录”。
- 只有项目处理摘要的内容标注为“项目存档摘要”。
- 尚未从原始会话截图的证据标注为“待补录”，不使用事后编写的内容冒充原始对话。

## 三组核心迭代

| 组 | 功能 | 主要 Prompt 来源 | 当前证据 |
| --- | --- | --- | --- |
| A | 学习内容自主选择与 API Key 排障 | `docs/prompts/2026-10-31-learning-content-prompts.md` | Prompt 原文、排障结果摘要、终端验证说明 |
| B | 初始诊断、独立页面、用户隔离与雷达图 | `docs/prompts/2026-11-04-learning-goal-initial-diagnosis-isolation-radar-prompts.md` | 4 条连续 Prompt、AI 快照方案、验证摘要 |
| C | 知识图谱树状化与资源完成标记 | `docs/prompts/2026-11-11-knowledge-tree-resource-completion-prompts.md` | Prompt 原文、AI 方案、构建与浏览器验证摘要 |
| D | 模型调用稳定性 Bug | `docs/prompts/2026-11-05-builtin-removal-goal-priority-ai-stability-user-center-prompts.md` | 模糊故障 Prompt、根因与修复摘要 |

## 证据补充状态

| 证据 | 状态 |
| --- | --- |
| Prompt 原文 | 已完成 |
| AI 原始回复摘录 | 部分完成 |
| 原始对话截图 | 待补录 |
| 代码 diff | 可通过 Git 查询 |
| 构建与接口验证 | 已完成，详见 [复现记录](../reproduction/reproduction-record-2026-11-13.md) |
| 演示录屏 | 待录制 |

## 取证要求

每组截图至少包含：

1. 用户发送的完整 Prompt；
2. AI 给出的方案、排查过程或修改建议；
3. 用户后续追问或纠偏；
4. 代码改动或运行结果；
5. 构建、接口、浏览器或耗时验证。

截图不得出现 API Key、JWT、数据库密码、真实邮箱、手机号、学号或未脱敏学习数据。
