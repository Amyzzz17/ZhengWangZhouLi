# GitHub 迁移与提交

1. 在现有团队仓库开一个整理分支，以 [文件迁移表](file_migration.csv) 为准复制模板内容。表里的 `final` 指正式演示稿、报告、主图和结果表，`supporting` 指当前分析的诊断、敏感性或图表底表，`reproduction` 指代码或输入。原 GitHub 的过程文件已用提交链接列在 [archive](../archive/README.md)。
2. 按 [演示稿对照表](presentation_crosswalk.md) 核对每张图和每个结果表。沿用小写和下划线，文件名写清分析主题。特别注意旧 `Results/Fig3/` 是 slide 3 的区域容量总览，Reynold 的 RQ3 是 report §3.4、slides 10–12。用三个不同的目录名分别存放主图 `final/figures/`、结果表 `final/tables/` 和诊断 `final/supporting/`。
3. 合并整理分支后，从 GitHub 打开 README、演示稿和结果表。若课程另收 PDF 或独立 executive summary，用团队确认的版本更新 `final/documents/`。当前可核实的是 16 页 PPTX 和更新后的 DOCX。旧 8 页 PDF 与旧估计值对应，单页 executive summary 是草稿。
4. 在提交用 commit 上建 `v1.0.0`。只需 tag 时可运行下面命令。也可以在 GitHub 的 **Releases → Draft a new release** 选择同一个 commit、创建 tag，并用下方文案发布。 [GitHub 官方发布说明](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)

```bash
git tag -a v1.0.0 <submission-commit-sha> -m "ENVIRON 712L final submission"
git push origin v1.0.0
```

### Release title

ENVIRON 712L Final Submission

### Release notes

This release contains the group presentation, analytical report, final figures and tables, and reproducible notebooks for the analysis of China’s solar PV exports, 2022–2025. See the README for the presentation crosswalk, data sources and retrieval instructions.
