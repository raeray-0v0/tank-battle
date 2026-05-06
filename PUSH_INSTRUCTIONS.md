# 推送到 GitHub 指南

## 错误说明

由于 GitHub 认证问题，无法直接推送代码。以下是解决方法：

## 方法一：使用 GitHub CLI（推荐）

1. **安装 GitHub CLI**
   ```bash
   brew install gh
   ```

2. **登录 GitHub**
   ```bash
   gh auth login
   ```
   选择 GitHub.com，登录你的账户

3. **推送代码**
   ```bash
   git push -u origin main
   ```

## 方法二：使用 Personal Access Token

1. **创建 Personal Access Token**
   - 访问 https://github.com/settings/tokens
   - 点击 "Generate new token" → "Generate new token (classic)"
   - 选择 `repo` 权限
   - 点击 "Generate token"
   - **复制生成的 token（只会显示一次）**

2. **配置 Git**
   ```bash
   git config --global user.name "raeray-0v0"
   git config --global user.email "your-email@example.com"
   ```

3. **使用 token 推送**
   ```bash
   echo "paste-your-token-here" | git push -u origin main
   ```

## 方法三：网页上传（最简单）

1. **打开你的 GitHub 仓库**：https://github.com/raeray-0v0/tank-battle
2. **点击 "adding files"**
3. **拖拽或选择文件**：
   - index.html
   - README.md
4. **点击 "Commit changes"**

## 当前文件状态

所有文件已准备好推送：
- ✅ index.html (游戏代码)
- ✅ README.md (文档)
- ✅ GITHUB_INSTRUCTIONS.md (GitHub说明)
- ✅ PUSH_INSTRUCTIONS.md (推送说明)

## 验证仓库

你的仓库已创建：https://github.com/raeray-0v0/tank-battle