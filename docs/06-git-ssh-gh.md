# 06 Git 身份、SSH 密钥与 gh CLI

在一个新的开发环境里（远程电脑、新 VPS、Codespaces），第一次用 Git 前需要配置三样东西：提交身份、推送凭据、（可选）GitHub CLI。

## 1. 提交身份

```bash
git config --global user.name  "你的名字"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
```

不想公开真实邮箱，可以用 GitHub 提供的 `ID+用户名@users.noreply.github.com`（在 GitHub 邮箱设置页查看）。

## 2. SSH 密钥

```bash
ssh-keygen -t ed25519 -C "remote-dev"   # 一路回车，或设置密码
cat ~/.ssh/id_ed25519.pub                # 复制公钥
```

到 GitHub → Settings → SSH and GPG keys → New SSH key，粘贴公钥。测试：

```bash
ssh -T git@github.com
# 出现 "Hi 用户名! You've successfully authenticated" 即成功
```

**安全建议**：

- 每个环境单独生成一把密钥，不要把本地电脑的私钥复制到远程机器；
- 不再使用某个环境时，到 GitHub 删除对应公钥；
- 私钥文件权限保持 `600`（`chmod 600 ~/.ssh/id_ed25519`）。

### SSH 22 端口连不上？

部分网络会限制 22 端口，可以改走 443：

```
# ~/.ssh/config
Host github.com
  HostName ssh.github.com
  Port 443
  User git
```

## 3. gh CLI（可选）

```bash
gh auth login        # 选 GitHub.com → SSH → 用浏览器登录
gh repo clone 用户名/仓库
gh pr create         # 在当前分支创建 PR
gh pr checkout 123   # 拉取某个 PR 到本地
```

AI 编程工具（如 Claude Code，Claude 账号需自备，限 Anthropic 支持的国家/地区使用）可以直接调用 `gh` 创建 PR、查看 CI 结果，配好之后工作流会顺很多。

## 4. 备份习惯

远程环境再稳定，也建议把代码 `git push` 到远程仓库——这是最基础、也最可靠的备份。

---

延伸阅读：[Git 身份与 SSH 密钥设置（原文）](https://m.mingfeng-mall.xyz/guide/rd-git-ssh-key.html?utm_source=gh_own_rd) · [gh CLI 工作流](https://m.mingfeng-mall.xyz/guide/rd-gh-cli-gongzuoliu.html?utm_source=gh_own_rd)

[← 返回目录](../README.md)
