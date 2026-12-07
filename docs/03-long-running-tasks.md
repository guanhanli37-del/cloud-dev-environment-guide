# 03 通用 AI 编程技巧

不管用的是 Claude Code（Claude 账号需自备，限 Anthropic 支持的国家/地区使用）、Codex、Cursor 还是别的 AI 编程工具，也不管在本地还是远程电脑上，下面这些习惯都能明显减少返工。

## 1. 任务描述：目标、范围、验收、约束

| 要素 | 示例 |
|-----|-----|
| 目标 | 给导出接口加分页，每页 50 条 |
| 范围 | 只改 `api/export/` 目录 |
| 验收 | 新增测试，`npm test` 全部通过 |
| 约束 | 不引入新依赖，沿用现有错误处理写法 |

一次只交代一件事。几件不相关的事，开几个对话分别做。

## 2. 开工前先提交一次

```bash
git add -A
git commit -m "AI 改动前的进度"
```

AI 改坏了，`git diff` 看得清楚，`git restore .` 或 `git revert` 就能回到原样。

## 3. 每一轮都自己看 diff、自己跑测试

- 先 `git diff --stat` 看改了哪些文件，再看具体内容；
- 留意有没有动到不该动的目录、有没有删掉别处在用的代码；
- 测试和 lint 自己跑一遍，不要只看 AI 说「测试通过」。

## 4. 把项目约定写成文件

把测试命令、代码风格、不能改的目录写进 `CLAUDE.md` / `AGENTS.md` / Cursor Rules，每次对话不用重复交代。几个工具一起用时，内容保持一致。

## 5. 把输出留下来

长任务跑完之后想看完整过程，把输出同时写进日志文件：

```powershell
# Windows PowerShell
npm test 2>&1 | Tee-Object -FilePath "$HOME\logs\test-$(Get-Date -Format MMdd-HHmm).log"
```

```bash
# macOS / Linux
npm test 2>&1 | tee ~/logs/test-$(date +%m%d-%H%M).log
```

## 6. 上下文太长就开新对话

对话越长，越容易忘记前面的约定。换话题或感觉它开始「答非所问」时，开新对话，先让它读 `git log --oneline -10` 和项目约定文件，再说今天要做什么。

## 7. 密钥和账号信息不要进仓库

API 密钥、`.env`、令牌放在环境变量或密钥管理工具里，`.gitignore` 里排除 `.env`。让 AI 读项目前，先确认目录里没有不该给它看的文件。

## 离开前的检查清单

- [ ] 任务描述里写清楚了范围和验收标准，不需要中途问你；
- [ ] 开始前已 `git commit` 一次当前进度；
- [ ] 需要权限确认的步骤已经交代清楚，避免任务停在半路等你；
- [ ] 如果远程环境按连线时长计费，确认剩余时长够用。

## 本地电脑 vs 远程电脑

| 场景 | 本地电脑 | 远程电脑 |
|-----|---------|---------|
| 合上笔记本 | 任务停止 | 远程桌面保持在后台 |
| 换一台设备接着看 | 不行 | 任意浏览器打开同一个桌面 |
| 环境 | 每台电脑各配各的 | 同一套工具、同一个账号 |
| 延迟 | 零延迟 | 画面有网络延迟 |

---

延伸阅读：[长时间任务不中断（原文）](https://m.mingfeng-mall.xyz/guide/changshijian-renwu.html?utm_source=gh_own_rd) · [手机查看 AI 任务进度](https://m.mingfeng-mall.xyz/guide/rd-shouji-kan-jindu.html?utm_source=gh_own_rd)

[← 返回目录](../README.md)
