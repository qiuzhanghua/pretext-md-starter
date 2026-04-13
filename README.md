# pretext-md-starter

Markdown Chat / Markdown 聊天应用

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Overview / 概述

A Vue 3 + Vite web application for testing and previewing Markdown rendering effects.

Vue 3 + Vite 技术栈的 Web 应用，用于测试和预览 Markdown 渲染效果。

## Dual Tech Stack / 双技术栈

This project demonstrates two different Markdown parsing implementations:

本项目展示了两种不同的 Markdown 解析实现：

| Branch | Parser | Description |
|--------|--------|-------------|
| `main` | [pretext](https://www.npmjs.com/package/@chenglou/pretext) | Fast, lightweight Markdown render |
| `traditional` | [markdown-it](https://www.npmjs.com/package/markdown-it) | Rich feature set, extensible parser |

| 分支 | 解析器 | 描述 |
|------|--------|------|
| `main` | [pretext](https://www.npmjs.com/package/@chenglou/pretext) | 快速、轻量级的 Markdown 渲染器 |
| `traditional` | [markdown-it](https://www.npmjs.com/package/markdown-it) | 功能丰富、可扩展的解析器 |

## Features / 功能特点

- Real-time Markdown preview / Markdown 实时预览
- Left panel: Chat message display / 左侧：聊天消息展示
- Right panel: Dual input areas (Remote/AI and Local) / 右侧：双输入区域（远程/AI 和本地）
- Ctrl+Enter to send message / Ctrl+Enter 发送消息
- Copy to clipboard functionality / 复制到剪贴板
- Dark theme UI / 深色主题界面

## Getting Started / 开始使用

### Install dependencies / 安装依赖

```bash
npm install
```

### Run development server / 运行开发服务器

```bash
npm run dev
```

### Build for production / 构建生产版本

```bash
npm run build
```

### Preview production build / 预览生产构建

```bash
npm run preview
```

## Tech Stack / 技术栈

- **Framework**: Vue 3 (Composition API)
- **Build Tool**: Vite
- **Markdown Parser**: marked (main branch) / markdown-it (traditional branch)

## License / 许可证

MIT License - see [LICENSE](LICENSE) file for details.

MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。
