# 02 远程电脑上用 Codex CLI

Codex CLI 是 OpenAI 的命令行编程助手，能读项目、改代码、跑命令。下面按「登录 → 写约定 → 下任务 → 审阅 → 续接」的顺序整理，示例以 Windows 的 PowerShell 为准（macOS / Linux 终端写法见注释）。账号和额度由你自己的 OpenAI / ChatGPT 账号决定，请遵守 OpenAI 的使用条款。

## 安装检查

```powershell
node -v          # 建议 Node.js 22 及以上
codex --version  # 已安装会显示版本号
# 未安装：
npm install -g @openai/codex
```

## 第一次登录

两种方式：

- **ChatGPT 账号登录**：运行 `codex`，按提示在浏览器里确认。在远程桌面里，直接用桌面里的 Chrome 完成，回调地址就在同一台机器上，不会出现「本地浏览器访问不到回调」的问题；
- **API 密钥**：

```powershell
$env:OPENAI_API_KEY = "sk-..."   # 只在当前 PowerShell 窗口生效
codex
# macOS / Linux：export OPENAI_API_KEY="sk-..."
```

密钥不要写进代码仓库；需要长期使用时，用「编辑账户的环境变量」保存为用户环境变量，或使用密钥管理工具。

## 用 AGENTS.md 写项目约定

Codex 会读取项目里的 `AGENTS.md`：

```markdown
# AGENTS.md
- 测试命令：pytest -q
- 代码风格：沿用现有写法，不引入新依赖
- 不要修改 migrations/ 目录
- 提交前先跑 lint：ruff check .
```

同时使用多个 AI 编程工具时，`AGENTS.md` 和 `CLAUDE.md` 的内容可以保持一致（Claude 账号需自备，限 Anthropic 支持的国家/地区使用）。

## 审批模式怎么选

会话里输入 `/approvals` 切换：

| 场景 | 建议 |
|-----|-----|
| 不熟悉的仓库、第一次合作 | 每一步都需要确认 |
| 熟悉的项目、范围明确的小任务 | 只在执行命令或访问网络时确认 |
| 任何模式 | 开始前先 `git commit` 一次，改坏了随时回退 |

## 审阅与续接

- 每一轮改完用 `git diff` 看改动，自己跑一遍测试；
- 第二天：在同一项目目录运行 `codex resume`，从历史会话里选一个继续；
- 上下文已经很长时，开新会话并先让它读最近的提交记录。

更多和工具无关的通用做法，见 [03 通用 AI 编程技巧](03-long-running-tasks.md)。

---

延伸阅读：[远程电脑用 Codex（原文）](https://m.mingfeng-mall.xyz/guide/rd-codex-gongzuoliu.html?utm_source=gh_own_rd)

[← 返回目录](../README.md)
