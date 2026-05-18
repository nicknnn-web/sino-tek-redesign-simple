<template>
  <!-- 专业企业主题 -->
  <ProNavBar />

  <main>
    <ProHero />
    <ProAbout />
    <ProServices />
    <ProProjects />
    <ProStats />
    <ProNews />
  </main>

  <ProFooter />
</template>

<script setup>
import { onMounted } from 'vue'

// 专业企业组件
import ProNavBar from './components/ProNavBar.vue'
import ProHero from './components/ProHero.vue'
import ProAbout from './components/ProAbout.vue'
import ProServices from './components/ProServices.vue'
import ProProjects from './components/ProProjects.vue'
import ProStats from './components/ProStats.vue'
import ProNews from './components/ProNews.vue'
import ProFooter from './components/ProFooter.vue'

onMounted(() => {
  // 页面加载动画
  document.body.style.opacity = '0'
  setTimeout(() => {
    document.body.style.transition = 'opacity 0.5s ease'
    document.body.style.opacity = '1'
  }, 100)
})
</script>

<style>
/* 引入专业企业主题样式 */
@import './assets/professional.css';

/* 页面过渡动画 */
main > * {
  opacity: 0;
  animation: section-fade-in 0.6s ease-out forwards;
}

main > *:nth-child(1) { animation-delay: 0.1s; }
main > *:nth-child(2) { animation-delay: 0.2s; }
main > *:nth-child(3) { animation-delay: 0.3s; }
main > *:nth-child(4) { animation-delay: 0.4s; }
main > *:nth-child(5) { animation-delay: 0.5s; }
main > *:nth-child(6) { animation-delay: 0.6s; }

@keyframes section-fade-in {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 平滑滚动 */
html {
  scroll-behavior: smooth;
}

/* 选中文本 */
::selection {
  background: #0066CC;
  color: #FFFFFF;
}
</style>