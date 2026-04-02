# 🚀 快速部署参考卡片

## 第一步：推送到 GitHub（2 分钟）

```bash
cd e:/workbuddywork/portfolio-app
git remote add origin https://github.com/你的用户名/portfolio-app.git
git push -u origin main
```

**访问**: https://github.com/new 创建新仓库

---

## 第二步：部署后端到 Render（5 分钟）

1. 访问 https://dashboard.render.com
2. 登录 GitHub 账号
3. 点击 "New +" → "Web Service"
4. 连接 `portfolio-app` 仓库

**配置**:
```
Name: embedded-portfolio-api
Region: Singapore
Runtime: Python 3
Build Command: pip install -r backend/requirements.txt
Start Command: cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT
```

**环境变量**:
```
DATABASE_URL=sqlite:///./embedded_portfolio.db
CORS_ORIGINS=https://*.vercel.app
```

5. 选择 "Free" 计划
6. 点击 "Create Web Service"
7. 等待 3-5 分钟

**测试**: 访问 `https://embedded-portfolio-api.onrender.com/health`

---

## 第三步：部署前端到 Vercel（3 分钟）

1. 访问 https://vercel.com/dashboard
2. 登录 GitHub 账号
3. 点击 "Add New..." → "Project"
4. 导入 `portfolio-app` 仓库

**配置**:
```
Project Name: embedded-portfolio
Framework Preset: Vite
Root Directory: ./
Build Command: npm run build
Output Directory: dist
```

**环境变量**:
```
VITE_API_URL=https://embedded-portfolio-api.onrender.com
```

5. 点击 "Deploy"
6. 等待 1-2 分钟

**测试**: 访问 `https://embedded-portfolio.vercel.app`

---

## ✅ 部署完成！

**你的网站**:
- 前端: `https://embedded-portfolio.vercel.app`
- 后端: `https://embedded-portfolio-api.onrender.com`
- API 文档: `https://embedded-portfolio-api.onrender.com/docs`

---

## 🔧 常见问题

### GitHub 推送失败
使用 Personal Access Token:
1. 访问 https://github.com/settings/tokens
2. 生成新 token，勾选 `repo` 权限
3. 推送时使用 token 作为密码

### 后端部署失败
检查文件是否存在:
- `backend/requirements.txt`
- `backend/Procfile`

### CORS 错误
更新后端 `main.py`:
```python
allow_origins=[
    "http://localhost:5173",
    "https://*.vercel.app",
    "*"  # 临时调试用
]
```

### 后端休眠（首次访问慢）
使用 Uptime Robot 每 10 分钟访问一次:
- URL: `https://embedded-portfolio-api.onrender.com/health`
- 频率: 每 5-10 分钟

---

## 📞 需要帮助？

查看详细文档: `DEPLOY_STEP_BY_STEP.md`

---

**预计总时间**: 10-15 分钟
**成本**: 完全免费
