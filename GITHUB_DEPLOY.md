# AI伯乐网 - GitHub Pages 快速部署指南

## 🎯 目标：今天上线！

预计时间：**5-10分钟**

---

## 📋 准备工作

你需要：
1. GitHub账号（免费注册）
2. 本文件夹中的所有文件

---

## 🚀 部署步骤（图文版）

### 第一步：创建GitHub账号（如已有请跳过）

1. 访问 https://github.com
2. 点击右上角 **"Sign up"**
3. 按提示完成注册

---

### 第二步：创建新仓库

1. 登录GitHub后，点击右上角 **"+"** → **"New repository"**

   ![步骤1](https://i.imgur.com/placeholder1.png)

2. 填写仓库信息：
   - **Repository name**: `aibole-web` （或你喜欢的名字）
   - **Description**: AI伯乐网 - 智能猎头招聘平台
   - **Public** ✓ （必须选Public才能用GitHub Pages）
   - **Add a README file**: 不勾选

   ![步骤2](https://i.imgur.com/placeholder2.png)

3. 点击 **"Create repository"**

---

### 第三步：上传网站文件

#### 方法A：网页拖拽上传（最简单，推荐）

1. 进入刚创建的仓库页面
2. 点击 **"uploading an existing file"**

   ![步骤3](https://i.imgur.com/placeholder3.png)

3. **解压** `aibole-github.zip` 文件
4. 选择解压后的所有文件（index.html, app.js, 所有图片）
5. 拖拽到GitHub页面上
6. 等待上传完成
7. 在底部填写提交信息：
   - **Commit changes**: 添加网站文件
8. 点击 **"Commit changes"**

   ![步骤4](https://i.imgur.com/placeholder4.png)

#### 方法B：命令行上传（熟悉Git的用户）

```bash
# 1. 解压文件
cd github-pages

# 2. 初始化Git仓库
git init

# 3. 添加所有文件
git add .

# 4. 提交
git commit -m "Initial commit"

# 5. 连接远程仓库（替换为你的用户名）
git remote add origin https://github.com/你的用户名/aibole-web.git

# 6. 推送
git push -u origin main
```

---

### 第四步：启用GitHub Pages

1. 在仓库页面，点击 **"Settings"**（顶部菜单）

   ![步骤5](https://i.imgur.com/placeholder5.png)

2. 左侧菜单找到 **"Pages"**，点击进入

   ![步骤6](https://i.imgur.com/placeholder6.png)

3. 在 **"Source"** 部分：
   - 选择 **"Deploy from a branch"**
   - Branch 选择 **"main"**
   - 文件夹选择 **"/(root)"**
   - 点击 **"Save"**

   ![步骤7](https://i.imgur.com/placeholder7.png)

4. 等待约 **1-2分钟**
5. 刷新页面，你会看到：
   - 🟢 **Your site is live at** `https://你的用户名.github.io/aibole-web`

   ![步骤8](https://i.imgur.com/placeholder8.png)

---

### 第五步：访问你的网站！

点击链接或直接在浏览器输入：
```
https://你的用户名.github.io/aibole-web
```

🎉 **恭喜！你的网站已上线！**

---

## ✅ 验证网站

打开网站后，你应该看到：

1. ✅ 顶部导航栏：AI伯乐网 Logo + 菜单
2. ✅ Hero区域："AI驱动的智能猎头平台"
3. ✅ **"共 6 个在招岗位"**
4. ✅ 6个岗位卡片（腾讯元宝、钉钉等）
5. ✅ 合作企业展示
6. ✅ 调研报告区域

---

## 🔧 后续更新

如果需要修改网站内容：

1. 修改本地文件
2. 重新打包上传
3. GitHub Pages 会自动重新部署（约1分钟）

---

## ❓ 常见问题

### Q1: 访问显示 404
**解决**：等待2-3分钟后刷新，或检查文件是否上传成功

### Q2: 图片无法显示
**解决**：检查图片文件名是否正确（区分大小写）

### Q3: 网站样式错乱
**解决**：按 `Ctrl+F5` 强制刷新浏览器缓存

### Q4: 国内访问慢
**解决**：这是GitHub的通病，如需国内快速访问，后续可迁移到：
- 腾讯云COS
- 阿里云OSS
- Vercel（全球CDN）

---

## 📞 需要帮助？

如果部署过程中遇到问题，请告诉我：
1. 你到哪一步了？
2. 遇到了什么错误？
3. 截图给我看看

---

## 🎁 附：网站功能预览

| 功能 | 状态 |
|------|------|
| 岗位列表 | ✅ 6个岗位 |
| 岗位详情弹窗 | ✅ 点击查看JD |
| 公司展示 | ✅ 3家公司 |
| 调研报告 | ✅ 预览卡片 |
| 搜索框 | ✅ 界面已做 |
| 响应式设计 | ✅ 手机/平板适配 |

---

**开始部署吧！有问题随时问我！** 🚀
