# 🚀 快速启动指南

## 第一步：安装依赖

### 前端依赖
```bash
cd /home/ubuntu/manhua-ai-studio
pnpm install
```

### 后端依赖
```bash
cd backend
pip3 install -r requirements.txt
cd ..
```

## 第二步：配置 API 密钥

1. 复制环境变量文件：
```bash
cp backend/.env.example backend/.env
```

2. 编辑 `backend/.env` 文件（可选，开发时可以跳过）：
```bash
nano backend/.env
```

## 第三步：启动应用

### 方式 1：开发模式（推荐）

**终端 1 - 启动后端：**
```bash
cd /home/ubuntu/manhua-ai-studio/backend
python3 main.py
```

输出应该显示：
```
INFO:     Uvicorn running on http://127.0.0.1:8000
```

**终端 2 - 启动前端开发服务器：**
```bash
cd /home/ubuntu/manhua-ai-studio
pnpm dev
```

输出应该显示：
```
VITE v5.x.x  ready in xxx ms

➜  Local:   http://localhost:3000/
```

然后打开浏览器访问 `http://localhost:3000`

### 方式 2：构建桌面应用

```bash
cd /home/ubuntu/manhua-ai-studio
pnpm build
```

应用将被打包到 `src-tauri/target/release/` 目录

## 项目目录结构

```
manhua-ai-studio/
├── src/                           # 前端 React 代码
│   ├── components/
│   │   ├── Sidebar.jsx           # 侧边栏导航
│   │   └── Sidebar.css
│   ├── pages/
│   │   ├── Dashboard.jsx         # 仪表板
│   │   ├── ImageGenerator.jsx    # 图像生成页面
│   │   ├── VideoGenerator.jsx    # 视频生成页面
│   │   ├── ProjectManager.jsx    # 项目管理页面
│   │   ├── Settings.jsx          # 设置页面
│   │   └── *.css                 # 页面样式
│   ├── App.jsx                   # 主应用组件
│   ├── main.jsx                  # 入口文件
│   └── index.css                 # 全局样式
├── backend/                       # Python 后端
│   ├── main.py                   # FastAPI 应用
│   ├── requirements.txt           # Python 依赖
│   └── .env.example              # 环境变量示例
├── src-tauri/                    # Tauri 配置
├── index.html                    # HTML 入口
├── vite.config.js                # Vite 配置
├── package.json                  # Node.js 配置
└── README.md                     # 项目文档
```

## 核心功能说明

### 1. 仪表板 (Dashboard)
- 快速开始按钮
- 今日统计信息
- 核心功能介绍
- 系统信息显示

### 2. 图像生成 (Image Generator)
- 支持文本描述生成图像
- 多种风格选择（动漫、写实、水彩、油画）
- 分辨率选择
- 实时预览

### 3. 视频生成 (Video Generator)
- 支持 Vidu 和 Sora 2 两种模型
- 多种生成模式（文本、图像、参考图）
- 时长调整
- 成本预估

### 4. 项目管理 (Project Manager)
- 创建新项目
- 项目列表展示
- 项目删除功能
- 资产管理

### 5. 设置 (Settings)
- API 密钥配置
- 月度预算设置
- 系统偏好设置
- 应用信息查看

## API 端点

| 方法 | 端点 | 说明 |
| :--- | :--- | :--- |
| GET | `/health` | 健康检查 |
| POST | `/api/generate/image` | 生成图像 |
| GET | `/api/generate/image/{task_id}` | 获取图像状态 |
| POST | `/api/generate/video` | 生成视频 |
| GET | `/api/generate/video/{task_id}` | 获取视频状态 |
| POST | `/api/projects` | 创建项目 |
| GET | `/api/projects` | 列出项目 |
| GET | `/api/usage/summary` | 获取使用统计 |

## 测试后端 API

使用 curl 测试：

```bash
# 健康检查
curl http://127.0.0.1:8000/health

# 生成图像
curl -X POST http://127.0.0.1:8000/api/generate/image \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "一个古风庭院",
    "style": "anime",
    "resolution": "512"
  }'

# 生成视频
curl -X POST http://127.0.0.1:8000/api/generate/video \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "一个女孩在樱花树下跳舞",
    "model": "vidu",
    "mode": "text",
    "duration": 10
  }'
```

## 常见问题

### Q: 启动时出现 "port already in use" 错误？

**解决方案**：改变端口号
```bash
# 后端改为 8001
python3 -m uvicorn main:app --host 127.0.0.1 --port 8001

# 前端改为 3001
pnpm vite --port 3001
```

### Q: 前端无法连接到后端？

**检查清单**：
1. 确保后端已启动 (`http://127.0.0.1:8000/health`)
2. 检查防火墙设置
3. 查看浏览器控制台是否有 CORS 错误

### Q: 如何查看详细日志？

后端日志会直接输出到终端。前端日志可以在浏览器开发者工具中查看 (F12)

## 下一步

1. **配置 API 密钥**: 在设置页面配置您的 Google Cloud、OpenAI 和 Vidu API 密钥
2. **创建项目**: 在项目管理页面创建您的第一个漫剧项目
3. **生成内容**: 使用图像和视频生成功能创建您的漫剧资产
4. **追踪成本**: 在仪表板查看成本统计

## 获取帮助

- 查看 [README.md](./README.md) 了解更多信息
- 查看后端日志排查问题
- 检查浏览器控制台查看前端错误

---

**祝您创作愉快！** 🎨✨
