# 🎨 漫剧 AI Studio

一个轻量级的桌面端漫剧创作工具，集成了 Google Imagen 2、OpenAI Sora 2 和 Vidu 三大顶尖 AI 视频生成模型。

## 功能特性

- **图像生成** (Imagen 2): 高质量漫剧背景、道具和关键帧生成
- **视频生成** (Vidu): 角色一致性视频生成，完美适配漫剧创作
- **高质量视频** (Sora 2): 4K 高清特效和场景视频生成
- **项目管理**: 组织和管理您的创作项目
- **成本追踪**: 实时监控 API 使用成本
- **安全密钥管理**: 加密存储 API 密钥

## 项目结构

```
manhua-ai-studio/
├── src/                    # 前端 React 代码
│   ├── components/         # 可复用组件
│   ├── pages/              # 页面组件
│   ├── services/           # API 服务
│   ├── utils/              # 工具函数
│   ├── App.jsx             # 主应用组件
│   ├── main.jsx            # 入口文件
│   └── index.css           # 全局样式
├── backend/                # Python FastAPI 后端
│   ├── main.py             # 主应用文件
│   ├── requirements.txt     # Python 依赖
│   └── .env.example        # 环境变量示例
├── src-tauri/              # Tauri 配置
├── index.html              # HTML 入口
├── vite.config.js          # Vite 配置
├── package.json            # Node.js 依赖
└── README.md               # 本文件
```

## 快速开始

### 前置要求

- Node.js 18+
- Python 3.8+
- pnpm (或 npm/yarn)

### 安装依赖

```bash
# 安装前端依赖
pnpm install

# 安装后端依赖
cd backend
pip install -r requirements.txt
cd ..
```

### 配置 API 密钥

1. 复制环境变量示例文件:
```bash
cp backend/.env.example backend/.env
```

2. 编辑 `backend/.env` 文件，填入您的 API 密钥:
```
GOOGLE_CLOUD_API_KEY=your-key
OPENAI_API_KEY=your-key
VIDU_API_KEY=your-key
```

### 启动开发环境

**终端 1 - 启动后端服务:**
```bash
cd backend
python main.py
```

后端将在 `http://127.0.0.1:8000` 运行

**终端 2 - 启动前端开发服务:**
```bash
pnpm dev
```

前端将在 `http://localhost:3000` 运行

### 构建桌面应用

```bash
pnpm build
```

生成的应用将在 `src-tauri/target/release/` 目录中

## API 文档

### 健康检查

```
GET /health
```

### 图像生成

```
POST /api/generate/image
Content-Type: application/json

{
  "prompt": "一个古风庭院，樱花树，月光",
  "style": "anime",
  "resolution": "512"
}
```

### 视频生成

```
POST /api/generate/video
Content-Type: application/json

{
  "prompt": "一个女孩在樱花树下跳舞",
  "model": "vidu",
  "mode": "text",
  "duration": 10
}
```

### 项目管理

```
POST /api/projects
Content-Type: application/json

{
  "name": "我的漫剧项目",
  "description": "一个关于爱情的漫剧"
}
```

## 技术栈

### 前端
- **框架**: React 18
- **构建工具**: Vite
- **桌面框架**: Tauri
- **HTTP 客户端**: Axios

### 后端
- **框架**: FastAPI
- **服务器**: Uvicorn
- **ORM**: SQLAlchemy (可选)
- **缓存**: Redis (可选)

### AI 模型
- **图像生成**: Google Imagen 2 (via Vertex AI)
- **视频生成**: OpenAI Sora 2
- **视频生成**: Vidu (生数科技)

## 成本估算

| 模型 | 功能 | 价格 |
| :--- | :--- | :--- |
| Imagen 2 | 图像生成 | 约 $0.05 - $0.17 / 张 |
| Sora 2 | 视频生成 | $0.10 - $0.50 / 秒 |
| Vidu | 视频生成 | 约 $0.05 / 秒 |

## 开发路线图

- [x] 项目初始化和基础 UI
- [x] 后端框架搭建
- [ ] Imagen 2 API 集成
- [ ] Vidu API 集成
- [ ] Sora 2 API 集成
- [ ] 数据库集成
- [ ] 用户认证
- [ ] 生成历史管理
- [ ] 高级编辑功能
- [ ] 批量生成支持

## 常见问题

### Q: 如何获取 API 密钥？

**Google Cloud**: https://cloud.google.com/docs/authentication/application-default-credentials

**OpenAI**: https://platform.openai.com/api-keys

**Vidu**: https://platform.vidu.com/

### Q: 应用支持哪些操作系统？

目前支持 Windows、macOS 和 Linux (通过 Tauri)

### Q: 可以离线使用吗？

不可以，所有 AI 功能都需要网络连接和有效的 API 密钥

## 许可证

MIT License

## 联系方式

如有问题或建议，请提交 Issue 或 Pull Request

---

**注意**: 这是一个开发版本，功能还在不断完善中。请勿在生产环境中使用。
