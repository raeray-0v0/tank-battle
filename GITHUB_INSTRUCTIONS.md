# GitHub 上传说明

## 已完成的步骤：

✅ 创建了完整的坦克大战游戏 (index.html)
✅ 添加了 README 文档
✅ 初始化了 Git 仓库
✅ 提交了代码到本地仓库

## 接下来需要手动完成的步骤：

### 方法一：使用 GitHub 网页界面（推荐）

1. **登录 GitHub**
   - 访问 https://github.com
   - 登录你的账户

2. **创建新仓库**
   - 点击右上角的 "+" 号
   - 选择 "New repository"
   - 填写仓库名称：`tank-battle`
   - 描述：`HTML5坦克大战游戏`
   - 选择 Public（公开）
   - 不要勾选 "Add a README file"（我们已经有了）
   - 点击 "Create repository"

3. **上传文件**
   - 在仓库页面，点击 "uploading an existing file" 链接
   - 将 `index.html` 和 `README.md` 文件拖拽到上传区域
   - 点击 "Commit changes"

### 方法二：使用 Git 命令（需要 GitHub Personal Access Token）

如果你已经配置了 GitHub 认证，可以使用以下命令：

```bash
# 添加远程仓库（将 'your-username' 替换为你的 GitHub 用户名）
git remote add origin https://github.com/your-username/tank-battle.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

## 游戏预览

上传完成后，你可以通过以下方式访问游戏：
- 直接打开 `index.html` 文件
- 或通过 GitHub Pages 访问：`https://your-username.github.io/tank-battle/`

## 游戏特性

- 🎮 经典坦克大战玩法
- 🚀 多种敌方坦克类型
- 🏆 计分和等级系统
- 🧱 墙壁障碍物
- 🎯 完整的碰撞检测