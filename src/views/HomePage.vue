<script setup>
import { Search, ChatLineRound, Document, Setting } from '@element-plus/icons-vue'
import { ref } from 'vue'

const showSearchDialog = ref(false)

// 处理搜索框点击
const handleSearchClick = () => {
    showSearchDialog.value = true
}

// 处理遮罩层点击
const handleOverlayClick = () => {
    showSearchDialog.value = false
}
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
                <input type="text" placeholder="搜索" readonly v-model="searchText" />
                <div class="shortcut-key">⌘ K</div>
            </div>
            </div>
            <a href="https://github.com/Solomon-He/LLM-chat" target="_blank" class="github-link">
            <img src="@/assets/photo/github.png" alt="GitHub" class="github-icon" />
            </a>
        </div>
        </header>

        <!-- 添加主体内容 -->
    <main class="main-content">
      <div class="hero-section">
        <h1 class="title">欢迎使用 LLM Chat</h1>
        <p class="description">一个强大的 AI 聊天助手，基于大语言模型，为您提供智能对话体验</p>
        <div class="features">
          <div class="feature-item">
            <el-icon class="feature-icon"><ChatLineRound /></el-icon>
            <h3>智能对话</h3>
            <p>自然流畅的对话体验，理解上下文</p>
          </div>
          <div class="feature-item">
            <el-icon class="feature-icon"><Document /></el-icon>
            <h3>文件支持</h3>
            <p>支持多种格式文件上传，增强信息输入</p>
            <p class="note">注意：由于接口限制，后台无法读取到文件内容</p>
          </div>
          <div class="feature-item">
            <el-icon class="feature-icon"><Setting /></el-icon>
            <h3>个性化设置</h3>
            <p>可自定义的对话参数，满足不同场景需求</p>
            <p class="note" style="color: #3f7af1">支持 deepseek_r1 模型</p>
          </div>
        </div>
        <router-link to="/chat" class="start-button">
          <span class="mirror-text">开始对话</span>
          <div class="liquid"></div>
        </router-link>
      </div>
    </main>

     <!-- 搜索对话框 -->
    <Transition name="fade">
      <div v-if="showSearchDialog" class="search-dialog-overlay" @click="handleOverlayClick">
            <!-- 点击对话框外部关闭对话框 -->
        <div class="search-dialog-container" @click.stop>  
        
          <SearchDialog />
        </div>
      </div>
    </Transition>
  </div>
</template>



<style lang="scss" scoped>
.home-page {
  min-height: 100%;
  background-color: var(--el-bg-color);
}

.header {
  height: 64px;
  padding: 0 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--el-border-color);
  background-color: var(--el-bg-color);

  .header-left {
    flex-shrink: 0;
    
    .logo-text {
      font-size: 20px;
      font-weight: 600;
      color: #171717;
      cursor: pointer;
      user-select: none;
      white-space: nowrap;
    }
  }

  .header-right {
    display: flex;
    align-items: center;
    gap: 16px;
    flex: 1;
    justify-content: flex-end;

    .search-container {
      width: 280px;
      
      .search-input {
        display: flex;
        align-items: center;
        width: 100%;
        height: 32px;
        padding: 0;
        border-radius: 6px;
        background-color: #f2f2f2;

        .search-icon {
          flex-shrink: 0;
          font-size: 14px;
          color: #8f8f8f;
          margin-left: 12px;
          margin-right: 8px;
        }

        input {
          flex: 1;
          width: 0;
          min-width: 0;
          border: none;
          outline: none;
          background: none;
          font-size: 13px;
          color: #000;

          &::placeholder {
            color: #666666;
          }
        }

        .shortcut-key {
          flex-shrink: 0;
          font-size: 12px;
          color: #171717;
          background-color: #fafafa;
          padding: 2px 4px;
          margin-right: 12px;
          border-radius: 4px;
          border: 1.5px solid #dfdfdf;
          line-height: 1;
        }
      }
    }

    .github-link {
      display: flex;
      align-items: center;
      height: 32px;
      flex-shrink: 0;
      text-decoration: none;
    }

    .github-icon {
      width: 22px;
      height: 22px;
      cursor: pointer;
      opacity: 1;
    }
  }
}

/* ===== 主体内容区域 =====
 * 以下被注释的是布局属性，请自己完成：
 * - padding (内边距)
 * - margin (外边距)
 * - max-width (最大宽度)
 * - display (显示方式)
 * - grid-template-columns (网格列)
 * - gap (间距)
 * - text-align (文本对齐)
 * - transform (变换)
 */

.main-content {
  /* padding: 80px 20px; */
  /* max-width: 1200px; */
  /* margin: 0 auto; */


  padding: 80px 20px;
  max-width: 1200px;
  margin: 0 auto;

  .hero-section {
    /* text-align: center; */
    text-align: center;
    .title {
      font-size: 48px;
      font-weight: 700;
      color: #1a1a1a;
      /* margin-bottom: 24px; */
      margin-bottom: 24px;
    }

    .description {
      font-size: 20px;
      color: #666;
      /* max-width: 600px; */
      max-width: 600px;
      /* margin: 0 auto 64px; */
      margin: 0 auto 64px;
      line-height: 1.5;
    }

    .features {
      /* display: grid; */
      /* grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); */
      /* gap: 40px; */
      /* margin-bottom: 64px; */
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 40px;
      margin-bottom: 64px;

      .feature-item {
        /* padding: 32px; */
        padding: 32px;
        background: #fff;
        border-radius: 12px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        transition: transform 0.3s ease;

        &:hover {
          /* transform: translateY(-4px); */
          transform: translateY(-4px);//实现 3D 效果
          box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
        }

        .feature-icon {
          font-size: 32px;
          color: var(--el-color-primary);
          /* margin-bottom: 20px; */
          margin-bottom: 20px; 
        }

        h3 {
          font-size: 20px;
          font-weight: 600;
          color: #1a1a1a;
          /*  */
          margin-bottom: 12px;
        }

        p {
          font-size: 16px;
          color: #666;
          line-height: 1.5;
        }

        .note {
          font-size: 12px;
          color: #999;
          /* margin-top: 8px; */
          margin-top: 8px;
          font-style: italic;
        }
      }
    }

    .start-button {
      /* position: relative; */
      position: relative;
      /* display: inline-block; */
      display: inline-block;
      /* padding: 20px 40px; */
      padding: 20px 40px;
      
      font-size: 18px;
      font-weight: 600;
      color: #fff;
      background: var(--el-color-primary);
      border-radius: 12px;
      text-decoration: none;
      /* overflow: hidden; */
      overflow: hidden;
      cursor: pointer;
      transition: all 0.3s ease;
      box-shadow: 0 6px 30px -10px var(--el-color-primary);

      .mirror-text {
        /* position: relative; */
        position: relative;
        /* z-index: 1; */
        z-index: 1;
        
        color: rgba(255, 255, 255, 0.9);
        font-weight: 700;
        text-transform: uppercase;
        background: linear-gradient(
          180deg,
          rgba(255, 255, 255, 1) 0%,
          rgba(255, 255, 255, 0.8) 50%,
          rgba(255, 255, 255, 0.6) 100%
        );
        background-clip: text;
        -webkit-background-clip: text;
        color: transparent;
        -webkit-text-fill-color: transparent;
        filter: drop-shadow(0 1px 1px rgba(0, 0, 0, 0.3));
      }

      &::before {
        content: '';
        /* position: absolute; */
        /* top: 0; */
        /* left: -100%; */
        /* width: 100%; */
        /* height: 100%; */
        background: linear-gradient(120deg, transparent, rgba(255, 255, 255, 0.3), transparent);
        transition: 0.5s ease;
      }

      .liquid {
        /* position: absolute; */
        /* top: -80px; */
        /* left: 0; */
        /* width: 200px; */
        /* height: 200px; */
        background: var(--el-color-primary-light-3);
        box-shadow: inset 0 0 50px rgba(0, 0, 0, 0.3);
        transition: 0.5s;

        &::before,
        &::after {
          content: '';
          /* position: absolute; */
          /* width: 200%; */
          /* height: 200%; */
          /* top: 0; */
          /* left: 50%; */
          /* transform: translate(-50%, -75%); */
          background: #fff;
        }

        &::before {
          border-radius: 45%;
          animation: animate 5s linear infinite;
        }

        &::after {
          border-radius: 40%;
          animation: animate 10s linear infinite;
        }
      }

      span {
        /* position: relative; */
        /* z-index: 1; */
        color: inherit;
      }

      &:hover {
        /* transform: translateY(-2px); */
        box-shadow: 0 10px 40px -10px var(--el-color-primary);

        &::before {
          /* left: 100%; */
          opacity: 0.8;
        }

        .liquid {
          /* top: -120px; */
          opacity: 0.9;
        }

        .mirror-text {
          background: linear-gradient(
            180deg,
            rgba(255, 255, 255, 1) 0%,
            rgba(255, 255, 255, 0.9) 50%,
            rgba(255, 255, 255, 0.7) 100%
          );
          background-clip: text;
          -webkit-background-clip: text;
          color: transparent;
          -webkit-text-fill-color: transparent;
        }
      }

      &:active {
        /* transform: scale(0.98) translateY(0); */
        transform: scale(0.98) translateY(0);
        box-shadow: 0 5px 20px -10px var(--el-color-primary);
      }
    }

    @keyframes animate {
      0% {
        /* transform: translate(-50%, -75%) rotate(0deg); */
        opacity: 1;
      }
      100% {
        /* transform: translate(-50%, -75%) rotate(360deg); */
        opacity: 1;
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

.search-dialog-container {
  margin-top: 15vh;
  width: 640px;
}

// 过渡动画
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
