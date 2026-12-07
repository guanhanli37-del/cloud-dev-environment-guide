# 01 远程电脑上的 Claude Code 日常工作流

> Claude Code（Claude 账号需自备，限 Anthropic 支持的国家/地区使用）。远程环境只提供电脑和网络，不包含任何 AI 服务的账号或额度，请遵守 Anthropic 的使用条款。

工具装好只是第一步。真正决定效率的，是每天怎么开工、怎么下指令、怎么审阅 AI 改过的代码、什么时候提交。下面按「一天的工作」顺序走一遍。示例以 Windows 远程桌面里的 PowerShell 为准，命令在 macOS / Linux 终端里基本相同。

## 开工：进入项目目录

```powershell
cd $HOME\projects\shop-api
claude
```

建议**一个项目一个终端窗口、一个对话**，不要在同一个对话里处理几个不相关的项目，上下文会互相干扰。Windows Terminal 可以开多个标签页，一个跑 AI 工具，一个看 `git diff` / 跑测试。

## 写好项目记忆：CLAUDE.md

在项目根目录放一个 `CLAUDE.md`，写长期有效的约定，每次启动会自动读取：

```markdown
# CLAUDE.md
- 测试命令：pytest -q
- Lint：ruff check .
- 不要修改 migrations/ 目录
- 沿用现有日志写法，不引入新依赖
- 提交信息用中文，说明「做了什么、为什么」
```

个人通用偏好可以写在用户目录下的 `.claude\CLAUDE.md`（macOS / Linux 为 `~/.claude/CLAUDE.md`），对所有项目生效。

## 下指令：一次一件事，写清楚验收标准

比起「帮我优化一下登录」，下面这种写法返工少得多：

- **目标**：登录接口在密码错误 5 次后锁定 15 分钟；
- **范围**：只改 `auth/` 目录，不动数据库迁移文件；
- **验收**：新增单元测试，`pytest tests/test_auth.py` 全部通过；
- **约束**：沿用现有日志写法，不引入新依赖。

## 审阅：每一轮都看 diff

```powershell
git status
git diff --stat     # 先看改了哪些文件、各改多少行
git diff            # 再看具体改动
```

重点看三件事：有没有改到你说过不要动的文件；有没有删掉「看起来没用」但其实被别处调用的代码；新增的依赖和配置是否合理。VS Code / Cursor 左侧的「源代码管理」面板看 diff 更直观。

## 测试与提交：小步提交，方便回退

- 自己跑一遍测试和 lint，不要只看 AI 说「测试通过」；
- `git add -p` 逐块确认要提交的内容，把临时调试代码挡在外面；
- 一个功能点一个提交，改坏了用 `git revert` 精确撤回；
- 阶段性 `git push`，这也是最基础的备份。

## 添加 MCP 服务器

```powershell
claude mcp add <名称> -- <启动命令>
claude mcp list          # 查看状态
```

本地启动型 MCP 第一次运行会下载依赖，先在终端手动跑一次启动命令确认能装上。

## 收工：关掉标签页

远程桌面关掉浏览器标签页后，桌面会保持在后台，下次打开回到原来的样子。离开前把要交代的任务一次说清楚：任务中途如果需要你确认权限，会停下来等待。按连线时间计费的远程电脑，关掉标签页通常就不计时，具体以服务商说明为准。

## 第二天：接上次的对话

```powershell
claude --continue   # 接上这个目录最近一次的对话
claude --resume     # 列出历史对话，选一个继续
```

上下文已经很长、话题也换了，开新对话更清爽：先让它读最近的提交记录（`git log --oneline -10`），再说今天要做什么。

---

延伸阅读：[远程电脑 AI 编程日常流程（原文）](https://m.mingfeng-mall.xyz/guide/rd-claude-code-gongzuoliu.html?utm_source=gh_own_rd) · [CLAUDE.md 记忆文件](https://m.mingfeng-mall.xyz/guide/rd-claude-md-jiyi.html?utm_source=gh_own_rd)

[← 返回目录](../README.md)
