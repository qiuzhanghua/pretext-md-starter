<script setup lang="ts">
import { ref, computed } from 'vue'
import MarkdownIt from 'markdown-it'

interface Message {
  id: string
  type: 'remote' | 'local'
  content: string
  timestamp: number
}

const remoteInput = ref('')
const localInput = ref('')
const messages = ref<Message[]>([])
const copiedId = ref<string | null>(null)

const md = new MarkdownIt({
  html: true,
  linkify: true,
  typographer: true,
  breaks: true
})

function parseMarkdown(content: string): string {
  if (!content.trim()) return ''
  return md.render(content)
}

function generateId(): string {
  return Date.now().toString(36) + Math.random().toString(36).substr(2)
}

function sendRemote() {
  if (!remoteInput.value.trim()) return
  messages.value.push({
    id: generateId(),
    type: 'remote',
    content: remoteInput.value,
    timestamp: Date.now()
  })
  remoteInput.value = ''
}

function sendLocal() {
  if (!localInput.value.trim()) return
  messages.value.push({
    id: generateId(),
    type: 'local',
    content: localInput.value,
    timestamp: Date.now()
  })
  localInput.value = ''
}

const remotePreview = computed((): Message | null => {
  if (!remoteInput.value.trim()) return null
  return {
    id: 'remote-preview',
    type: 'remote',
    content: remoteInput.value,
    timestamp: 0
  }
})

const localPreview = computed((): Message | null => {
  if (!localInput.value.trim()) return null
  return {
    id: 'local-preview',
    type: 'local',
    content: localInput.value,
    timestamp: 0
  }
})

const displayMessages = computed(() => {
  const msgs: Message[] = [...messages.value]
  if (remotePreview.value) msgs.push(remotePreview.value)
  if (localPreview.value) msgs.push(localPreview.value)
  return msgs
})

async function copyMessage(content: string, id: string) {
  try {
    await navigator.clipboard.writeText(content)
    copiedId.value = id
    setTimeout(() => {
      copiedId.value = null
    }, 2000)
  } catch (err) {
    console.error('Failed to copy:', err)
  }
}
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <h1>Markdown Chat</h1>
    </header>

    <main class="main-content">
      <section class="chat-panel">
        <div v-if="messages.length === 0 && !remotePreview && !localPreview" class="empty-state">
          <p>暂无消息</p>
          <p class="empty-hint">在右侧输入 Markdown</p>
        </div>
        <div class="messages-list">
          <div
            v-for="msg in displayMessages"
            :key="msg.id"
            class="message-wrapper"
            :class="[msg.type, { preview: msg.timestamp === 0 }]"
          >
            <div class="message-bubble">
              <div class="message-content" v-html="parseMarkdown(msg.content)"></div>
              <button
                v-if="msg.timestamp !== 0"
                class="copy-btn"
                @click="copyMessage(msg.content, msg.id)"
                :class="{ copied: copiedId === msg.id }"
              >
                {{ copiedId === msg.id ? '已复制' : '复制' }}
              </button>
            </div>
          </div>
        </div>
      </section>

      <aside class="input-panel">
        <div class="input-section">
          <label>远程 / AI 消息</label>
          <textarea
            v-model="remoteInput"
            placeholder="输入远程/AI 的 Markdown... (Ctrl+Enter 发送)"
            class="markdown-input"
            rows="6"
            @keydown.ctrl.enter="sendRemote"
          ></textarea>
        </div>

        <div class="input-section">
          <label>本地消息</label>
          <textarea
            v-model="localInput"
            placeholder="输入你的 Markdown... (Ctrl+Enter 发送)"
            class="markdown-input"
            rows="6"
            @keydown.ctrl.enter="sendLocal"
          ></textarea>
        </div>
      </aside>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: #1a1a2e;
}

.app-header {
  height: 48px;
  background: #16213e;
  display: flex;
  align-items: center;
  padding: 0 16px;
  border-bottom: 1px solid #3a3a5a;
  flex-shrink: 0;
}

.app-header h1 {
  font-size: 16px;
  font-weight: 600;
  color: #e8e8e8;
}

.main-content {
  display: flex;
  flex: 1;
  overflow: hidden;
}

.chat-panel {
  flex: 0 0 60%;
  overflow-y: auto;
  padding: 16px;
  background: #1a1a2e;
}

.empty-state {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #888;
}

.empty-hint {
  font-size: 13px;
  margin-top: 8px;
}

.messages-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.message-wrapper {
  display: flex;
  animation: fadeInUp 300ms ease-out;
}

.message-wrapper.remote {
  justify-content: flex-start;
}

.message-wrapper.local {
  justify-content: flex-end;
}

.message-wrapper.preview {
  opacity: 0.7;
}

.message-wrapper.preview .message-bubble {
  border: 1px dashed #4a6fa5;
}

.message-bubble {
  max-width: 80%;
  padding: 12px 16px;
  border-radius: 12px;
  position: relative;
  line-height: 1.6;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-size: 14px;
}

.remote .message-bubble {
  background: #2d4a6f;
  border-bottom-left-radius: 4px;
}

.local .message-bubble {
  background: #4a6fa5;
  border-bottom-right-radius: 4px;
}

.message-content {
  color: #e8e8e8;
  word-break: break-word;
}

.message-content :deep(h1),
.message-content :deep(h2),
.message-content :deep(h3),
.message-content :deep(h4),
.message-content :deep(h5),
.message-content :deep(h6) {
  margin: 0.5em 0;
  font-weight: 600;
  font-family: "Iowan Old Style", Georgia, "Times New Roman", serif;
}

.message-content :deep(h1) {
  font-size: 1.4em;
}

.message-content :deep(h2) {
  font-size: 1.2em;
}

.message-content :deep(p) {
  margin: 0.5em 0;
}

.message-content :deep(ul),
.message-content :deep(ol) {
  margin: 0.5em 0;
  padding-left: 1.5em;
}

.message-content :deep(code) {
  background: rgba(0,0,0,0.2);
  padding: 2px 6px;
  border-radius: 8px;
  font-family: "SF Mono", ui-monospace, Menlo, Monaco, monospace;
  font-size: 0.9em;
}

.message-content :deep(pre) {
  background: rgba(0,0,0,0.2);
  padding: 12px;
  border-radius: 10px;
  overflow-x: auto;
  margin: 0.5em 0;
}

.message-content :deep(pre code) {
  background: none;
  padding: 0;
}

.message-content :deep(blockquote) {
  border-left: 3px solid rgba(255,255,255,0.3);
  margin: 0.5em 0;
  padding-left: 12px;
  color: #ccc;
}

.message-content :deep(a) {
  color: #7cb3ff;
  text-decoration: underline;
  text-underline-offset: 0.14em;
}

.message-content :deep(img) {
  max-width: 100%;
  border-radius: 6px;
}

.message-content :deep(del) {
  text-decoration: line-through;
}

.copy-btn {
  position: absolute;
  top: 6px;
  right: 6px;
  background: rgba(0,0,0,0.3);
  border: none;
  color: #ccc;
  font-size: 11px;
  padding: 3px 8px;
  border-radius: 4px;
  cursor: pointer;
  opacity: 0;
  transition: opacity 200ms, transform 150ms;
}

.message-bubble:hover .copy-btn {
  opacity: 1;
}

.copy-btn:hover {
  transform: scale(1.02);
  background: rgba(0,0,0,0.5);
}

.copy-btn.copied {
  background: #2a7d4f;
  color: #fff;
}

.input-panel {
  flex: 0 0 40%;
  background: #16213e;
  border-left: 1px solid #3a3a5a;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  overflow-y: auto;
}

.input-section {
  background: #1a1a2e;
  border-radius: 8px;
  padding: 12px;
  border: 1px solid #3a3a5a;
}

.input-section label {
  display: block;
  font-size: 13px;
  color: #aaa;
  margin-bottom: 8px;
}

.markdown-input {
  width: 100%;
  background: #0f3460;
  border: 1px solid #3a3a5a;
  border-radius: 8px;
  padding: 12px;
  color: #e8e8e8;
  font-family: "SF Mono", ui-monospace, Menlo, Monaco, monospace;
  font-size: 14px;
  resize: vertical;
  transition: border-color 200ms;
}

.markdown-input:focus {
  outline: none;
  border-color: #4a6fa5;
}

.markdown-input::placeholder {
  color: #666;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
