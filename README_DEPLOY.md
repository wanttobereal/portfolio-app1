# 嵌入式技术作品集 🎮⚙️

一个展示嵌入式技术项目的个人作品集网站，采用二次元风格设计。

![前端](https://img.shields.io/badge/React-19.2.0-blue)
![后端](https://img.shields.io/badge/FastAPI-0.104.1-green)
![样式](https://img.shields.io/badge/Tailwind-3.4.19-38B2AC)
![状态](https://img.shields.io/badge/状态-生产环境-success)

---

## ✨ 特性

### 🎨 二次元风格设计
- ✅ 粉紫渐变配色（#ff6b9d → #c084fc）
- ✅ 动态粒子背景
- ✅ 动漫人物装饰（Miku、明日香）
- ✅ 流畅的动画效果

### 🚀 技术展示
- ✅ 8个嵌入式项目展示
- ✅ 6大技能模块可视化
- ✅ 项目链接（GitHub、视频、文档）
- ✅ 项目分类筛选功能

### 💬 互动功能
- ✅ 项目评论系统
- ✅ 点赞功能
- ✅ 项目详情模态框
- ✅ 响应式设计

---

## 🛠️ 技术栈

### 前端
- **框架**: React 19.2.0 + TypeScript 5.9.3
- **构建工具**: Vite 7.2.4
- **样式**: Tailwind CSS 3.4.19
- **UI 组件**: shadcn/ui + Radix UI
- **图标**: Lucide React 0.562.0

### 后端
- **框架**: FastAPI 0.104.1
- **数据库**: SQLite + SQLAlchemy 2.0.23
- **数据验证**: Pydantic 2.5.0
- **服务器**: Uvicorn 0.24.0

---

## 📦 快速开始

### 本地开发

```bash
# 安装前端依赖
npm install

# 启动前端开发服务器
npm run dev

# 启动后端服务器（新终端）
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

访问：
- 前端：http://localhost:5173
- 后端 API：http://localhost:8000
- API 文档：http://localhost:8000/docs

---

## 🚀 部署上线

### 快速部署指南

📄 详细部署步骤请查看：[QUICK_DEPLOY.md](./QUICK_DEPLOY.md)

### 部署到 Vercel（前端）

1. 推送代码到 GitHub
2. 访问 [Vercel](https://vercel.com/new)
3. 导入你的仓库
4. 配置环境变量：`VITE_API_URL=https://your-backend-domain.onrender.com`
5. 点击 Deploy

### 部署到 Render（后端）

1. 访问 [Render](https://dashboard.render.com/new)
2. 连接 GitHub 仓库
3. 配置：
   - Build Command: `pip install -r backend/requirements.txt`
   - Start Command: `cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT`
4. 配置环境变量
5. 点击 Create Web Service

### 部署后的 URL

- **前端**: https://embedded-portfolio.vercel.app
- **后端**: https://embedded-portfolio-api.onrender.com
- **API 文档**: https://embedded-portfolio-api.onrender.com/docs

---

## 📊 项目展示

### 嵌入式项目

1. **STM32 智能家居控制器** - 基于 STM32F4 的智能家居控制系统
2. **Arduino 机器人小车** - 自动导航机器人，集成超声波避障
3. **ESP32 物联网传感器** - 多传感器数据采集与云端同步
4. **FPGA 视频处理** - 基于 FPGA 的实时视频流处理系统
5. **STM32 智能手表** - 低功耗智能手表原型开发
6. **嵌入式 Linux 开发板** - 自研嵌入式 Linux 开发平台
7. **Raspberry Pi 无人机** - 树莓派控制的四轴飞行器
8. **CAN 总线诊断工具** - 汽车电子 CAN 总线分析仪

### 技能模块

- 单片机开发（STM32, Arduino）
- 嵌入式 Linux（Yocto, Buildroot）
- FPGA 开发（Verilog, VHDL）
- 物联网协议（MQTT, LoRaWAN）
- PCB 设计（Altium Designer）
- 机器人控制（ROS, PID）

---

## 📂 项目结构

```
portfolio-app/
├── src/                          # 前端源代码
│   ├── App.tsx                   # 主组件
│   ├── App.css                   # 样式文件
│   └── components/               # React 组件
├── backend/                      # 后端源代码
│   ├── api/                      # API 路由
│   ├── database/                 # 数据库模型
│   ├── models/                   # Pydantic 模型
│   ├── main.py                   # FastAPI 主应用
│   ├── requirements.txt          # Python 依赖
│   └── Procfile                  # Render 部署配置
├── public/                       # 静态资源
├── index.html                    # HTML 入口
├── package.json                  # 前端依赖
├── vite.config.ts                # Vite 配置
└── vercel.json                   # Vercel 配置
```

---

## 🔧 环境变量

### 前端 (.env)

```env
VITE_API_URL=http://localhost:8000
```

### 后端

```env
DATABASE_URL=sqlite:///./embedded_portfolio.db
CORS_ORIGINS=http://localhost:5173,https://*.vercel.app
```

---

## 📝 API 文档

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

- `GET /docs` - API 文档（Swagger UI）
- `GET /health` - 健康检查

---

## 🎨 设计特色

### 配色方案
- 主色：粉紫渐变 (#ff6b9d → #c084fc)
- 背景：深色玻璃拟态
- 强调色：粉色 (#ff6b9d)、紫色 (#c084fc)

### 动画效果
- 动态粒子背景
- 渐变光球动画
- 项目卡片悬停效果
- 滚动触发动画
- 技能条加载动画

### 响应式设计
- 移动端适配
- 平板适配
- 桌面端适配

---

## 📸 截图

![首页](./screenshots/home.png)
![项目展示](./screenshots/projects.png)
![技能展示](./screenshots/skills.png)

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

## 📄 许可证

MIT License

---

## 👨‍💻 作者

你的名字 - 嵌入式工程师

---

## 🙏 致谢

- React 团队
- FastAPI 团队
- shadcn/ui 社区
- 所有开源贡献者

---

## 📞 联系方式

- 邮箱：your.email@example.com
- GitHub：https://github.com/yourname
- 网站链接：https://embedded-portfolio.vercel.app

---

## 🎯 未来计划

- [ ] 添加用户认证系统
- [ ] 实现项目管理后台
- [ ] 添加更多嵌入式项目
- [ ] 集成实时通知功能
- [ ] 优化 SEO 和性能
- [ ] 添加国际化支持
- [ ] 实现项目管理 API

---

**祝你部署成功！🎉**
