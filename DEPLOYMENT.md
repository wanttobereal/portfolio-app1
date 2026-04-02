# 嵌入式技术作品集部署指南

## 📦 项目结构

```
portfolio-app/
├── frontend/              # React 前端
│   ├── dist/             # 构建输出
│   ├── src/
│   └── package.json
└── backend/              # FastAPI 后端
    ├── api/
    ├── database/
    ├── models/
    ├── main.py
    └── requirements.txt
```

## 🚀 部署步骤

### 1. 前端部署 (Vercel/Netlify)

#### 方式一：Vercel
```bash
# 安装 Vercel CLI
npm i -g vercel

# 在 frontend 目录下
cd frontend
npm run build
vercel --prod
```

#### 方式二：Netlify
```bash
# 构建项目
cd frontend
npm run build

# 拖拽 dist 文件夹到 Netlify
```

### 2. 后端部署

#### 方式一：Railway/Render (推荐)
```bash
# 安装 Railway CLI
npm i -g @railway/cli

# 登录并部署
railway login
railway init
railway up
```

#### 方式二：PythonAnywhere
```bash
# 1. 上传代码到 PythonAnywhere
# 2. 安装依赖
pip install -r requirements.txt

# 3. 配置 WSGI 应用
# 4. 设置环境变量
# 5. 启动应用
```

#### 方式三：本地部署
```bash
# 安装依赖
pip install -r backend/requirements.txt

# 启动后端
cd backend
python main.py
```

## 🔧 环境变量配置

### 后端环境变量
```env
DATABASE_URL=sqlite:///./embedded_portfolio.db
CORS_ORIGINS=http://localhost:5173,http://your-frontend-domain.com
```

### 前端环境变量
```env
VITE_API_URL=https://your-backend-domain.com
```

## 📊 API 端点

### 项目相关
- `GET /api/projects/` - 获取所有项目
- `GET /api/projects/{id}` - 获取单个项目
- `GET /api/projects/category/{category}` - 按分类获取项目

### 互动功能
- `POST /api/projects/{id}/comments` - 添加评论
- `GET /api/projects/{id}/comments` - 获取评论
- `POST /api/projects/{id}/like` - 点赞
- `GET /api/projects/{id}/likes` - 获取点赞数

### 其他
- `GET /docs` - API 文档 (Swagger UI)
- `GET /health` - 健康检查

## 🎨 前端特性

### 二次元风格
- ✅ 粉紫渐变配色
- ✅ 动态粒子背景
- ✅ 动漫人物装饰
- ✅ 流畅动画效果

### 交互功能
- ✅ 项目筛选动画
- ✅ 技能条加载动画
- ✅ 滚动触发动画
- ✅ 项目卡片悬停效果
- ✅ 模态框动画

### 内容展示
- ✅ 8个嵌入式项目
- ✅ 6大技能模块
- ✅ 项目链接（GitHub、视频、文档）
- ✅ 评论和点赞功能

## 🔐 安全建议

1. **后端**
   - 使用 HTTPS
   - 配置 CORS 白名单
   - 实现用户认证
   - 限制 API 请求频率

2. **数据库**
   - 定期备份
   - 使用强密码
   - 加密敏感数据

## 📈 性能优化

### 前端
- 图片懒加载
- 代码分割
- CDN 加速
- Gzip 压缩

### 后端
- 数据库索引
- 缓存机制
- 异步处理
- 连接池

## 🐛 调试

### 前端调试
```bash
# 开发模式
npm run dev

# 构建检查
npm run build
npm run preview
```

### 后端调试
```bash
# 启动开发服务器
cd backend
uvicorn main:app --reload --port 8000

# 查看日志
tail -f logs/app.log
```

## 📞 技术支持

- 前端框架：React + TypeScript + Vite
- UI 框架：Tailwind CSS + shadcn/ui
- 后端框架：FastAPI + SQLAlchemy
- 数据库：SQLite
- 部署平台：Vercel (前端) + Railway/Render (后端)

## 🎯 下一步计划

- [ ] 添加用户认证系统
- [ ] 实现项目管理后台
- [ ] 添加更多嵌入式项目
- [ ] 集成实时通知功能
- [ ] 优化 SEO 和性能
- [ ] 添加国际化支持
