# 提交与 AI 协作映射

| 提交 | 功能/模块 | Prompt 证据 | 主要文件 | 验证 |
| --- | --- | --- | --- | --- |
| `3e54148` | 项目骨架 | `2026-10-31-codex-prompts.md` 第 03 条 | `backend/`、`frontend/` | 前后端最小联调 |
| `c5e0e3d` | 首版多模块落地 | 2026-10-31 至 2026-11-02 多组 Prompt | 多个模块 | 阶段集成验证 |
| `4e684fa` | AI 悬浮助手 | `2026-11-02-floating-assistant-pet-prompts.md` | `AssistantPet.vue` | 页面交互验证 |
| `3c93d8a` | 学习内容功能 | `2026-10-31-learning-content-prompts.md` | 学习内容相关模块 | 功能验证 |
| `a349906` | 前端视觉与导航 | `2026-11-03-frontend-visual-sidebar-header-prompts.md` | `AppLayout.vue` 等 | 桌面/移动端验证 |
| `c32bf34`、`ea8dd13` | 初始诊断 | `2026-11-04-learning-goal-initial-diagnosis-isolation-radar-prompts.md` | 诊断模型、路由、页面 | 初始诊断流程 |
| `ea91c1f` | 用户数据隔离 | 同上第 05 条 | 鉴权与归属查询 | 双账号隔离 |
| `0887c80` | 历次诊断雷达图 | 同上第 06 条 | `RadarChart.vue`、快照服务 | 快照幂等验证 |
| `cd0ba06`、`2e63512` | 内容生成与模型稳定性 | `2026-11-05-builtin-removal-goal-priority-ai-stability-user-center-prompts.md` 第 03 条 | LLM、生成服务、前端等待状态 | 内容生成实测 |
| `a9c6d93`、`1cc9464` | 用户中心 | 2026-11-05 第 04 条及用户中心方案 | `UserCenter.vue`、统计服务 | 接口与页面验证 |
| `0404ad9` | 阶段汇总 | 2026-11-02 至 2026-11-07 多组 Prompt | 95 个文件 | 阶段集成；提交粒度过粗 |
| `41991f0` | 知识图谱树状化 | `2026-11-11-knowledge-tree-resource-completion-prompts.md` 第 01 条 | `KnowledgeMap.vue` | 构建与浏览器截图 |
| `87389c0` | 资源完成标记 | 同上第 02 条 | `KnowledgeMap.vue` | 完成状态与刷新验证 |
| `9bf8853` | 密钥脱敏 | 项目安全审查 | `backend/app/core/config.py`、`.gitignore` | 跟踪文件密钥扫描 |
| `76b2260` | AI 演进材料 | `docs/prompts/` 全部记录 | `docs/ai-evolution/`、`docs/git-history/` | Prompt 数量与来源核对 |
| `03b5c22` | 技术报告与演示脚本 | 项目文档整理 | `docs/*.docx`、`docs/*.pdf` | 文件完整性检查 |
| `c4d4727` | 截图与复现指南 | 项目运行验收 | `README.md`、`docs/screenshots/`、`docs/reproduction/` | `npm run build`、Python 编译、健康检查 |
| `e48af4f` | Git 演进日志 | 本文档映射 | `docs/git-history/git-log-index.txt` | `git log` 导出 |

## 说明

- 映射按主题整理，部分 Prompt 与提交不是严格一对一。
- `0404ad9 all` 是现有历史中唯一的粗粒度汇总提交。
- 新增材料提交应在 `git log` 中保持单一主题。
