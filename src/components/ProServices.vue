<template>
  <section id="services" class="services-section">
    <div class="container">
      <!-- 标题 -->
      <div class="section-header">
        <div class="section-label">核心业务</div>
        <h2 class="section-title">
          全方位 <span class="highlight">技术服务</span> 能力
        </h2>
        <p class="section-subtitle">
          从需求分析到项目部署，提供完整的软件开发生命周期服务
        </p>
      </div>

      <!-- 服务卡片 -->
      <div class="services-grid">
        <div class="service-card" v-for="(service, index) in services" :key="index">
          <div class="service-icon">
            <component :is="service.iconComponent" />
          </div>
          <h3 class="service-title">{{ service.title }}</h3>
          <p class="service-desc">{{ service.desc }}</p>
          <ul class="service-list">
            <li v-for="item in service.items" :key="item">{{ item }}</li>
          </ul>
          <a href="#contact" class="service-link">
            了解详情
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
          </a>
          <span class="service-index">{{ String(index + 1).padStart(2, '0') }}</span>
        </div>
      </div>

      <!-- 系统类型覆盖 -->
      <div class="coverage-section">
        <h3 class="coverage-title">系统类型覆盖范围</h3>
        <div class="coverage-grid">
          <div class="coverage-item" v-for="(cat, index) in categories" :key="index">
            <div class="coverage-icon">
              <component :is="cat.iconComponent" />
            </div>
            <h4 class="coverage-name">{{ cat.title }}</h4>
            <p class="coverage-desc">{{ cat.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { h } from 'vue'

// 图标组件
const IconGrid = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 28, height: 28 }, [
  h('rect', { x: 3, y: 3, width: 18, height: 18, rx: 2 }),
  h('path', { d: 'M9 3v18M3 9h18' })
])

const IconCloud = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 28, height: 28 }, [
  h('path', { d: 'M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10' })
])

const IconMobile = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 28, height: 28 }, [
  h('rect', { x: 5, y: 2, width: 14, height: 20, rx: 2 }),
  h('path', { d: 'M12 18h.01' })
])

const services = [
  {
    iconComponent: IconGrid,
    title: '管理系统开发',
    desc: '企业级管理系统定制开发，覆盖核心业务流程',
    items: ['ERP 企业资源规划', 'CRM 客户关系管理', 'HRM 人力资源系统', '财务管理系统']
  },
  {
    iconComponent: IconCloud,
    title: '云计算平台',
    desc: '云原生架构设计与实施，支持弹性扩展',
    items: ['IaaS 基础设施服务', 'PaaS 平台服务', 'SaaS 软件服务', '云迁移与优化']
  },
  {
    iconComponent: IconMobile,
    title: '移动端开发',
    desc: '跨平台移动应用开发，覆盖主流生态',
    items: ['iOS / Android 原生', '微信小程序', '支付宝小程序', '跨平台开发']
  }
]

const categories = [
  {
    iconComponent: IconGrid,
    title: '管理系统',
    desc: 'ERP、CRM、HRM、SCM、CMS、财务管理、项目管理、医疗信息、教育管理、资产管理、知识管理等'
  },
  {
    iconComponent: IconCloud,
    title: '云计算平台',
    desc: '基础设施即服务（IaaS）、平台即服务（PaaS）和软件即服务（SaaS）等'
  },
  {
    iconComponent: IconMobile,
    title: '移动端',
    desc: 'iOS应用、Android应用、微信小程序、支付宝小程序、百度智能小程序、字节跳动小程序、快应用等'
  }
]
</script>

<style scoped>
.services-section {
  padding: 120px 0;
  background: #F5F7FA;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 32px;
}

.section-header {
  text-align: center;
  margin-bottom: 64px;
}

.section-label {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #0066CC;
  margin-bottom: 16px;
}

.section-label::before {
  content: '';
  display: block;
  width: 32px;
  height: 3px;
  background: linear-gradient(135deg, #0066CC, #0044AA);
  border-radius: 2px;
}

.section-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: clamp(32px, 4vw, 48px);
  font-weight: 700;
  color: #1A2B3C;
  line-height: 1.3;
  margin-bottom: 16px;
}

.section-title .highlight {
  color: #0066CC;
}

.section-subtitle {
  font-size: 18px;
  color: #5A6B7C;
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.7;
}

/* ========== 服务卡片 ========== */
.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
  margin-bottom: 80px;
}

.service-card {
  position: relative;
  padding: 40px 32px;
  background: #FFFFFF;
  border: 1px solid rgba(26, 43, 60, 0.08);
  border-radius: 16px;
  transition: all 0.3s ease;
}

.service-card:hover {
  border-color: #0066CC;
  box-shadow: 0 8px 32px rgba(0, 102, 204, 0.12);
  transform: translateY(-4px);
}

.service-icon {
  width: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 102, 204, 0.08);
  border-radius: 12px;
  margin-bottom: 24px;
}

.service-icon svg {
  width: 28px;
  height: 28px;
  color: #0066CC;
}

.service-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 20px;
  font-weight: 600;
  color: #1A2B3C;
  margin-bottom: 12px;
}

.service-desc {
  font-size: 15px;
  color: #5A6B7C;
  line-height: 1.6;
  margin-bottom: 20px;
}

.service-list {
  list-style: none;
  margin-bottom: 24px;
}

.service-list li {
  font-size: 14px;
  color: #5A6B7C;
  padding: 6px 0;
  display: flex;
  align-items: center;
  gap: 8px;
}

.service-list li::before {
  content: '';
  width: 5px;
  height: 5px;
  background: #00AA55;
  border-radius: 50%;
}

.service-link {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  font-weight: 600;
  color: #0066CC;
  text-decoration: none;
  transition: all 0.3s ease;
}

.service-link:hover {
  gap: 10px;
}

.service-link svg {
  transition: transform 0.3s ease;
}

.service-link:hover svg {
  transform: translateX(4px);
}

.service-index {
  position: absolute;
  top: 24px;
  right: 24px;
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 48px;
  font-weight: 700;
  color: rgba(26, 43, 60, 0.06);
}

/* ========== 系统类型覆盖 ========== */
.coverage-section {
  padding: 64px;
  background: #FFFFFF;
  border-radius: 16px;
  border: 1px solid rgba(26, 43, 60, 0.08);
}

.coverage-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 24px;
  font-weight: 600;
  color: #1A2B3C;
  text-align: center;
  margin-bottom: 48px;
}

.coverage-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.coverage-item {
  padding: 32px;
  background: #F5F7FA;
  border-radius: 12px;
  text-align: center;
}

.coverage-icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 102, 204, 0.08);
  border-radius: 10px;
  margin: 0 auto 20px;
}

.coverage-icon svg {
  width: 24px;
  height: 24px;
  color: #0066CC;
}

.coverage-name {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 16px;
  font-weight: 600;
  color: #1A2B3C;
  margin-bottom: 12px;
}

.coverage-desc {
  font-size: 14px;
  color: #5A6B7C;
  line-height: 1.6;
}

/* ========== 响应式 ========== */
@media (max-width: 1024px) {
  .services-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .coverage-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .services-section {
    padding: 80px 0;
  }

  .container {
    padding: 0 24px;
  }

  .services-grid {
    grid-template-columns: 1fr;
  }

  .coverage-section {
    padding: 32px 24px;
  }

  .coverage-grid {
    grid-template-columns: 1fr;
  }
}
</style>