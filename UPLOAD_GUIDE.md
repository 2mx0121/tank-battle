# 上传到 GitHub 指南

由于当前运行环境无法直接连接 GitHub API/HTTPS，仓库已在本机初始化完成，
需要你手动完成最后一步推送。

## 方案一：命令行推送（推荐）

在 **可以访问 GitHub 的网络环境** 中，打开终端并进入本目录，然后执行：

```bash
# 1. 设置你的 GitHub 身份（如果还没设置过）
git config user.name "2mx0121"
git config user.email "你的邮箱@example.com"

# 2. 添加 GitHub 远程仓库
# 注意：把 YOUR_TOKEN 换成你新的 Personal Access Token
# 之前提供的 token 建议立即在 GitHub 上删除并重新生成
git remote add origin https://YOUR_TOKEN@github.com/2mx0121/tank-battle.git

# 3. 重命名本地分支为 main（GitHub 默认分支名）
git branch -M main

# 4. 推送代码
git push -u origin main
```

推送完成后，访问：
https://github.com/2mx0121/tank-battle

## 方案二：通过 GitHub 网页上传

1. 在浏览器中打开 https://github.com/new
2. Repository name 填写 `tank-battle`
3. 选择 Public（公开）
4. 点击 Create repository
5. 在新仓库页面，点击 "uploading an existing file" 链接
6. 将本目录下的 `index.html`、`README.md`、`.gitignore` 等文件拖进去
7. 点击 Commit changes

## 安全提醒

你在聊天中提供的 Personal Access Token 已经被暴露，建议立即到
https://github.com/settings/tokens
找到该 token 并点击 Delete，然后重新生成一个新的 token 用于推送。

## 本地预览

直接双击 `index.html` 即可在浏览器中运行坦克大战游戏。
