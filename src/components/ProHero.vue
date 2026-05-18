<template>
  <section id="hero" class="hero-section" ref="heroRef">
    <!-- 微妙渐变背景 -->
    <div class="hero-bg">
      <div class="gradient-orb gradient-orb-1"></div>
      <div class="gradient-orb gradient-orb-2"></div>
      <div class="gradient-orb gradient-orb-3"></div>
    </div>

    <!-- 主内容 -->
    <div class="hero-content" ref="heroContent">
      <!-- 信任背书条 -->
      <div class="trust-bar" :style="{ animationDelay: '0s' }">
        <span class="trust-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          ISO27001认证
        </span>
        <span class="trust-divider"></span>
        <span class="trust-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          CMMI3认证
        </span>
        <span class="trust-divider"></span>
        <span class="trust-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
          </svg>
          国家高新技术企业
        </span>
        <span class="trust-divider"></span>
        <span class="trust-item">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/>
          </svg>
          35+ 合作企业
        </span>
      </div>

      <!-- 价值主张 -->
      <h1 class="hero-title" :style="{ animationDelay: '0.1s' }">
        为关键行业提供<br>
        <span class="highlight">专业软件定制</span>解决方案
      </h1>

      <!-- 副标题 -->
      <p class="hero-subtitle" :style="{ animationDelay: '0.2s' }">
        20年深耕金融、司法、医疗、政务领域<br>
        从需求分析到项目部署，提供完整的软件开发生命周期服务
      </p>

      <!-- 明确 CTA -->
      <div class="hero-cta" :style="{ animationDelay: '0.3s' }">
        <a href="#contact" class="btn btn-primary">
          <span>免费咨询</span>
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M5 12h14M12 5l7 7-7 7"/>
          </svg>
        </a>
        <a href="#projects" class="btn btn-secondary">
          <span>查看案例</span>
        </a>
      </div>

      <!-- 数据展示 -->
      <div class="hero-stats" :style="{ animationDelay: '0.4s' }">
        <div class="stat-item">
          <span class="stat-number" data-target="20">0</span>
          <span class="stat-unit">年+</span>
          <span class="stat-label">行业经验</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat-item">
          <span class="stat-number" data-target="50">0</span>
          <span class="stat-unit">+</span>
          <span class="stat-label">软件著作权</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat-item">
          <span class="stat-number" data-target="100">0</span>
          <span class="stat-unit">+</span>
          <span class="stat-label">研发成果</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat-item">
          <span class="stat-number" data-target="35">0</span>
          <span class="stat-unit">+</span>
          <span class="stat-label">合作企业</span>
        </div>
      </div>

      <!-- 客户信赖 -->
      <div class="hero-clients" :style="{ animationDelay: '0.5s' }">
        <span class="clients-label">信赖我们的企业</span>
        <div class="clients-logos">
          <span class="client-tag">人民银行</span>
          <span class="client-tag">交通银行</span>
          <span class="client-tag">天津科技局</span>
          <span class="client-tag">中国汽车技术研究中心</span>
          <span class="client-tag">天津医科大学总医院</span>
        </div>
      </div>
    </div>

    <!-- 滚动提示 -->
    <div class="scroll-indicator" :style="{ animationDelay: '0.6s' }">
      <div class="scroll-line"></div>
      <span>向下滚动</span>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const heroRef = ref(null)
const heroContent = ref(null)

// 数字跳动动画
const animateNumber = (el) => {
  const target = parseInt(el.dataset.target)
  const duration = 2000
  const start = performance.now()

  const update = (currentTime) => {
    const elapsed = currentTime - start
    const progress = Math.min(elapsed / duration, 1)
    const easeOutQuart = 1 - Math.pow(1 - progress, 4)
    el.textContent = Math.floor(easeOutQuart * target)

    if (progress < 1) {
      requestAnimationFrame(update)
    } else {
      el.textContent = target
    }
  }

  requestAnimationFrame(update)
}

onMounted(() => {
  // 数字动画
  const numbers = document.querySelectorAll('.stat-number')
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        animateNumber(entry.target)
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.3 })

  numbers.forEach(num => observer.observe(num))
})
</script>

<style scoped>
.hero-section {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: linear-gradient(135deg, #F5F7FA 0%, #E8ECF1 50%, #F0F4F8 100%);
}

/* ========== 渐变背景 ========== */
.hero-bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.gradient-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  animation: float 12s ease-in-out infinite;
}

.gradient-orb-1 {
  width: 600px;
  height: 600px;
  background: rgba(0, 102, 204, 0.12);
  top: -200px;
  right: -100px;
}

.gradient-orb-2 {
  width: 500px;
  height: 500px;
  background: rgba(0, 170, 85, 0.08);
  bottom: -150px;
  left: -100px;
  animation-delay: 4s;
}

.gradient-orb-3 {
  width: 400px;
  height: 400px;
  background: rgba(51, 136, 221, 0.06);
  top: 40%;
  left: 30%;
  animation-delay: 8s;
}

@keyframes float {
  0%, 100% { transform: translateY(0) scale(1); }
  50% { transform: translateY(-40px) scale(1.05); }
}

/* ========== 主内容 ========== */
.hero-content {
  position: relative;
  z-index: 10;
  text-align: center;
  max-width: 900px;
  padding: 0 24px;
}

.hero-content > * {
  opacity: 0;
  animation: fade-in-up 0.6s ease-out forwards;
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* ========== 信任背书条 ========== */
.trust-bar {
  display: inline-flex;
  align-items: center;
  gap: 20px;
  padding: 10px 24px;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 8px;
  border: 1px solid rgba(26, 43, 60, 0.08);
  box-shadow: 0 2px 8px rgba(26, 43, 60, 0.06);
  margin-bottom: 40px;
}

.trust-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: #5A6B7C;
  font-weight: 500;
}

.trust-item svg {
  width: 16px;
  height: 16px;
  color: #00AA55;
}

.trust-divider {
  width: 1px;
  height: 18px;
  background: rgba(26, 43, 60, 0.12);
}

/* ========== 标题 ========== */
.hero-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: clamp(36px, 5vw, 64px);
  font-weight: 700;
  line-height: 1.3;
  color: #1A2B3C;
  margin-bottom: 24px;
}

.hero-title .highlight {
  color: #0066CC;
  position: relative;
}

/* ========== 副标题 ========== */
.hero-subtitle {
  font-size: 18px;
  color: #5A6B7C;
  line-height: 1.7;
  margin-bottom: 40px;
}

/* ========== CTA 按钮 ========== */
.hero-cta {
  display: flex;
  gap: 16px;
  justify-content: center;
  margin-bottom: 56px;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 14px 32px;
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 15px;
  font-weight: 600;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-decoration: none;
}

.btn-primary {
  background: linear-gradient(135deg, #0066CC, #0044AA);
  color: #FFFFFF;
  box-shadow: 0 8px 24px rgba(0, 102, 204, 0.24);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 32px rgba(0, 102, 204, 0.32);
}

.btn-primary svg {
  transition: transform 0.3s ease;
}

.btn-primary:hover svg {
  transform: translateX(4px);
}

.btn-secondary {
  background: #FFFFFF;
  color: #0066CC;
  border: 2px solid #0066CC;
}

.btn-secondary:hover {
  background: rgba(0, 102, 204, 0.08);
  transform: translateY(-2px);
}

/* ========== 数据展示 ========== */
.hero-stats {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 32px;
  margin-bottom: 48px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.stat-number {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 48px;
  font-weight: 700;
  color: #0066CC;
  line-height: 1;
}

.stat-unit {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 20px;
  font-weight: 600;
  color: #00AA55;
}

.stat-label {
  font-size: 13px;
  color: #8A9AAC;
  letter-spacing: 1px;
}

.stat-divider {
  width: 1px;
  height: 56px;
  background: linear-gradient(180deg, transparent, rgba(26, 43, 60, 0.16), transparent);
}

/* ========== 客户信赖 ========== */
.hero-clients {
  margin-top: 24px;
}

.clients-label {
  font-size: 13px;
  color: #8A9AAC;
  margin-bottom: 16px;
  display: block;
}

.clients-logos {
  display: flex;
  align-items: center;
  gap: 12px;
  justify-content: center;
}

.client-tag {
  padding: 8px 16px;
  background: rgba(255, 255, 255, 0.8);
  border: 1px solid rgba(26, 43, 60, 0.08);
  border-radius: 6px;
  font-size: 13px;
  color: #5A6B7C;
  transition: all 0.3s ease;
}

.client-tag:hover {
  border-color: #0066CC;
  color: #0066CC;
  background: rgba(0, 102, 204, 0.04);
}

/* ========== 滚动提示 ========== */
.scroll-indicator {
  position: absolute;
  bottom: 48px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  opacity: 0;
  animation: fade-in 0.6s ease-out 0.6s forwards;
}

.scroll-line {
  width: 2px;
  height: 48px;
  background: linear-gradient(180deg, #0066CC, transparent);
  animation: scroll-pulse 2s ease-in-out infinite;
}

.scroll-indicator span {
  font-size: 12px;
  color: #8A9AAC;
  letter-spacing: 1px;
}

@keyframes scroll-pulse {
  0%, 100% { opacity: 1; transform: scaleY(1); }
  50% { opacity: 0.4; transform: scaleY(0.7); }
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* ========== 响应式 ========== */
@media (max-width: 768px) {
  .hero-stats {
    flex-wrap: wrap;
    gap: 24px;
  }

  .stat-divider {
    display: none;
  }

  .hero-cta {
    flex-direction: column;
    align-items: center;
  }

  .trust-bar {
    flex-wrap: wrap;
    gap: 12px;
    padding: 12px 16px;
  }

  .trust-divider {
    display: none;
  }

  .clients-logos {
    flex-wrap: wrap;
  }

  .stat-number {
    font-size: 36px;
  }
}
</style>