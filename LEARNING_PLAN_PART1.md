# 🚀 LLM Chat Box 七天工程化学习计划 (第1-3天)

> 从0到1复现完整的 AI 聊天应用项目
>
> 适用人群：已学完 HTML/CSS/JS 基础，学过 Vue3，了解 Vite 和 Git

---

## 📅 七天学习路线概览

| 天数      | 主题                  | 核心任务                           | 学习时长 |
| --------- | --------------------- | ---------------------------------- | -------- |
| **Day 1** | 项目初始化 + 环境搭建 | 创建项目、安装依赖、理解项目结构   | 2-3h     |
| **Day 2** | 核心架构设计          | 学习 Pinia、Router、项目分层       | 3-4h     |
| **Day 3** | 首页开发              | 完成 HomePage.vue、SearchDialog    | 3-4h     |
| **Day 4** | 聊天页面 - 基础       | 完成 ChatView、消息显示、输入框    | 4-5h     |
| **Day 5** | 聊天功能 - API 集成   | 实现 API 调用、流式响应、消息处理  | 4-5h     |
| **Day 6** | 高级功能              | 主题切换、Markdown 渲染、代码高亮  | 3-4h     |
| **Day 7** | 优化 + 部署           | 性能优化、错误处理、生产构建、部署 | 2-3h     |

---

## 🎯 Day 1: 项目初始化 + 环境搭建 (2-3小时)

### 学习目标

- ✅ 理解项目的整体结构
- ✅ 搭建开发环境
- ✅ 理解 Vite 的基本概念
- ✅ 能够启动项目

### 任务分解

#### 1.1 项目初始化 (30分钟)

```bash
# 创建项目
pnpm create vite llm-chat-box --template vue
cd llm-chat-box

# 初始化 git
git init
git add .
git commit -m "initial commit"
```

#### 1.2 安装核心依赖 (30分钟)

```bash
pnpm install
pnpm dev
```

#### 1.3 项目结构规划 (30分钟)

```
src/
├── assets/              # 静态资源
│   ├── photo/          # 图标和图片
│   ├── sampels/        # 示例截图
│   └── styles/         # 全局样式
├── components/         # 可复用组件
├── stores/            # Pinia 状态管理
├── utils/             # 工具函数
├── views/             # 页面组件
├── router/            # 路由配置
├── App.vue            # 根组件
└── main.js            # 应用入口
```

#### 1.4 配置 Vite (30分钟)

**vite.config.js**:

```javascript
import { fileURLToPath, URL } from 'node:url'
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
})
```

#### 1.5 验证环境 (30分钟)

```bash
pnpm dev
# 访问 http://localhost:5173/
```

### ✅ Day 1 完成标志

- [ ] 项目能正常启动
- [ ] 理解项目目录结构
- [ ] 能修改代码并看到热更新效果

---

## 🎯 Day 2: 核心架构设计 (3-4小时)

### 学习目标

- ✅ 理解 Pinia 状态管理
- ✅ 理解 Vue Router 路由配置
- ✅ 理解组件通信方式
- ✅ 搭建项目的基础框架

### 任务分解

#### 2.1 Pinia 状态管理 (1小时)

**创建 stores/chat.js**:

```javascript
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useChatStore = defineStore(
  'llm-chat',
  () => {
    // State
    const conversations = ref([
      {
        id: '1',
        title: '日常问候',
        messages: [],
        createdAt: Date.now(),
      },
    ])
    const currentConversationId = ref('1')
    const isLoading = ref(false)

    // Getters
    const currentConversation = computed(() => {
      return conversations.value.find((conv) => conv.id === currentConversationId.value)
    })
    const currentMessages = computed(() => currentConversation.value?.messages || [])

    // Actions
    const createConversation = () => {
      const newConversation = {
        id: Date.now().toString(),
        title: '新对话',
        messages: [],
        createdAt: Date.now(),
      }
      conversations.value.unshift(newConversation)
      currentConversationId.value = newConversation.id
    }

    const switchConversation = (conversationId) => {
      currentConversationId.value = conversationId
    }

    const addMessage = (message) => {
      if (currentConversation.value) {
        currentConversation.value.messages.push({
          id: Date.now(),
          timestamp: new Date().toISOString(),
          ...message,
        })
      }
    }

    const setIsLoading = (value) => {
      isLoading.value = value
    }

    return {
      conversations,
      currentConversationId,
      currentConversation,
      currentMessages,
      isLoading,
      createConversation,
      switchConversation,
      addMessage,
      setIsLoading,
    }
  },
  {
    persist: true,
  },
)
```

#### 2.2 创建设置 Store (30分钟)

**创建 stores/setting.js**:

```javascript
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useSettingStore = defineStore(
  'llm-setting',
  () => {
    const settings = ref({
      model: 'deepseek-ai/DeepSeek-R1',
      apiKey: '',
      stream: true,
      maxTokens: 4096,
      temperature: 0.7,
      topP: 0.7,
      topK: 50,
    })

    return {
      settings,
    }
  },
  {
    persist: true,
  },
)

export const modelOptions = [
  { label: 'DeepSeek-R1', value: 'deepseek-ai/DeepSeek-R1', maxTokens: 16384 },
  { label: 'DeepSeek-V3', value: 'deepseek-ai/DeepSeek-V3', maxTokens: 4096 },
]
```

#### 2.3 Vue Router 路由配置 (1小时)

**创建 router/index.js**:

```javascript
import { createRouter, createWebHistory } from 'vue-router'
import HomePage from '@/views/HomePage.vue'
import ChatView from '@/views/ChatView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      name: 'home',
      component: HomePage,
    },
    {
      path: '/chat',
      name: 'chat',
      component: ChatView,
    },
  ],
})

export default router
```

#### 2.4 配置 main.js (30分钟)

**修改 src/main.js**:

```javascript
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import persist from 'pinia-plugin-persistedstate'

import App from './App.vue'
import router from './router'
import './assets/styles/main.scss'

const app = createApp(App)

app.use(createPinia().use(persist))
app.use(router)

app.mount('#app')
```

#### 2.5 创建根组件和全局样式 (30分钟)

**修改 src/App.vue**:

```vue
<template>
  <router-view></router-view>
</template>

<style>
/* 全局样式 */
</style>
```

**创建 src/assets/styles/main.scss**:

```scss
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: #fff;
  color: #333;
}

:root {
  --bg-color: #ffffff;
  --bg-color-secondary: #f5f5f5;
  --text-color-primary: #1a1a1a;
  --text-color-secondary: #666666;
  --border-color: #e5e7eb;
}

[data-theme='dark'] {
  --bg-color: #1a1a1a;
  --bg-color-secondary: #2d2d2d;
  --text-color-primary: #ffffff;
  --text-color-secondary: #b0b0b0;
  --border-color: #404040;
}
```

### ✅ Day 2 完成标志

- [ ] 理解 Pinia 的三个核心概念
- [ ] 能够创建和使用 Store
- [ ] 理解路由的基本配置
- [ ] 项目能正常启动，没有错误

---

## 🎯 Day 3: 首页开发 (3-4小时)

### 学习目标

- ✅ 完成首页 UI 设计
- ✅ 学习 Element Plus 组件库
- ✅ 实现搜索对话框功能
- ✅ 学习 Vue 事件处理和快捷键

### 任务分解

#### 3.1 安装 Element Plus (30分钟)

```bash
pnpm add element-plus @element-plus/icons-vue
```

**在 vite.config.js 中配置自动导入**:

```javascript
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({
      resolvers: [ElementPlusResolver()],
    }),
    Components({
      resolvers: [ElementPlusResolver()],
    }),
  ],
})
```

#### 3.2 创建首页组件 (1.5小时)

**创建 src/views/HomePage.vue**:

```vue
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Search, ChatLineRound, Document, Setting } from '@element-plus/icons-vue'
import SearchDialog from '@/components/SearchDialog.vue'

const showSearchDialog = ref(false)

const handleSearchClick = () => {
  showSearchDialog.value = true
}

const handleKeydown = (event) => {
  if ((event.metaKey || event.ctrlKey) && event.key === 'k') {
    event.preventDefault()
    showSearchDialog.value = true
  }
  if (event.key === 'Escape') {
    showSearchDialog.value = false
  }
}

onMounted(() => {
  document.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  document.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <div class="home-page">
    <header class="header">
      <div class="header-left">
        <span class="logo-text">LLM Chat</span>
      </div>
      <div class="header-right">
        <div class="search-container" @click="handleSearchClick">
          <div class="search-input">
            <el-icon class="search-icon"><Search /></el-icon>
            <input type="text" placeholder="搜索" readonly />
            <div class="shortcut-key">⌘ K</div>
          </div>
        </div>
      </div>
    </header>

    <main class="main-content">
      <div class="hero-section">
        <h1 class="title">欢迎使用 LLM Chat</h1>
        <p class="description">一个强大的 AI 聊天助手，基于大语言模型</p>

        <div class="features">
          <div class="feature-item">
            <el-icon class="feature-icon"><ChatLineRound /></el-icon>
            <h3>智能对话</h3>
            <p>自然流畅的对话体验</p>
          </div>
          <div class="feature-item">
            <el-icon class="feature-icon"><Document /></el-icon>
            <h3>文件支持</h3>
            <p>支持多种格式文件上传</p>
          </div>
          <div class="feature-item">
            <el-icon class="feature-icon"><Setting /></el-icon>
            <h3>个性化设置</h3>
            <p>可自定义的对话参数</p>
          </div>
        </div>

        <router-link to="/chat" class="start-button">
          <span>开始对话</span>
        </router-link>
      </div>
    </main>

    <Transition name="fade">
      <div v-if="showSearchDialog" class="search-dialog-overlay" @click="showSearchDialog = false">
        <div class="search-dialog-container" @click.stop>
          <SearchDialog />
        </div>
      </div>
    </Transition>
  </div>
</template>

<style lang="scss" scoped>
.home-page {
  min-height: 100vh;
  background-color: var(--bg-color);
}

.header {
  height: 64px;
  padding: 0 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--border-color);

  .logo-text {
    font-size: 20px;
    font-weight: 600;
    cursor: pointer;
  }
}

.main-content {
  padding: 80px 20px;
  max-width: 1200px;
  margin: 0 auto;

  .hero-section {
    text-align: center;

    .title {
      font-size: 48px;
      font-weight: 700;
      margin-bottom: 24px;
    }

    .description {
      font-size: 20px;
      color: var(--text-color-secondary);
      margin-bottom: 64px;
    }

    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 40px;
      margin-bottom: 64px;

      .feature-item {
        padding: 32px;
        background: var(--bg-color-secondary);
        border-radius: 12px;
        transition: transform 0.3s ease;

        &:hover {
          transform: translateY(-4px);
        }

        .feature-icon {
          font-size: 32px;
          margin-bottom: 20px;
        }

        h3 {
          font-size: 20px;
          font-weight: 600;
          margin-bottom: 12px;
        }

        p {
          font-size: 16px;
          color: var(--text-color-secondary);
        }
      }
    }

    .start-button {
      display: inline-block;
      padding: 20px 40px;
      font-size: 18px;
      font-weight: 600;
      color: #fff;
      background: #3f7af1;
      border-radius: 12px;
      text-decoration: none;
      cursor: pointer;
      transition: all 0.3s ease;

      &:hover {
        transform: translateY(-2px);
        box-shadow: 0 10px 40px rgba(63, 122, 241, 0.3);
      }
    }
  }
}

.search-dialog-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.4);
  display: flex;
  justify-content: center;
  z-index: 1000;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
```

#### 3.3 创建搜索对话框组件 (1小时)

**创建 src/components/SearchDialog.vue**:

```vue
<script setup>
import { ref, computed } from 'vue'
import { useChatStore } from '@/stores/chat'
import { useRouter } from 'vue-router'

const chatStore = useChatStore()
const router = useRouter()
const searchText = ref('')

const filteredConversations = computed(() => {
  if (!searchText.value) return chatStore.conversations
  return chatStore.conversations.filter((conv) =>
    conv.title.toLowerCase().includes(searchText.value.toLowerCase()),
  )
})

const handleSelectConversation = (conversationId) => {
  chatStore.switchConversation(conversationId)
  router.push('/chat')
}

const handleCreateNew = () => {
  chatStore.createConversation()
  router.push('/chat')
}
</script>

<template>
  <div class="search-dialog">
    <div class="search-input-wrapper">
      <el-input v-model="searchText" placeholder="搜索对话..." clearable autofocus />
    </div>

    <div class="search-results">
      <div v-if="filteredConversations.length === 0" class="empty-state">
        <p>没有找到对话</p>
        <button class="create-btn" @click="handleCreateNew">创建新对话</button>
      </div>

      <div v-else class="results-list">
        <div
          v-for="conv in filteredConversations"
          :key="conv.id"
          class="result-item"
          @click="handleSelectConversation(conv.id)"
        >
          <div class="result-title">{{ conv.title }}</div>
          <div class="result-time">{{ new Date(conv.createdAt).toLocaleDateString() }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.search-dialog {
  background: var(--bg-color);
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  max-height: 500px;
  display: flex;
  flex-direction: column;

  .search-input-wrapper {
    padding: 16px;
    border-bottom: 1px solid var(--border-color);
  }

  .search-results {
    flex: 1;
    overflow-y: auto;
    max-height: 400px;

    .empty-state {
      padding: 40px 16px;
      text-align: center;
      color: var(--text-color-secondary);

      .create-btn {
        margin-top: 16px;
        padding: 8px 16px;
        background: #3f7af1;
        color: white;
        border: none;
        border-radius: 6px;
        cursor: pointer;

        &:hover {
          background: #2d5aa8;
        }
      }
    }

    .results-list {
      .result-item {
        padding: 12px 16px;
        cursor: pointer;
        border-bottom: 1px solid var(--border-color);
        transition: background-color 0.2s;

        &:hover {
          background-color: var(--bg-color-secondary);
        }

        .result-title {
          font-weight: 500;
          margin-bottom: 4px;
        }

        .result-time {
          font-size: 12px;
          color: var(--text-color-secondary);
        }
      }
    }
  }
}
</style>
```

### ✅ Day 3 完成标志

- [ ] 首页 UI 完成
- [ ] 搜索对话框功能完成
- [ ] 快捷键功能正常
- [ ] 能正确导航到聊天页面
