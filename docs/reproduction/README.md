# 复现指南

完整的 10 分钟复现路径已合并到项目根目录 [README.md](../../README.md#10-分钟极速复现)。

## 材料

- [复现性声明](reproduction-declaration.md)
- [2026-11-13 环境核验记录](reproduction-record-2026-11-13.md)
- [环境变量模板](../../backend/.env.example)

## 已验证环境

| 组件 | 版本 |
| --- | --- |
| 操作系统 | Windows_NT 10.0.26300.0 |
| CPU | Intel Core i7-14650HX |
| 内存 | 约 16 GB |
| PowerShell | 7.6.5 |
| Python | 3.12.16 |
| Node.js | 24.18.0 |
| npm | 11.16.0 |
| MySQL | 8.0.46 |
| Microsoft Edge | 157.0.4341.46 |

## 重要说明

- Windows 项目脚本默认假设 MySQL 位于 `D:\MySQL\MySQL Server 8.0`。
- 非 Windows 环境应使用已有 MySQL 8.0，并设置 `DATABASE_URL`。
- 真实 AI Key 只能保存在本地 `backend/.env` 或部署环境中。
- 未配置 AI Key 时，部分 AI 生成功能无法完成端到端演示。
