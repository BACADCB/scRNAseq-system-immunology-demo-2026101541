# GitHub 进阶使用说明

本文件说明作业 04 在基础教程之上的进阶操作：分支、Pull Request、Issue 与项目看板、GitHub Actions、Tag / Release。

本地项目已经准备好，下面按顺序在项目根目录执行即可。

## 0. 项目信息

```text
GitHub 账号：BACADCB
仓库名：scRNAseq-system-immunology-demo-2026101541
远程地址：git@github.com:BACADCB/scRNAseq-system-immunology-demo-2026101541.git
本地分支：main（稳定版）、revision_1（待合并的修订分支）
本地标签：v1.0.0
```

## 1. 在 GitHub 创建空仓库

登录 GitHub，点击右上角 `+` → `New repository`：

```text
Repository name: scRNAseq-system-immunology-demo-2026101541
Description: R scripts for scRNA-seq analysis in medical omics and systems immunology
Visibility: Public（推荐，便于老师直接访问并打分）
```

> 注意：教程默认写的是 Private。但本作业会按项目链接打分，如果仓库设为 Private，老师无法打开链接。**建议选择 Public**；如果必须 Private，请到 `Settings → Collaborators` 添加老师的 GitHub 账号。

不要勾选 `Add a README file`、`Add .gitignore`、`Choose a license`，因为本地已经有这些内容，避免首次 push 冲突。

## 2. 推送本地内容到 GitHub

在项目根目录打开终端（VS Code 终端或 PowerShell），执行：

```powershell
cd "C:\Users\76072\Desktop\git\scRNAseq-system-immunology-demo-2026101541"

git push -u origin main
git push -u origin revision_1
git push origin v1.0.0
```

如果首次推送时提示登录，按浏览器 / VS Code 提示完成 GitHub 认证后重试。

本项目使用 SSH 推送。如提示 `Permission denied (publickey)`，请确认已将本机 SSH 公钥添加到该 GitHub 账号：`Settings → SSH and GPG keys → New SSH key`。

验证远程分支和标签：

```powershell
git ls-remote --heads origin
git ls-remote --tags origin
```

## 3. 查看 GitHub Actions

仓库已包含工作流 `.github/workflows/r-script-check.yml`。每次 push 以及向 `main` 提 Pull Request 时，GitHub 会自动解析检查 `scripts/` 下的所有 R 脚本。

操作：

```text
GitHub 仓库页面 → Actions → R script syntax check
```

应看到一次成功的运行记录。README 顶部的徽章在 Actions 运行后会自动显示状态。

## 4. 创建 Issue

仓库已提供 Issue 模板：`.github/ISSUE_TEMPLATE/bug_report.md` 和 `feature_request.md`。

在仓库页面 `Issues → New issue` 中创建至少 2 个 Issue，例如：

**Issue 1（对应本次修订，PR 合并时自动关闭）**

```text
标题：[Enhancement] Tighten mitochondrial QC threshold (revision 1)

正文：
## Background
Current QC uses percent.mt < 15 in scripts/02_qc_cluster_marker.R.
For revision 1 we plan to tighten the threshold to 10 to reduce mitochondrial contamination.

## Tasks
- [ ] Change percent.mt threshold from 15 to 10
- [ ] Update docs/analysis_notes.md and CHANGELOG.md
- [ ] Open a Pull Request from revision_1 to main
```

**Issue 2（记录后续计划）**

```text
标题：[Task] Plan v1.1.0 release notes

正文：
Record the threshold update in CHANGELOG.md and publish release v1.1.0
after revision_1 is merged into main.
```

## 5. 使用 Projects 看板

在仓库页面点击 `Projects` → `New project` → 选择 `Board`：

```text
项目名称：作业_04_GitHub进阶
```

将 Issue 1、Issue 2 加入看板，并移动到对应列：

```text
Todo        —— 尚未开始的 Issue
In Progress —— 正在处理的 Issue（例如 Issue 1）
Done        —— 已完成的 Issue
```

截图或确认看板已保存，作为作业过程记录。

## 6. 创建 Pull Request 并合并

分支 `revision_1` 已包含一次提交：把线粒体比例阈值从 15 调整为 10，并更新了分析记录和 CHANGELOG。

在仓库页面 `Pull requests → New pull request`：

```text
base: main
compare: revision_1
标题：Tighten mitochondrial QC threshold for revision 1
```

正文示例：

```text
## Summary
- Change percent.mt threshold from 15 to 10 in scripts/02_qc_cluster_marker.R
- Update docs/analysis_notes.md
- Update CHANGELOG.md

Closes #1

## Checklist
- [x] R scripts pass the GitHub Actions syntax check
- [x] No large data files are committed
- [x] Parameters are documented
```

提交 PR 后：

1. 等待 Actions 检查通过；
2. 在 `Files changed` 页面检查修改；
3. 如有需要，在该 PR 的 `Conversation` 中评论并请求 review；
4. 点击 `Merge pull request`，合并方式选择 `Create a merge commit`（保留分支记录）；
5. 合并后可删除 `revision_1` 分支。

## 7. 发布 Release 和 Tag

### v1.0.0（初始版本）

`v1.0.0` 标签已在本地创建并推送。在仓库页面 `Releases → Draft a new release`：

```text
Choose a tag: v1.0.0
Release title: v1.0.0 - Initial scRNA-seq analysis workflow
```

说明可直接复制 `CHANGELOG.md` 的 1.0.0 条目。

### v1.1.0（合并 revision_1 之后）

合并 PR 后，在本地更新 main 并创建新标签：

```powershell
git checkout main
git pull
git tag -a v1.1.0 -m "Release v1.1.0: tighter mitochondrial QC threshold"
git push origin v1.1.0
```

然后在 GitHub 的 `Releases` 页面基于 `v1.1.0` 发布 Release，标题建议：

```text
v1.1.0 - Tighter mitochondrial QC threshold
```

## 8. 上传后检查

打开 GitHub 仓库页面，确认：

- [ ] `README.md`、`.gitignore`、`CHANGELOG.md` 可见
- [ ] `scripts/` 下有 2 个 R 文件
- [ ] `docs/` 下有 `analysis_notes.md` 和 `advanced_usage.md`
- [ ] `.github/` 下工作流和模板可见
- [ ] 没有 `.rds`、`.gz`、`matrix.mtx` 等大型文件
- [ ] 已存在 `revision_1` 分支、PR 记录、Issue、看板和 Release

## 9. 提交作业

确认项目已完成并推送到 GitHub 后，发送邮件：

```text
收件人：3546709748@qq.com
主题：作业_04_曾越_2026101541
正文：
老师好，本次作业的 GitHub 项目链接为：
https://github.com/BACADCB/scRNAseq-system-immunology-demo-2026101541
```

注意：

- 邮件主题必须严格为 `作业_04_曾越_2026101541`；
- 不要重复发送；
- 截止时间为 12 月 28 日 22:00。
