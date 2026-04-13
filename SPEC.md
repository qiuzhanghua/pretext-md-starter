# Markdown Chat 应用规格说明书

## 1. 项目概述

- **项目名称**: pretext-md-starter
- **项目类型**: VueJS + Vite Web 应用
- **核心功能**: Markdown 实时预览界面，右侧输入框内容实时投射到左侧显示，Ctrl+Enter 发送消息到历史记录
- **目标用户**: 需要测试/预览Markdown渲染效果的开发者

## 2. UI/UX 规格

### 2.1 布局结构

```
┌─────────────────────────────────────────────────────────────┐
│                         Header                              │
├─────────────────────────────┬───────────────────────────────┤
│                             │     Remote Input Area         │
│     Chat Output Area        │  ┌─────────────────────────┐  │
│     (Left Panel)            │  │  Remote Markdown Input  │  │
│                             │  └─────────────────────────┘  │
│                             ├───────────────────────────────┤
│                             │     Local Input Area          │
│                             │  ┌─────────────────────────┐  │
│                             │  │  Local Markdown Input   │  │
│                             │  └─────────────────────────┘  │
└─────────────────────────────┴───────────────────────────────┘
```

- **整体布局**: 左右分栏布局，左侧60%，右侧40%
- **Header**: 固定顶部，高度48px，深色背景
- **左栏**: 聊天消息展示区域，显示历史消息和实时预览
- **右栏**: 垂直排列两个输入区（无按钮）

### 2.2 视觉规格

**配色方案**:
- Primary: `#1a1a2e` (深蓝黑)
- Secondary: `#16213e` (深蓝)
- Accent: `#0f3460` (中蓝)
- Remote Message BG: `#2d4a6f` (蓝色气泡)
- Local Message BG: `#4a6fa5` (浅蓝气泡)
- Text: `#e8e8e8`
- Border: `#3a3a5a`

**字体**:
- 标题: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif, 16px
- 正文: "SF Mono", ui-monospace, Menlo, Monaco, monospace, 14px
- 行高: 1.6

**间距**:
- 内边距: 16px
- 元素间距: 12px
- 气泡内边距: 12px 16px
- 圆角: 12px (气泡), 8px (输入框)

**动效**:
- 消息出现: fadeIn + slideUp, 300ms ease-out
- 输入框聚焦: 边框颜色过渡 200ms

**消息状态区分**:
- 预览消息: 半透明 (opacity 0.7)，虚线边框，无复制按钮
- 已发送消息: 实心气泡，有复制按钮

## 3. 功能规格

### 3.1 核心功能

1. **Markdown 渲染**
   - 使用 `marked` 库解析 Markdown（与 @chenglou/pretext demo 相同）
   - 支持基础语法: 标题、列表、粗体、斜体、代码块、链接、图片、引用、删除线

2. **实时预览**
   - 右侧输入时，左侧实时显示渲染后的预览
   - 预览消息与历史消息混合显示

3. **发送消息 (Ctrl+Enter)**
   - Ctrl+Enter 将输入框内容发送到左侧历史记录
   - 发送后清空输入框
   - Placeholder 提示: "输入... Markdown... (Ctrl+Enter 发送)"

4. **复制功能**
   - 已发送消息的气泡右上角有复制图标
   - 点击复制该消息的 Markdown 源码
   - 显示"已复制"反馈，2秒后恢复

### 3.2 用户交互流程

1. 用户在"远程输入框"输入 Markdown → 左侧实时预览（蓝色气泡，虚线边框）
2. 按 Ctrl+Enter → 消息进入历史记录，输入框被清空
3. 用户在"本地输入框"输入 Markdown → 左侧实时预览（浅蓝色气泡，虚线边框）
4. 按 Ctrl+Enter → 消息进入历史记录，输入框被清空
5. 点击历史消息右上角复制图标可复制源码

### 3.3 数据结构

```typescript
interface Message {
  id: string;
  type: 'remote' | 'local';
  content: string;
  timestamp: number;  // 0 表示预览消息
}
```

### 3.4 边界条件

- 空消息不允许发送
- 输入框最大长度: 10000 字符

## 4. 技术栈

- **框架**: Vue 3 (Composition API)
- **构建工具**: Vite
- **Markdown解析**: marked (与 @chenglou/pretext demo 相同的解析器)
- **样式**: 原生CSS (不引入UI库)

**注意**: @chenglou/pretext 是底层文本测量/布局引擎，非直接Markdown渲染器。本应用使用 marked 解析 Markdown（与 pretext demo 相同），渲染到 DOM 元素。

## 5. 验收标准

1. ✅ 页面加载后显示左右分栏布局
2. ✅ 右侧输入时左侧实时显示预览（半透明 + 虚线边框）
3. ✅ 远程消息以蓝色气泡显示
4. ✅ 本地消息以浅蓝色气泡显示
5. ✅ Ctrl+Enter 发送消息到历史记录并清空输入框
6. ✅ 已发送消息显示复制按钮，预览消息不显示
7. ✅ 点击复制图标后内容被复制到剪贴板并显示反馈
8. ✅ 页面无JavaScript错误
9. ✅ Markdown渲染效果正常（标题、粗体、列表、代码块等）
