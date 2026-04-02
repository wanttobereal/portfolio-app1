# 🎮 嵌入式技术作品集 - 二次元风格

一个充满动漫风格的嵌入式技术个人博客作品集，展示嵌入式系统开发、物联网、机器人等项目。

## ✨ 特性

### 🎨 二次元设计
- 🌸 粉紫渐变配色方案
- ✨ 动态粒子背景
- 🎭 动漫人物装饰（Miku、明日香）
- 💫 流畅的动画效果
- 🎪 游戏化 UI 设计

### 🔧 嵌入式技术展示
- 📊 8个精选嵌入式项目
- ⚡ 6大技能模块
- 🎯 项目分类筛选
- 📈 技能进度可视化

### 🚀 交互功能
- 💬 评论系统
- 👍 点赞功能
- 🔗 项目链接（GitHub、视频、文档）
- 🎬 项目详情弹窗

### 📱 响应式设计
- 📱 完美支持移动端
- 💻 桌面端优化
- 🖥️ 大屏适配

## 🛠️ 技术栈

### 前端
- **框架**: React 18 + TypeScript
- **构建工具**: Vite
- **样式**: Tailwind CSS + shadcn/ui
- **图标**: Lucide React
- **动画**: CSS Animations + Transitions

### 后端
- **框架**: FastAPI
- **数据库**: SQLite + SQLAlchemy
- **ORM**: SQLAlchemy
- **验证**: Pydantic
- **API 文档**: Swagger UI

## 📦 快速开始

### 前置要求
- Node.js 18+
- Python 3.8+
- npm 或 yarn

### 安装步骤

1. **克隆项目**
```bash
git clone <repository-url>
cd portfolio-app
```

2. **安装前端依赖**
```bash
npm install
```

3. **安装后端依赖**
```bash
pip install -r backend/requirements.txt
```

4. **启动开发服务器**

#### 方式一：使用启动脚本（Linux/Mac）
```bash
chmod +x start.sh
./start.sh
```

#### 方式二：手动启动

启动后端：
```bash
cd backend
python main.py
```

启动前端（新终端）：
```bash
npm run dev
```

5. **访问应用**
- 前端: http://localhost:5173
- 后端: http://localhost:8000
- API 文档: http://localhost:8000/docs

## 📂 项目结构

```
portfolio-app/
├── backend/                 # FastAPI 后端
│   ├── api/                # API 路由
│   ├── database/           # 数据库模型
│   ├── models/             # Pydantic 模型
│   ├── main.py             # 主应用
│   └── requirements.txt    # Python 依赖
├── src/                     # React 前端
│   ├── App.tsx            # 主组件
│   ├── App.css            # 样式文件
│   └── main.tsx           # 入口文件
├── dist/                   # 构建输出
├── start.sh               # 启动脚本
├── DEPLOYMENT.md          # 部署指南
└── README.md              # 项目文档
```

## 🎯 功能展示

### 项目展示
- STM32 智能家居控制器
- Arduino 机器人小车
- ESP32 IoT 环境监测站
- Raspberry Pi 面部识别门禁
- FPGA 高速数据采集
- CAN 总线监控系统
- LoRa 智能农业监测
- ARM Cortex-M 音频处理

### 技能模块
- 单片机开发
- 嵌入式系统
- 物联网
- 硬件设计
- FPGA 开发
- 调试与测试

## 🚀 部署

详细部署指南请查看 [DEPLOYMENT.md](./DEPLOYMENT.md)

### 快速部署
- **前端**: Vercel / Netlify
- **后端**: Railway / Render / PythonAnywhere

## 🎨 自定义

### 修改项目数据
编辑 `src/App.tsx` 中的 `embeddedProjects` 数组

### 修改配色方案
编辑 `src/App.css` 中的 CSS 变量

### 添加新的动漫人物
在 `src/App.tsx` 中添加到 `animeCharacters` 对象

## 📖 API 文档

启动后端后访问 http://localhost:8000/docs 查看 Swagger UI 文档

### 主要端点
- `GET /api/projects/` - 获取所有项目
- `GET /api/projects/{id}` - 获取单个项目
- `POST /api/projects/{id}/comments` - 添加评论
- `POST /api/projects/{id}/like` - 点赞项目

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📝 许可证

MIT License

## 👨‍💻 作者

嵌入式技术爱好者 | 动漫迷 | 开发者

## 🙏 致谢

- React 团队
- FastAPI 团队
- Tailwind CSS 团队
- shadcn/ui 团队

## 📮 联系方式

- 邮箱: your.email@example.com
- GitHub: github.com/yourname
- 技术领域: 嵌入式 / IoT / 机器人

---

Made with ❤️ and 🎮
