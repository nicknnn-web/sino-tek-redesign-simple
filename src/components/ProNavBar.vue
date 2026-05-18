<template>
  <header class="nav-header" :class="{ scrolled: isScrolled }">
    <div class="nav-container">
      <!-- Logo -->
      <a href="#hero" class="nav-logo">
        <img src="/assets/img/logo/logo.png" alt="SINO-TEK 飞鹏盛元" class="logo-img" />
        <span class="logo-text-full">
          天津<span class="logo-green">飞鹏</span><span class="logo-blue">盛元</span>科技有限公司
        </span>
      </a>

      <!-- 导航链接 -->
      <nav class="nav-links">
        <a href="#about" class="nav-link" :class="{ active: activeSection === 'about' }">
          关于我们
        </a>
        <a href="#services" class="nav-link" :class="{ active: activeSection === 'services' }">
          核心业务
        </a>
        <a href="#projects" class="nav-link" :class="{ active: activeSection === 'projects' }">
          项目案例
        </a>
        <a href="#stats" class="nav-link" :class="{ active: activeSection === 'stats' }">
          技术实力
        </a>
        <a href="#news" class="nav-link" :class="{ active: activeSection === 'news' }">
          新闻动态
        </a>
      </nav>

      <!-- CTA -->
      <div class="nav-cta">
        <a href="#contact" class="btn-contact">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72 12.84 12.84 0 00.7 2.81 2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45 12.84 12.84 0 002.81.7A2 2 0 0122 16.92z"/>
          </svg>
          <span>联系我们</span>
        </a>
      </div>

      <!-- 移动端菜单按钮 -->
      <button class="nav-toggle" @click="toggleMobile" :class="{ open: mobileOpen }">
        <span class="toggle-line"></span>
        <span class="toggle-line"></span>
        <span class="toggle-line"></span>
      </button>
    </div>

    <!-- 移动端菜单 -->
    <div class="nav-mobile" :class="{ open: mobileOpen }">
      <nav class="mobile-links">
        <a href="#about" class="mobile-link" @click="closeMobile">关于我们</a>
        <a href="#services" class="mobile-link" @click="closeMobile">核心业务</a>
        <a href="#projects" class="mobile-link" @click="closeMobile">项目案例</a>
        <a href="#stats" class="mobile-link" @click="closeMobile">技术实力</a>
        <a href="#news" class="mobile-link" @click="closeMobile">新闻动态</a>
        <a href="#contact" class="mobile-link mobile-cta" @click="closeMobile">联系我们</a>
      </nav>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const activeSection = ref('')
const mobileOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50

  // 检测当前 section
  const sections = ['about', 'services', 'projects', 'stats', 'news']
  for (const id of sections) {
    const el = document.getElementById(id)
    if (el) {
      const rect = el.getBoundingClientRect()
      if (rect.top <= 100 && rect.bottom >= 100) {
        activeSection.value = id
        break
      }
    }
  }
}

const toggleMobile = () => {
  mobileOpen.value = !mobileOpen.value
}

const closeMobile = () => {
  mobileOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
  handleScroll()
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.nav-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: rgba(255, 255, 255, 0.95);
  border-bottom: 1px solid rgba(26, 43, 60, 0.06);
  transition: all 0.3s ease;
}

.nav-header.scrolled {
  background: rgba(255, 255, 255, 0.98);
  box-shadow: 0 2px 12px rgba(26, 43, 60, 0.08);
}

.nav-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 32px;
  height: 72px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* ========== Logo ========== */
.nav-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
}

.logo-img {
  height: 40px;
  width: auto;
  object-fit: contain;
}

.logo-text-full {
  font-family: 'Noto Sans SC', sans-serif;
  font-size: 15px;
  font-weight: 500;
  color: #1A2B3C;
  line-height: 1.2;
  white-space: nowrap;
}

.logo-green {
  color: #00AA55;
  font-weight: 600;
}

.logo-blue {
  color: #0066CC;
  font-weight: 600;
}

/* ========== 导航链接 ========== */
.nav-links {
  display: flex;
  align-items: center;
  gap: 32px;
}

.nav-link {
  font-family: 'Noto Sans SC', sans-serif;
  font-size: 15px;
  font-weight: 500;
  color: #5A6B7C;
  text-decoration: none;
  padding: 8px 0;
  position: relative;
  transition: color 0.3s ease;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: #0066CC;
  transition: width 0.3s ease;
}

.nav-link:hover {
  color: #0066CC;
}

.nav-link:hover::after {
  width: 100%;
}

.nav-link.active {
  color: #0066CC;
}

.nav-link.active::after {
  width: 100%;
}

/* ========== CTA ========== */
.nav-cta {
  display: flex;
  align-items: center;
}

.btn-contact {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  background: #0066CC;
  color: #FFFFFF;
  border-radius: 6px;
  font-family: 'Noto Sans SC', sans-serif;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s ease;
}

.btn-contact:hover {
  background: #0044AA;
  transform: translateY(-1px);
}

.btn-contact svg {
  width: 18px;
  height: 18px;
}

/* ========== 移动端菜单按钮 ========== */
.nav-toggle {
  display: none;
  width: 32px;
  height: 32px;
  background: transparent;
  border: none;
  cursor: pointer;
  position: relative;
}

.toggle-line {
  position: absolute;
  left: 4px;
  width: 24px;
  height: 2px;
  background: #1A2B3C;
  transition: all 0.3s ease;
}

.toggle-line:nth-child(1) { top: 8px; }
.toggle-line:nth-child(2) { top: 14px; }
.toggle-line:nth-child(3) { top: 20px; }

.nav-toggle.open .toggle-line:nth-child(1) {
  transform: rotate(45deg);
  top: 14px;
}

.nav-toggle.open .toggle-line:nth-child(2) {
  opacity: 0;
}

.nav-toggle.open .toggle-line:nth-child(3) {
  transform: rotate(-45deg);
  top: 14px;
}

/* ========== 移动端菜单 ========== */
.nav-mobile {
  display: none;
  position: absolute;
  top: 72px;
  left: 0;
  right: 0;
  background: rgba(255, 255, 255, 0.98);
  border-bottom: 1px solid rgba(26, 43, 60, 0.08);
  padding: 24px;
  opacity: 0;
  transform: translateY(-10px);
  transition: all 0.3s ease;
}

.nav-mobile.open {
  opacity: 1;
  transform: translateY(0);
}

.mobile-links {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.mobile-link {
  font-family: 'Noto Sans SC', sans-serif;
  font-size: 16px;
  font-weight: 500;
  color: #5A6B7C;
  text-decoration: none;
  padding: 12px 0;
  border-bottom: 1px solid rgba(26, 43, 60, 0.06);
  transition: color 0.3s ease;
}

.mobile-link:hover {
  color: #0066CC;
}

.mobile-cta {
  background: #0066CC;
  color: #FFFFFF;
  border-radius: 6px;
  padding: 12px 20px;
  text-align: center;
  border: none;
}

/* ========== 响应式 ========== */
@media (max-width: 1024px) {
  .nav-links {
    gap: 24px;
  }
}

@media (max-width: 768px) {
  .nav-container {
    padding: 0 24px;
  }

  .nav-links,
  .nav-cta {
    display: none;
  }

  .nav-toggle {
    display: block;
  }

  .nav-mobile {
    display: block;
  }
}
</style>