# 🎬 TikTok AI 视频创作平台 (TikTok AI Video Creator)

这是一个基于 AI 驱动的短视频全栈创作平台，旨在帮助创作者、电商卖家及品牌营销人员快速生成符合 TikTok 爆款逻辑的视频脚本、视觉预览及高清视频片段。

## 🌟 核心特性

- **🤖 对话式 AI 创作助手**: 基于 Gemini 3.1 Pro，通过多轮对话引导用户确定视频创意、目标市场和语言。
- **📸 智能商品识别**: 支持上传商品图，AI 自动识别产品特征并将其自然融入脚本中。
- **📝 结构化脚本生成**: 自动生成包含标题、分镜描述、台词/音频及每幕时长的专业脚本。
- **✍️ 脚本手动编辑器**: 支持对 AI 生成的脚本进行实时微调，确保创意精准落地。
- **🖼️ 视觉预览图生成**: 在合成视频前生成高保真首帧预览图，提前确认视觉风格。
- **🎥 高清视频合成**: 调用 Veo 3.1 模型生成 720p/1080p 高清视频片段。
- **📦 一键打包下载**: 后端支持将所有生成的视频片段自动打包为 ZIP 文件，方便后期剪辑。
- **☁️ 云端任务同步**: 基于 Firebase Firestore，所有创作进度实时保存，随时随地继续。

## 🛠️ 技术栈

- **前端**: React 19, Vite, Tailwind CSS, motion/react, Lucide React
- **后端**: Node.js, Express, tsx
- **AI 引擎**: 
  - **Gemini 3.1 Pro**: 脚本创作与对话逻辑
  - **Gemini 3.1 Flash Image**: 视觉预览图生成
  - **Veo 3.1 Fast**: 高清视频合成
- **数据库与认证**: Firebase Firestore, Firebase Authentication (Google Login)
- **工具库**: archiver (后端 ZIP 打包), node-fetch (后端资源请求)

## 🚀 快速开始

### 1. 环境变量配置
在项目根目录创建 `.env` 文件，并配置以下变量：
```env
GEMINI_API_KEY=你的_GEMINI_API_KEY
API_KEY=你的_GOOGLE_CLOUD_API_KEY (用于后端视频资源请求)
```

### 2. 安装依赖
```bash
npm install
```

### 3. 启动开发服务器
```bash
npm run dev
```
访问 `http://localhost:3000` 即可开始创作。

## 📖 使用指南

1. **登录**: 使用 Google 账号登录以启用云端存储。
2. **对话创意**: 与 AI 助手聊天，告诉它你的视频想法，或者直接上传一张商品图。
3. **确认配置**: AI 会引导你选择视频类别、目标地区和语言。
4. **生成脚本**: AI 会自动构思脚本并生成预览图。
5. **微调脚本**: 如果对 AI 生成的脚本不满意，点击右侧“修改脚本”按钮进行手动编辑。
6. **合成视频**: 点击“生成视频”，等待 1-2 分钟即可获得高清视频素材。
7. **打包下载**: 点击“下载全部片段 (ZIP)”一键获取所有视频文件。

## 📂 项目结构

- `/src/components`: UI 组件（AgentChat, TaskList 等）
- `/src/services`: AI 服务封装（脚本、图像、视频生成逻辑）
- `/src/firebase.ts`: Firebase 初始化与配置
- `/server.ts`: Express 后端服务器，处理 ZIP 打包与静态资源
- `/firestore.rules`: 数据库安全规则

## 📄 许可证
MIT License
