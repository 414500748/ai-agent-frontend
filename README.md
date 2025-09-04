# AI智能体前端应用

基于Vue3开发的AI智能体前端应用，包含AI恋爱大师和AI超级智能体两个应用。

## 功能特性

- 🏠 **主页**: 应用选择界面，可以切换不同的AI应用
- 💕 **AI恋爱大师**: 专业的恋爱咨询聊天应用，支持SSE实时对话
- 🤖 **AI超级智能体**: 全能AI助手，支持各种问题解答

## 技术栈

- Vue 3
- Vue Router 4
- Element Plus
- Axios
- Vite

## 项目结构

```
ai-agent-frontend/
├── src/
│   ├── views/
│   │   ├── Home.vue          # 主页
│   │   ├── LoveApp.vue       # AI恋爱大师
│   │   └── ManusApp.vue      # AI超级智能体
│   ├── App.vue               # 根组件
│   └── main.js               # 入口文件
├── package.json
├── vite.config.js
└── index.html
```

## 安装和运行

1. 安装依赖：
```bash
npm install
```

2. 启动开发服务器：
```bash
npm run dev
```

3. 构建生产版本：
```bash
npm run build
```

## 后端接口

确保后端服务运行在 `http://localhost:8123`，提供以下接口：

- `GET /api/ai/love_app/chat/sse` - AI恋爱大师SSE接口
- `GET /api/ai/manus/chat` - AI超级智能体SSE接口

## 使用说明

1. 访问主页选择要使用的AI应用
2. 在聊天界面输入消息并发送
3. 系统会通过SSE实时显示AI回复
4. 点击返回按钮可回到主页

## 特色功能

- 📱 响应式设计，支持移动端
- 🎨 现代化UI设计，渐变色彩搭配
- ⚡ SSE实时通信，流式显示对话
- 🔄 自动生成聊天室ID（恋爱大师应用）
- 💬 打字指示器，提升用户体验