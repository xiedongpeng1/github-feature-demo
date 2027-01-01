# 从零开始：跟着这个仓库学 GitHub

本文件是在独立分支 `feature/issue-1-guide` 上创建的，随后通过 Pull Request 合并到 `main`。

## 1. Issue：先讲清楚要做什么

Issue 是任务、缺陷或建议的记录。每个 Issue 有编号、标题、正文、负责人、标签、里程碑、评论和状态。
GitHub 的 Issue 和 Pull Request 共用编号，所以第一个 Issue 是 `#1`。

## 2. Branch：把改动和主线隔开

`main` 是默认分支。新建功能分支后，可以先在隔离环境中提交改动，不会立即影响主线。

```bash
git switch -c feature/issue-1-guide
# 编辑、保存文件
git add .
git commit -m "docs: add GitHub demo guide"
git push -u origin feature/issue-1-guide
```

## 3. Commit：保存一个可追溯的版本

每次提交都有一个唯一 SHA、作者、时间和提交说明，可在提交历史或 `git log` 中查看。

## 4. Pull Request：检查、讨论、再合并

PR 会把分支上的改动与目标分支比较，展示文件差异，并允许多人审查、评论和合并。
在 PR 描述里写 `Closes #1`，合并后 GitHub 会自动关闭对应的 Issue。

## 5. Actions：让机器自动检查

工作流文件保存在 `.github/workflows/`。推送、PR、手动触发等事件都可以启动流水线。

## 6. Pages：发布静态网站

仓库里的 HTML/CSS/JS 可以直接发布成网站；免费账号的 Pages 需要公开仓库。

## 7. Release：标记一个交付版本

Release 通常关联一个 Git 标签，可以写发布说明，也可以附上构建产物。

---

回到仓库说明：[README](../README.md)
