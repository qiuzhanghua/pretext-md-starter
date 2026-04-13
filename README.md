# pretext-md-starter

Markdown Chat - A Vue 3 + Vite web application for testing and previewing Markdown rendering effects.

## Dual Tech Stack

This project demonstrates two different Markdown parsing implementations:

| Branch | Parser | Description |
|--------|--------|-------------|
| `main` | [marked](https://www.npmjs.com/package/marked) | Fast, lightweight Markdown parser |
| `traditional` | [markdown-it](https://www.npmjs.com/package/markdown-it) | Rich feature set, extensible parser |

## Features

- Real-time Markdown preview
- Left panel: Chat message display
- Right panel: Dual input areas (Remote/AI and Local)
- Ctrl+Enter to send message
- Copy to clipboard functionality
- Dark theme UI

## Getting Started

### Install dependencies

```bash
npm install
```

### Run development server

```bash
npm run dev
```

### Build for production

```bash
npm run build
```

## Tech Stack

- **Framework**: Vue 3 (Composition API)
- **Build Tool**: Vite
- **Markdown Parser**: marked (main branch)
