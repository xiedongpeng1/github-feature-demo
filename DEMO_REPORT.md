# GitHub 功能实战演示报告

账号：`xiedongpeng1`　｜　演示仓库：[xiedongpeng1/github-feature-demo](https://github.com/xiedongpeng1/github-feature-demo)

这份报告记录的是 2027-01-01 在真实账号中执行过的操作，不是功能列表的摘抄。点开每一项链接即可看到实际结果。

## 1. 仓库创建与基础设置

- 创建了独立公开仓库 `github-feature-demo`，没有改动原有的 `xiedongpeng` 仓库。
- 配置描述、主页、Topics，初始化默认分支 `main`，启用 Issues、Projects、Wiki、Discussions。
- 配置合并后自动删除分支、允许自动合并；之后由 PR 流程实际验证了自动清理。

## 2. README、Markdown、提交历史

- 更新 README，加入仓库导览、功能清单与链接。
- 演示标题、列表、引用、表格、代码块、任务清单、相对链接和图片徽章等 Markdown 用法。
- 仓库中保留了来自 Web 编辑器、GitHub API 和 PR 合并的多次提交；在 [Commits](https://github.com/xiedongpeng1/github-feature-demo/commits/main) 可查看作者、时间、SHA 与差异。

## 3. Issue 协作

- [Issue #1](https://github.com/xiedongpeng1/github-feature-demo/issues/1)：新增演示指南。
- 给 Issue 设置了负责人（自己）、3 个标签、里程碑 `v1.0.0 · 首个功能演示版`，添加了一条评论和一个 🚀 表情回应，正文使用任务清单。
- PR 描述写入 `Closes #1`；PR 合并后，Issue #1 自动关闭，状态原因为 `completed`。
- [Issue #4](https://github.com/xiedongpeng1/github-feature-demo/issues/4) 仍作为待规划示例保持开放；[Issue #5](https://github.com/xiedongpeng1/github-feature-demo/issues/5) 在添加徽章后通过评论说明并手动关闭。

## 4. 分支、提交与 Pull Request

- 从 `main` 创建 `feature/issue-1-guide` 分支，提交 `docs: add GitHub demo guide` 与 `docs: link demo guide from README` 两次改动。
- [Pull Request #2](https://github.com/xiedongpeng1/github-feature-demo/pull/2) 展示 2 个变更文件、46 行新增与 1 行删除。
- 添加了 PR 评论和一条 `COMMENTED` 审查记录，然后以 **Squash** 方式合并为 `21084a7`。
- 合并后 GitHub 自动删除了功能分支，远端只保留 `main`。

## 5. GitHub Actions 自动化

- 工作流：[Demo CI](https://github.com/xiedongpeng1/github-feature-demo/blob/main/.github/workflows/demo.yml)。
- 支持 `push` 与 `workflow_dispatch` 两种触发方式。
- 自动执行：检出代码 → 检查 README 和指南文件 → 写运行摘要 → 生成文本产物 → 上传 artifact。
- [推送触发的运行](https://github.com/xiedongpeng1/github-feature-demo/actions/runs/53132687869)：completed / success。
- [手动触发的运行](https://github.com/xiedongpeng1/github-feature-demo/actions/runs/53132990909)：completed / success。
- 每一步的结果、日志和运行摘要可在 Actions 页面展开查看。

## 6. GitHub Pages 静态站点发布

- 从仓库根目录的 `index.html` 发布：[打开在线演示站](https://xiedongpeng1.github.io/github-feature-demo/)。
- HTTP 访问结果为 200，Pages 状态为 `built`。页面展示演示卡片，并带一个原生 JavaScript 交互按钮。
- 免费个人账号的 Pages 需要公开仓库，因此本次使用了独立公开演示仓库。

## 7. Release 与标签

- [v1.0.0 · GitHub 功能演示首版](https://github.com/xiedongpeng1/github-feature-demo/releases/tag/v1.0.0)：正式 Release，标签 v1.0.0 指向 main 上的提交。
- 发布说明同时包含手写内容和 GitHub 自动生成的变更说明。
- 将 Actions 的真实构建产物上传为 Release 附件 `demo-artifact.zip`（235 字节）。

## 8. Discussions 社区讨论

- 在仓库启用 Discussions，并在 Announcements 分类创建了话题：[欢迎来到 GitHub 功能演示：你最想先体验哪一项？](https://github.com/xiedongpeng1/github-feature-demo/discussions/3)。
- 用于展示开放式交流：可以回复、引用、添加表情回应；它不要求像 Issue 一样必须有明确的待办。

## 9. Projects 看板

- 在个人账号创建了 Projects v2 看板：[GitHub 功能演示看板](https://github.com/users/xiedongpeng1/projects/1)。
- 选用 Board 模板，包含 `Todo`、`In Progress`、`Done` 三种状态列，可切换 Table、Roadmap 等视图。
- 说明：已创建看板与列，但该账号的现有 API 授权不含 `project` 权限，浏览器窗口随后被最小化，所以看板条目尚未写入；Issue #4、#5 可作为后续拖动演示的候选项。

## 10. 其他已演示的小功能

- **Star / Topics / 主页链接**：为演示仓库设置主题标签与主页地址，并在本账号内加了 Star。
- **通知订阅（Watching）**：实际将仓库设为 Watching，接收该仓库的通知。
- **差异比较与 PR 文件视图**：在 PR #2 中可见 `README.md` 与 `docs/hello-github.md` 的变更。
- **自动部署流水线**：GitHub Pages 的两次 `pages build and deployment` 运行均由 GitHub 记录在 Actions 中。

## 未在本次中实操的 GitHub 能力

GitHub 还有数百项功能，不能把一次演示说成真的“全部”。以下项目需要额外套餐、权限或安全确认，本次没有改动：

- GitHub Copilot、Codespaces 等消耗付费/免费配额的服务；
- GitHub Packages 的发布、GitHub Gist（当前令牌没有 `gist` 权限）；
- 组织、团队、企业、SAML SSO、审计日志；
- 计费、付款、 Sponsors；
- 账号安全设置、SSH/GPG 密钥、双重验证、恢复码；
- 生产级分支保护、访问审查、私有漏洞报告、代码扫描高级配置；
- 个人资料头像、真实姓名、简介等需要本人提供信息的内容。

> 本仓库是功能演示用途，不含真实敏感数据。
