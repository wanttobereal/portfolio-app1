# 嵌入式技术作品集 - 快速部署脚本

## 🚀 快速开始

### 第一步：初始化 Git 仓库

```bash
cd e:/workbuddywork/portfolio-app

# 初始化 Git
git init
git add .
git commit -m "Initial commit: 嵌入式技术作品集"
```

### 第二步：创建 GitHub 仓库

1. 访问 [GitHub](https://github.com/new)
2. 创建新仓库：`portfolio-app`
3. 复制仓库地址，例如：`https://github.com/yourname/portfolio-app.git`

### 第三步：推送代码

```bash
# 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/yourname/portfolio-app.git

# 推送代码
git branch -M main
git push -u origin main
```

---

## 🌐 部署到 Vercel（前端）

### 方法一：通过 Vercel 网站（推荐）

1. 访问 [Vercel](https://vercel.com/login)
2. 使用 GitHub 账号登录
3. 点击 "Add New..." → "Project"
4. 选择 `portfolio-app` 仓库
5. 点击 "Import"
6. 配置如下：
   - **Project Name**: `embedded-portfolio`
   - **Framework Preset**: `Vite`
   - **Root Directory**: `./`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
7. 点击 "Environment Variables" → 添加：
   ```
   VITE_API_URL: https://embedded-portfolio-api.onrender.com
   ```
8. 点击 "Deploy"
9. 等待 1-2 分钟，部署完成！
10. 记录下你的 Vercel 域名，例如：`https://embedded-portfolio.vercel.app`

---

## 🚀 部署到 Render（后端）

### 方法一：通过 Render 网站（推荐）

1. 访问 [Render](https://dashboard.render.com/login)
2. 使用 GitHub 账号登录
3. 点击 "New+" → "Web Service"
4. 点击 "Connect" 连接 `portfolio-app` 仓库
5. 配置如下：
   - **Name**: `embedded-portfolio-api`
   - **Region**: `Singapore (Southeast Asia)` 或 `Oregon (US West)`
   - **Runtime**: `Python 3`
   - **Build Command**: `pip install -r backend/requirements.txt`
   - **Start Command**: `cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT`
6. 点击 "Advanced" → "Add Environment Variable"：
   ```
   DATABASE_URL: sqlite:///./embedded_portfolio.db
   CORS_ORIGINS: https://*.vercel.app,https://embedded-portfolio.vercel.app
   ```
7. 选择 "Free" 计划
8. 点击 "Create Web Service"
9. 等待 3-5 分钟，部署完成！
10. 记录下你的 Render 域名，例如：`https://embedded-portfolio-api.onrender.com`

---

## ✅ 部署后检查

### 1. 测试后端 API

访问以下 URL：
- 健康检查：`https://embedded-portfolio-api.onrender.com/health`
- API 文档：`https://embedded-portfolio-api.onrender.com/docs`

### 2. 测试前端

访问：`https://embedded-portfolio.vercel.app`

### 3. 更新 Vercel 环境变量

如果后端域名不同，需要更新 Vercel 的环境变量：

1. 登录 Vercel
2. 选择 `embedded-portfolio` 项目
3. 点击 "Settings" → "Environment Variables"
4. 更新 `VITE_API_URL` 为实际的后端地址
5. 点击 "Redeploy" 重新部署

---

## 🎯 总结

### 你现在拥有的：

✅ **前端网站**：`https://embedded-portfolio.vercel.app`  
✅ **后端 API**：`https://embedded-portfolio-api.onrender.com`  
✅ **API 文档**：`https://embedded-portfolio-api.onrender.com/docs`  
✅ **二次元风格**：Miku、明日香装饰  
✅ **8个嵌入式项目**：STM32、Arduino、ESP32 等  
✅ **完整功能**：评论、点赞、项目筛选  

### 下一步建议：

1. **分享网站**：将 Vercel 域名分享给朋友和招聘方
2. **更新项目链接**：将示例链接替换为实际的 GitHub、视频、文档链接
3. **添加更多项目**：持续更新你的嵌入式项目
4. **优化内容**：根据反馈改进网站内容和设计
5. **自定义域名**（可选）：购买并绑定自己的域名

---

## 📞 常见问题

### Q: 为什么第一次访问很慢？
A: Render 免费版会在 15 分钟无访问后休眠，首次请求需要约 30 秒唤醒。

### Q: 如何避免休眠？
A: 升级到 Render 付费版（$7/月）或使用 Uptime Robot 每 10 分钟访问一次。

### Q: 数据会丢失吗？
A: SQLite 在 Render 重启后会丢失数据。建议使用 PostgreSQL 或定期备份。

### Q: 如何添加更多项目？
A: 更新 `src/App.tsx` 中的 `projects` 数组，然后推送到 GitHub，Vercel 会自动重新部署。

### Q: 如何修改域名？
A: 在 Vercel 和 Render 的项目设置中添加自定义域名。

---

## 🎉 恭喜！

你的嵌入式技术作品集网站已经成功上线！🚀

现在你可以：
- 分享链接：`https://embedded-portfolio.vercel.app`
- 展示你的嵌入式技能和项目
- 吸引招聘方和合作机会

祝你好运！🌟
