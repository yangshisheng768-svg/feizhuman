# 🌐 永久部署指南

本指南将帮助您将 **漫剧 AI Studio** 永久部署到云端，实现全球访问。

## 方案概览
- **前端部署**：[Vercel](https://vercel.com/) (免费、极速)
- **后端部署**：[Render](https://render.com/) (支持 Python、免费额度)
- **代码托管**：[GitHub](https://github.com/)

---

## 第一步：准备 GitHub 仓库

1. 登录您的 [GitHub](https://github.com/) 账号。
2. 创建一个名为 `manhua-ai-studio` 的新仓库（设置为 Private 或 Public 均可）。
3. 将本项目的所有文件上传到该仓库。

---

## 第二步：部署后端 (Render)

1. 登录 [Render.com](https://render.com/)。
2. 点击 **New +** -> **Web Service**。
3. 关联您的 GitHub 仓库。
4. 在配置页面：
   - **Root Directory**: `backend`
   - **Runtime**: `Python 3`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. 在 **Environment Variables** 中添加以下变量：
   - `GOOGLE_CLOUD_API_KEY`: 您的密钥
   - `OPENAI_API_KEY`: 您的密钥
   - `VIDU_API_KEY`: 您的密钥
6. 点击 **Create Web Service**。部署完成后，您会得到一个类似 `https://manhua-ai-backend.onrender.com` 的链接。

---

## 第三步：部署前端 (Vercel)

1. 登录 [Vercel.com](https://vercel.com/)。
2. 点击 **Add New** -> **Project**。
3. 导入您的 GitHub 仓库。
4. 在 **Project Settings** 中：
   - **Framework Preset**: `Vite`
   - **Build Command**: `pnpm build` (或 `npm run build`)
   - **Output Directory**: `build`
5. **关键步骤**：修改项目根目录下的 `vercel.json` 文件，将 `destination` 中的后端链接替换为您在第二步中获得的 Render 链接。
6. 点击 **Deploy**。

---

## 第四步：配置域名 (可选)

如果您有自己的域名，可以在 Vercel 和 Render 的设置中分别绑定您的自定义域名。

---

## 常见问题

### 1. 为什么前端无法调用后端 API？
请检查 `vercel.json` 中的重写规则是否正确指向了您的 Render 后端地址。

### 2. 部署失败怎么办？
- **前端失败**：检查 `package.json` 中的 `build` 脚本是否正确。
- **后端失败**：检查 `backend/requirements.txt` 是否包含所有必要的库。

### 3. 免费额度够用吗？
对于个人使用和小型调试，Vercel 和 Render 的免费额度完全足够。如果访问量增大，可以考虑升级方案。

---

**祝您的漫剧 AI 创作平台顺利上线！** 🚀🎨
