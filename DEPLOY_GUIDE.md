# 嵌入式技术作品集 - 部署指南

## 📋 前置准备

1. 注册以下平台的账号（都是免费的）：
   - [Vercel](https://vercel.com/signup) - 前端部署
   - [Render](https://render.com/register) - 后端部署

2. 准备一个 Git 仓库（GitHub、GitLab 或 Bitbucket）
   - [GitHub](https://github.com/signup)
   - [GitLab](https://gitlab.com/users/sign_up)

---

## 🚀 部署步骤

### 第一步：推送代码到 Git

```bash
# 初始化 Git 仓库（如果还没有）
git init
git add .
git commit -m "Initial commit: 嵌入式技术作品集"

# 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/yourname/portfolio-app.git

# 推送代码
git branch -M main
git push -u origin main
```

### 第二步：部署后端（Render）

1. 登录 [Render](https://dashboard.render.com/)

2. 点击 "New+" → "Web Service"

3. 连接你的 Git 仓库（选择 `portfolio-app` 仓库）

4. 配置如下：
   ```
   Name: embedded-portfolio-api
   Runtime: Python 3
   Build Command: pip install -r backend/requirements.txt
   Start Command: cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT
   ```

5. 配置环境变量（点击 "Advanced" → "Add Environment Variable"）：
   ```
   DATABASE_URL: sqlite:///./embedded_portfolio.db
   CORS_ORIGINS: https://*.vercel.app,https://embedded-portfolio.vercel.app
   ```

6. 点击 "Create Web Service"，等待部署完成（约 3-5 分钟）

7. 部署完成后，复制 Render 提供的服务器 URL，例如：
   ```
   https://embedded-portfolio-api.onrender.com
   ```

8. **重要**：在 Render 的设置中，配置 "Free" 版本的自动休眠设置
   - "Build & Deploy" → "Auto-Deploy" → 选择 "Yes"
   - 避免长时间无访问后服务休眠

### 第三步：部署前端（Vercel）

1. 登录 [Vercel](https://vercel.com/dashboard)

2. 点击 "Add New..." → "Project"

3. 导入你的 Git 仓库（选择 `portfolio-app` 仓库）

4. 配置如下：
   ```
   Framework Preset: Vite
   Root Directory: ./
   Build Command: npm run build
   Output Directory: dist
   ```

5. 配置环境变量（点击 "Environment Variables"）：
   ```
   VITE_API_URL: https://embedded-portfolio-api.onrender.com
   ```

6. 点击 "Deploy"，等待部署完成（约 1-2 分钟）

7. 部署完成后，你会获得一个域名，例如：
   ```
   https://embedded-portfolio.vercel.app
   ```

### 第四步：测试部署

1. 访问前端地址：`https://embedded-portfolio.vercel.app`

2. 测试后端 API：
   - API 文档：`https://embedded-portfolio-api.onrender.com/docs`
   - 健康检查：`https://embedded-portfolio-api.onrender.com/health`

3. 验证前后端连接：
   - 打开前端网站
   - 检查项目是否正常加载
   - 测试评论和点赞功能

---

## 🔧 配置调整

### 更新 CORS 设置（后端）

需要修改 `backend/main.py` 中的 CORS 配置：

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:5173",  # 本地开发
        "https://embedded-portfolio.vercel.app",  # 生产环境
        "*"  # 临时测试用，部署成功后删除
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### 更新前端 API 地址

部署后，需要在 `src/App.tsx` 中更新 API 地址：

```typescript
// 将所有 http://localhost:8000 替换为你的后端地址
const API_BASE_URL = import.meta.env.VITE_API_URL || "https://embedded-portfolio-api.onrender.com";
```

---

## 📊 部署后的 URL

- **前端**: `https://embedded-portfolio.vercel.app`
- **后端**: `https://embedded-portfolio-api.onrender.com`
- **API 文档**: `https://embedded-portfolio-api.onrender.com/docs`

---

## 🎯 自定义域名（可选）

### 前端自定义域名

1. 在 Vercel 项目设置中，点击 "Domains"

2. 添加你的域名，例如：`portfolio.yourname.com`

3. 按照提示配置 DNS 记录

### 后端自定义域名

1. 在 Render 项目设置中，点击 "Domains"

2. 添加你的域名，例如：`api.portfolio.yourname.com`

3. 按照提示配置 DNS 记录

---

## 💰 成本说明

### 免费额度（足够个人使用）

- **Vercel（前端）**
  - ✅ 无限带宽
  - ✅ 自动 HTTPS
  - ✅ 100GB/月 流量
  - ✅ 自动部署
  - ❌ 限制：每月 6000 分钟构建时间

- **Render（后端）**
  - ✅ 免费额度：750 小时/月
  - ✅ 自动 HTTPS
  - ✅ 自动部署
  - ❌ 限制：15 分钟无访问后休眠（首次请求约需 30 秒唤醒）

### 付费升级（可选）

如果需要更高性能或避免休眠：

- **Render**: $7/月起（避免休眠）
- **Vercel**: $20/月起（更多构建时间）

---

## 🔍 常见问题

### 1. 后端休眠问题

Render 免费版会在 15 分钟无请求后休眠，首次请求需要约 30 秒唤醒。

**解决方案**：
- 使用付费版避免休眠（$7/月）
- 或使用定时任务（如 Uptime Robot）每 10 分钟访问一次

### 2. CORS 错误

如果前端访问后端时出现 CORS 错误：

1. 检查后端 `main.py` 中的 `allow_origins` 是否包含前端域名
2. 确保前端环境变量 `VITE_API_URL` 正确配置

### 3. 数据库问题

Render 免费版使用 SQLite，重启后数据会丢失。

**解决方案**：
- 使用 PostgreSQL（Render 免费版提供）
- 或定期备份数据库

### 4. 构建失败

检查以下内容：
- `package.json` 中的 scripts 是否正确
- 依赖是否全部安装
- TypeScript 配置是否正确

---

## 📝 部署检查清单

部署完成后，请检查以下项目：

- [ ] 前端能正常访问
- [ ] 后端 API 能正常访问
- [ ] API 文档（/docs）能正常显示
- [ ] 项目列表能正常加载
- [ ] 评论功能正常
- [ ] 点赞功能正常
- [ ] 所有链接（GitHub、视频、文档）正常
- [ ] 响应式设计在不同设备上正常
- [ ] HTTPS 证书正常
- [ ] CORS 配置正确

---

## 🚀 本地开发

部署完成后，本地开发命令：

```bash
# 前端
npm run dev

# 后端
cd backend
uvicorn main:app --reload --port 8000
```

---

## 📚 参考资源

- [Vercel 文档](https://vercel.com/docs)
- [Render 文档](https://render.com/docs)
- [FastAPI 部署指南](https://fastapi.tiangolo.com/deployment/)
- [React 部署最佳实践](https://react.dev/learn/deployment)

---

## 🎉 完成！

恭喜！你的嵌入式技术作品集网站已经成功上线！

现在你可以：
1. 分享你的网站链接
2. 继续添加更多项目
3. 优化用户体验
4. 添加更多功能

如有问题，随时联系我！
