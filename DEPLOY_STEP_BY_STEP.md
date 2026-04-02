# 🚀 嵌入式技术作品集 - 详细部署步骤

> **本指南包含每个步骤的截图说明和详细命令，确保你能够顺利完成部署**

---

## 📋 前置准备清单

在开始部署之前，请确保你已经准备好：

- [ ] GitHub 账号（如果没有，请先注册 https://github.com/signup）
- [ ] Vercel 账号（https://vercel.com/signup，建议使用 GitHub 账号登录）
- [ ] Render 账号（https://render.com/register，建议使用 GitHub 账号登录）
- [ ] 项目代码已经准备好（在 `e:/workbuddywork/portfolio-app` 目录）

**预计总时间**: 15-20 分钟

---

## 📚 目录

1. [第一步：初始化 Git 并推送到 GitHub](#第一步初始化-git-并推送到-github)
2. [第二步：部署后端到 Render](#第二步部署后端到-render)
3. [第三步：部署前端到 Vercel](#第三步部署前端到-vercel)
4. [第四步：测试和验证](#第四步测试和验证)
5. [第五步：更新项目链接](#第五步更新项目链接)

---

## 第一步：初始化 Git 并推送到 GitHub

### 1.1 检查 Git 状态

打开 PowerShell 或终端，进入项目目录：

```bash
cd e:/workbuddywork/portfolio-app
```

检查 Git 状态：

```bash
git status
```

**预期输出**:
```
On branch master
nothing to commit, working tree clean
```

如果显示 "On branch master"，说明 Git 已经初始化并提交了代码。

### 1.2 创建 GitHub 仓库

#### 步骤 1：访问 GitHub

打开浏览器，访问：https://github.com/new

#### 步骤 2：填写仓库信息

- **Repository name**: `portfolio-app`
- **Description**: 嵌入式技术作品集网站
- **Public/Private**: 选择 Public（公开）或 Private（私有）
- **⚠️ 重要**：不要勾选以下选项：
  - ❌ "Add a README file"
  - ❌ "Add .gitignore"
  - ❌ "Choose a license"

#### 步骤 3：创建仓库

点击绿色的 **"Create repository"** 按钮。

#### 步骤 4：复制仓库地址

创建后，GitHub 会显示你的仓库地址，复制 HTTPS 地址，格式如下：
```
https://github.com/你的用户名/portfolio-app.git
```

**示例**:
```
https://github.com/zhangsan/portfolio-app.git
```

### 1.3 添加远程仓库并推送

返回 PowerShell，执行以下命令（替换为你的实际仓库地址）：

```bash
# 添加远程仓库（替换为你的地址）
git remote add origin https://github.com/zhangsan/portfolio-app.git

# 验证远程仓库
git remote -v
```

**预期输出**:
```
origin  https://github.com/zhangsan/portfolio-app.git (fetch)
origin  https://github.com/zhangsan/portfolio-app.git (push)
```

### 1.4 推送代码到 GitHub

```bash
# 重命名分支为 main（Git 2.28+ 默认就是 main，可以跳过这一步）
git branch -M main

# 推送代码到 GitHub
git push -u origin main
```

**如果提示输入用户名和密码**：
- **Username**: 输入你的 GitHub 用户名
- **Password**: 输入你的 GitHub **Personal Access Token**（不是密码）

**如何获取 Personal Access Token**:
1. 访问 https://github.com/settings/tokens
2. 点击 "Generate new token" → "Generate new token (classic)"
3. 勾选 `repo` 权限
4. 点击 "Generate token"
5. 复制生成的 token（只显示一次）

**预期输出**:
```
Enumerating objects: 88, done.
Counting objects: 100% (88/88), done.
Delta compression using up to 8 threads
Compressing objects: 100% (80/80), done.
Writing objects: 100% (88/88), XXX KB | XXXX KB/s, done.
Total 88 (delta 2), reused 0 (delta 0), pack-reused 0
To https://github.com/zhangsan/portfolio-app.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin main'.
```

### 1.5 验证推送成功

刷新 GitHub 仓库页面，你应该能看到：
- ✅ 88 个文件
- ✅ 完整的项目结构
- ✅ 所有提交历史

---

## 第二步：部署后端到 Render

### 2.1 登录 Render

1. 访问 https://dashboard.render.com/login
2. 使用 **GitHub 账号登录**
3. 点击 "Authorize renderinc" 授权 Render 访问你的 GitHub 仓库

### 2.2 创建新的 Web Service

#### 步骤 1：点击创建按钮

在 Render Dashboard 页面，点击右上角的 **"New +"** 按钮，然后选择 **"Web Service"**

#### 步骤 2：连接 GitHub 仓库

1. 点击 **"Connect"** 按钮旁边的下拉框
2. 找到并选择 `portfolio-app` 仓库
3. 点击 **"Connect"** 按钮

#### 步骤 3：配置 Web Service

填写以下信息：

**基本信息**:
- **Name**: `embedded-portfolio-api`
- **Region**: 选择 `Singapore (Southeast Asia)`（亚洲地区，速度快）或 `Oregon (US West)`

**构建和运行**:
- **Runtime**: 选择 `Python 3`
- **Build Command**: `pip install -r backend/requirements.txt`
- **Start Command**: `cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT`

**完整配置示例**:
```
Name: embedded-portfolio-api
Region: Singapore (Southeast Asia)
Runtime: Python 3
Build Command: pip install -r backend/requirements.txt
Start Command: cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT
```

#### 步骤 4：配置环境变量

滚动到页面底部的 **"Advanced"** 部分，点击 **"Add Environment Variable"**

添加以下环境变量：

**变量 1**:
- **Key**: `DATABASE_URL`
- **Value**: `sqlite:///./embedded_portfolio.db`

**变量 2**:
- **Key**: `CORS_ORIGINS`
- **Value**: `https://*.vercel.app`

**完整环境变量列表**:
```
DATABASE_URL=sqlite:///./embedded_portfolio.db
CORS_ORIGINS=https://*.vercel.app
```

#### 步骤 5：选择计划

在 **"Plan"** 部分，选择 **"Free"** 计划（默认已选择）

**Free 计划说明**:
- ✅ 750 小时/月
- ✅ 自动 HTTPS
- ✅ 自动部署
- ❌ 15 分钟无访问后休眠

#### 步骤 6：创建 Web Service

点击页面底部的 **"Create Web Service"** 按钮

### 2.3 等待部署

Render 会开始自动部署你的后端，通常需要 3-5 分钟。

**部署过程**:
1. 克隆代码
2. 安装 Python 依赖
3. 运行构建命令
4. 启动应用

**查看部署日志**:
- 在部署页面，点击 "Events" 标签
- 点击 "Build in progress" 或 "Deploy in progress"
- 可以看到实时的部署日志

**成功标志**:
- 状态显示为 **"Live"**（绿色）
- 没有错误或警告
- 可以看到服务器的 URL

### 2.4 记录后端 URL

部署成功后，Render 会提供一个 URL，格式如下：
```
https://embedded-portfolio-api.onrender.com
```

**⚠️ 重要**：请记录这个 URL，后续配置前端时需要用到。

### 2.5 测试后端 API

在浏览器中访问以下 URL，测试后端是否正常工作：

#### 测试 1：健康检查

访问：
```
https://embedded-portfolio-api.onrender.com/health
```

**预期响应**:
```json
{
  "status": "healthy"
}
```

#### 测试 2：API 文档

访问：
```
https://embedded-portfolio-api.onrender.com/docs
```

**预期结果**:
- 看到 Swagger UI 界面
- 可以看到所有 API 端点
- 可以测试 API 请求

#### 测试 3：获取项目列表

访问：
```
https://embedded-portfolio-api.onrender.com/api/projects/
```

**预期响应**:
```json
[
  {
    "id": 1,
    "title": "STM32 智能家居控制器",
    "description": "...",
    ...
  }
]
```

**如果所有测试都通过**，恭喜！后端部署成功！✅

**如果遇到问题**，查看下一节的"常见问题"部分。

---

## 第三步：部署前端到 Vercel

### 3.1 登录 Vercel

1. 访问 https://vercel.com/login
2. 使用 **GitHub 账号登录**
3. 点击 "Authorize Vercel" 授权 Vercel 访问你的 GitHub 仓库

### 3.2 导入 GitHub 仓库

#### 步骤 1：添加新项目

在 Vercel Dashboard 页面，点击 **"Add New..."** 按钮，然后选择 **"Project"**

#### 步骤 2：选择仓库

1. 在 "Import Git Repository" 部分，找到 `portfolio-app` 仓库
2. 点击右侧的 **"Import"** 按钮

### 3.3 配置项目

填写以下配置信息：

**项目信息**:
- **Project Name**: `embedded-portfolio`
- **Framework Preset**: 选择 `Vite`（如果没自动识别，手动选择）

**构建设置**:
- **Root Directory**: `./`（保持默认）
- **Build Command**: `npm run build`（保持默认）
- **Output Directory**: `dist`（保持默认）

**完整配置示例**:
```
Project Name: embedded-portfolio
Framework Preset: Vite
Root Directory: ./
Build Command: npm run build
Output Directory: dist
```

### 3.4 配置环境变量

#### 步骤 1：添加环境变量

在 "Environment Variables" 部分，点击 **"New Variable"**

#### 步骤 2：填写环境变量

**变量名**: `VITE_API_URL`
**变量值**: `https://embedded-portfolio-api.onrender.com`

**⚠️ 重要**：
- 将变量值替换为你在第二步部署后端时得到的实际 URL
- 确保 URL 以 `https://` 开头
- 不要在末尾加 `/`

**示例**:
```
VITE_API_URL=https://embedded-portfolio-api.onrender.com
```

### 3.5 部署设置

在 "Environment" 部分，确保选择：
- **Environment**: `Production`（生产环境）

### 3.6 开始部署

点击页面底部的 **"Deploy"** 按钮

### 3.7 等待部署

Vercel 会开始自动部署你的前端，通常需要 1-2 分钟。

**部署过程**:
1. 克隆代码
2. 安装 npm 依赖
3. 运行构建命令
4. 上传到 CDN

**查看部署日志**:
- 在部署页面，可以看到实时的部署日志
- 如果有错误，会显示在日志中

**成功标志**:
- 状态显示为 **"Ready"**（绿色）
- 没有错误或警告
- 可以看到网站的 URL

### 3.8 记录前端 URL

部署成功后，Vercel 会提供一个 URL，格式如下：
```
https://embedded-portfolio.vercel.app
```

**⚠️ 重要**：请记录这个 URL，这是你最终要分享的网站地址。

---

## 第四步：测试和验证

### 4.1 访问前端网站

在浏览器中访问前端 URL：
```
https://embedded-portfolio.vercel.app
```

**检查项目**:
- ✅ 页面正常加载
- ✅ 二次元风格显示正常（粉紫渐变背景）
- ✅ Miku 和明日香动漫人物显示正常
- ✅ 项目列表正常显示
- ✅ 导航栏正常工作

### 4.2 测试项目筛选

点击不同的项目分类按钮，检查筛选功能是否正常：
- 全部
- 单片机开发
- 机器人
- 物联网
- 嵌入式AI
- FPGA开发
- 汽车电子

**预期结果**:
- 点击分类后，只显示对应分类的项目
- 筛选按钮有脉冲动画效果

### 4.3 测试项目详情

点击任意项目卡片，检查项目详情模态框是否正常：
- ✅ 模态框正常弹出
- ✅ 项目详细信息显示正常
- ✅ 技术标签显示正常
- ✅ 项目链接按钮显示正常
- ✅ 关闭按钮正常工作

### 4.4 测试评论功能

在项目详情模态框中，测试评论功能：

1. 滚动到评论区域
2. 输入评论内容
3. 点击"发送评论"按钮

**预期结果**:
- ✅ 评论成功添加
- ✅ 评论列表更新
- ✅ 评论数增加

### 4.5 测试点赞功能

点击项目卡片上的点赞按钮（爱心图标）。

**预期结果**:
- ✅ 点赞成功
- ✅ 点赞数增加
- ✅ 点赞按钮变色

### 4.6 测试响应式设计

测试网站在不同设备上的显示：

1. **桌面端**（1920x1080 或更大）
   - 项目网格布局正常
   - 动画效果流畅

2. **平板**（768x1024）
   - 布局自适应
   - 触摸操作正常

3. **手机**（375x667）
   - 布局自适应
   - 导航栏正常工作
   - 模态框正常显示

**测试方法**:
- 使用浏览器的开发者工具（F12）
- 切换不同的设备尺寸
- 或在真实设备上测试

### 4.7 测试前后端连接

**检查项目数据是否从后端加载**:
1. 打开浏览器开发者工具（F12）
2. 切换到 "Network" 标签
3. 刷新页面
4. 查看是否有 API 请求

**预期结果**:
- 看到 `GET /api/projects/` 请求
- 请求状态码为 200
- 响应数据包含项目列表

**如果看到 CORS 错误**:
- 检查后端 `main.py` 中的 `allow_origins`
- 确保包含前端域名
- 在 Vercel 中重新部署前端

### 4.8 检查控制台错误

打开浏览器控制台（F12），查看是否有错误：

**检查项**:
- ✅ 没有 JavaScript 错误
- ✅ 没有网络请求错误
- ✅ 没有资源加载失败

**如果有错误**:
- 记录错误信息
- 查看相关文档
- 或搜索解决方案

---

## 第五步：更新项目链接

部署成功后，需要更新项目链接为真实的链接。

### 5.1 编辑项目数据

打开 `src/App.tsx` 文件，找到 `projects` 数组。

### 5.2 更新每个项目的链接

为每个项目更新以下字段：

```typescript
{
  id: 1,
  title: "STM32 智能家居控制器",
  description: "基于 STM32F4 的智能家居控制系统",
  github_link: "https://github.com/你的用户名/你的项目1",
  video_link: "https://www.bilibili.com/video/BV1xx411c7XD",  // 或 YouTube
  docs_link: "https://你的文档网站.com/project1",
  // ... 其他字段
}
```

**字段说明**:
- `github_link`: GitHub 仓库链接（必须）
- `video_link`: 演示视频链接（可选，Bilibili 或 YouTube）
- `docs_link`: 技术文档链接（可选，可以是 README 或 API 文档）

### 5.3 提交并推送更新

```bash
# 添加修改
git add .

# 提交修改
git commit -m "Update: 更新项目链接为真实链接"

# 推送到 GitHub
git push
```

### 5.4 等待自动部署

Vercel 会检测到代码更新，自动重新部署前端。

通常需要 1-2 分钟，部署完成后，网站会自动更新。

### 5.5 验证链接更新

重新访问网站，检查：
- ✅ 点击 GitHub 按钮，能跳转到正确的仓库
- ✅ 点击视频按钮，能播放视频
- ✅ 点击文档按钮，能打开文档

---

## 🎉 恭喜！部署完成！

### 📊 部署总结

你现在拥有：

**前端网站**:
- URL: `https://embedded-portfolio.vercel.app`
- 特性: 二次元风格、8 个项目、响应式设计
- 部署平台: Vercel

**后端 API**:
- URL: `https://embedded-portfolio-api.onrender.com`
- 特性: RESTful API、评论系统、点赞功能
- 部署平台: Render

**API 文档**:
- URL: `https://embedded-portfolio-api.onrender.com/docs`
- 特性: Swagger UI、完整 API 说明

### 📱 分享你的网站

现在你可以：
1. **分享前端 URL** 给朋友、同学、招聘方
2. **添加到简历** 作为个人作品展示
3. **发布到社交媒体** (LinkedIn、GitHub、知乎等)

### 🚀 后续优化建议

1. **添加更多项目**
   - 展示更多嵌入式技能
   - 展示更多项目经验

2. **优化性能**
   - 图片压缩和懒加载
   - 代码分割
   - CDN 加速

3. **自定义域名**（可选）
   - 购买域名（如 portfolio.yourname.com）
   - 在 Vercel 和 Render 中配置

4. **添加分析**（可选）
   - 集成 Google Analytics
   - 了解访客来源和统计

5. **SEO 优化**（可选）
   - 添加 meta 标签
   - 优化页面标题
   - 添加 sitemap

---

## 🔧 常见问题

### 问题 1：推送代码到 GitHub 时认证失败

**错误信息**:
```
remote: Invalid username or password.
fatal: Authentication failed
```

**解决方案**:
GitHub 已于 2021 年停止支持密码登录，需要使用 Personal Access Token。

1. 访问 https://github.com/settings/tokens
2. 点击 "Generate new token" → "Generate new token (classic)"
3. 勾选 `repo` 权限
4. 点击 "Generate token"
5. 复制生成的 token（只显示一次）
6. 在推送时，密码输入 token 而不是 GitHub 密码

### 问题 2：Render 部署失败

**常见原因**:
1. `requirements.txt` 文件缺失或路径错误
2. `Procfile` 文件缺失或配置错误
3. Python 依赖安装失败

**解决方案**:
1. 检查文件是否存在：
   ```bash
   ls backend/requirements.txt
   ls backend/Procfile
   ```

2. 查看部署日志：
   - 在 Render Dashboard
   - 点击 "Events" 标签
   - 查看具体的错误信息

3. 重新部署：
   - 在 Render 项目页面
   - 点击 "Manual Deploy"
   - 点击 "Clear build cache & deploy"

### 问题 3：Vercel 部署失败

**常见原因**:
1. `package.json` 配置错误
2. TypeScript 编译错误
3. 依赖安装失败

**解决方案**:
1. 本地先测试构建：
   ```bash
   npm run build
   ```

2. 查看部署日志：
   - 在 Vercel Dashboard
   - 点击项目
   - 查看 "Deployments" 标签
   - 点击最近的部署查看日志

3. 重新部署：
   - 在 Vercel 项目页面
   - 点击 "Redeploy"

### 问题 4：前端访问后端时 CORS 错误

**错误信息**:
```
Access to fetch at 'https://...' from origin 'https://...' has been blocked by CORS policy
```

**解决方案**:
1. 检查后端 `main.py` 中的 CORS 配置：
   ```python
   app.add_middleware(
       CORSMiddleware,
       allow_origins=[
           "http://localhost:5173",
           "https://*.vercel.app",  # 确保包含这个
       ],
       allow_credentials=True,
       allow_methods=["*"],
       allow_headers=["*"],
   )
   ```

2. 更新后端代码后，Render 会自动重新部署

3. 如果还是报错，临时允许所有域名（仅用于调试）：
   ```python
   allow_origins=["*"]  # 注意：生产环境不建议
   ```

### 问题 5：后端休眠，首次访问很慢

**现象**:
- 第一次访问网站时，加载很慢（约 30 秒）
- 后续访问速度正常

**原因**:
Render 免费版会在 15 分钟无访问后休眠服务，首次请求需要唤醒。

**解决方案**:
1. **方案一**：升级到 Render 付费版（$7/月）
   - 完全避免休眠
   - 更好的性能

2. **方案二**：使用 Uptime Robot 保持唤醒
   - 注册 Uptime Robot（免费）
   - 添加监控 URL: `https://embedded-portfolio-api.onrender.com/health`
   - 设置每 5-10 分钟检查一次
   - 这样可以保持服务一直运行

3. **方案三**：接受现状
   - 对于个人作品集，休眠是可以接受的
   - 访问量不会很高
   - 30 秒等待时间可以接受

### 问题 6：项目无法从后端加载

**现象**:
- 前端页面正常
- 项目列表为空或显示错误

**解决方案**:
1. 检查前端环境变量：
   - 在 Vercel 项目设置中
   - 查看 `VITE_API_URL` 是否正确
   - 确保指向正确的后端 URL

2. 检查后端 API：
   - 访问 `https://embedded-portfolio-api.onrender.com/api/projects/`
   - 确保返回 JSON 数据

3. 检查浏览器控制台：
   - 打开开发者工具（F12）
   - 查看 Network 标签
   - 查看 API 请求是否成功

### 问题 7：Vercel 构建时间超限

**错误信息**:
```
Error: Build time exceeded 6000 seconds limit
```

**原因**:
Vercel 免费版每月有 6000 分钟构建时间限制。

**解决方案**:
1. 减少不必要的构建
   - 避免频繁推送小改动
   - 批量提交修改

2. 升级到 Vercel 付费版（$20/月）

3. 使用其他部署平台：
   - Netlify（也有免费额度）
   - Cloudflare Pages

### 问题 8：自定义域名配置失败

**常见问题**:
- DNS 记录配置错误
- 证书颁发失败

**解决方案**:
1. 按照 Vercel/Render 的文档仔细配置 DNS
2. 等待 DNS 传播（可能需要几分钟到几小时）
3. 查看部署日志获取详细错误信息

---

## 📞 获取帮助

如果遇到问题：

1. **查看日志**
   - Vercel 部署日志
   - Render 部署日志
   - 浏览器控制台

2. **查看文档**
   - Vercel 文档: https://vercel.com/docs
   - Render 文档: https://render.com/docs
   - FastAPI 文档: https://fastapi.tiangolo.com

3. **搜索解决方案**
   - Google 搜索错误信息
   - Stack Overflow
   - GitHub Issues

4. **咨询社区**
   - Vercel 社区: https://vercel.com/community
   - Render 社区: https://community.render.com

---

## ✅ 部署检查清单

部署完成后，请确认以下项目：

### 前端检查
- [ ] 前端网站能正常访问
- [ ] 页面加载正常
- [ ] 二次元风格显示正常
- [ ] 项目列表正常显示
- [ ] 项目筛选功能正常
- [ ] 项目详情模态框正常
- [ ] 响应式设计在不同设备上正常
- [ ] 没有控制台错误

### 后端检查
- [ ] 后端 API 能正常访问
- [ ] 健康检查返回正常
- [ ] API 文档能正常显示
- [ ] 项目列表 API 正常
- [ ] 没有部署错误

### 功能检查
- [ ] 评论功能正常
- [ ] 点赞功能正常
- [ ] 项目链接跳转正常
- [ ] 前后端连接正常
- [ ] CORS 配置正确

### 链接检查
- [ ] GitHub 链接有效
- [ ] 视频链接有效
- [ ] 文档链接有效

### 性能检查
- [ ] 页面加载速度快（< 3 秒）
- [ ] 动画流畅
- [ ] 图片加载正常

---

## 🎯 总结

恭喜你完成了整个部署流程！你现在拥有：

✅ 一个专业的嵌入式技术作品集网站
✅ 二次元风格设计
✅ 完整的前后端功能
✅ 评论和点赞系统
✅ 响应式设计
✅ 免费的在线托管
✅ 自动的 HTTPS 和 CDN

**下一步**:
- 分享你的网站链接
- 添加更多项目
- 根据反馈优化内容
- 持续更新和改进

祝你在嵌入式技术领域取得更大的成就！🚀

---

**文档版本**: 1.0
**最后更新**: 2026-04-02
**作者**: AI Assistant
