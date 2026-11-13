# Git 演进记录

## 仓库信息

- 地址：`https://github.com/280534239/Smart-Learning-Path`
- 分支：`main`
- 初始提交：`3e54148`
- 材料基线：`87389c0`
- 新增材料提交至 `e48af4f`

## 材料

- [提交与 Prompt 映射](commit-prompt-map.md)
- [Git 单行日志](git-log-index.txt)

## 导出完整日志

正式提交前在仓库根目录执行：

```powershell
git log --reverse --date=iso-strict --pretty=format:"=== %H%nAuthor: %an <%ae>%nDate: %ad%nSubject: %s%n" --stat > docs/git-history/git-log-full.txt
```

## 说明

现有历史中的 `0404ad9 all` 是一次阶段性汇总提交，覆盖 95 个文件和 26790 行新增。该提交粒度过粗，应如实保留并在映射中说明，不通过伪造日期或补写历史来掩饰。
