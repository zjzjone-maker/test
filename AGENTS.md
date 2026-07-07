# AGENTS.md

## GitHub 远程仓库操作说明

本仓库已经初始化为 Git 项目，并绑定 GitHub 远程仓库：

```powershell
origin https://github.com/zjzjone-maker/test.git
```

默认分支：

```powershell
main
```

## 网络与代理

当前环境通过 Clash 访问 GitHub，本仓库已经配置本地代理：

```powershell
git config --local http.proxy http://127.0.0.1:7897
git config --local https.proxy http://127.0.0.1:7897
git config --local http.sslBackend openssl
```

如果后续无法访问 GitHub，先确认 Clash 正在运行，并且本地代理端口仍然是 `127.0.0.1:7897`。

## 查看远程仓库

查看当前远程地址：

```powershell
git remote -v
```

测试是否能访问 GitHub 远程仓库：

```powershell
git ls-remote origin
```

## 从 GitHub 同步到本地

修改前建议先拉取远程最新内容：

```powershell
git pull --ff-only
```

如果提示本地有未提交修改，先查看状态：

```powershell
git status --short --branch
```

## 本地修改并提交

查看当前修改：

```powershell
git status --short
```

添加需要提交的文件：

```powershell
git add <文件路径>
```

提交修改：

```powershell
git commit -m "提交说明"
```

## 推送到 GitHub

普通推送：

```powershell
git push
```

如果推送需要登录，按 Git Credential Manager 弹出的 GitHub 登录窗口完成授权。

## 撤销指定提交但保留历史

如果只想撤销某一次提交，同时保留其他提交，使用：

```powershell
git revert <提交哈希>
```

遇到冲突时：

```powershell
git status
```

手动解决冲突后：

```powershell
git add <冲突文件>
git revert --continue
```

## 回退到某次提交并改写远程历史

只有在明确要求“后面的提交都不要了”时才使用：

```powershell
git reset --hard <提交哈希>
git push --force-with-lease
```

这是破坏性操作，会让 GitHub 远程分支回到指定提交。

## 忽略文件规则

不要提交本地环境、密钥、缓存和临时文件。当前 `.gitignore` 已排除：

```text
.env
.env.*
.agents/
.codex/
node_modules/
dist/
build/
test/不应该传上去
```

提交前可以用下面命令确认文件是否被忽略：

```powershell
git check-ignore -v <文件路径>
```

## 权限请求

所有权限请求必须使用中文。
