<template>
  <section id="stats" class="stats-section">
    <div class="container">
      <!-- 标题 -->
      <div class="section-header">
        <div class="section-label">技术实力</div>
        <h2 class="section-title">
          数据 <span class="highlight">驱动</span> 发展
        </h2>
      </div>

      <!-- 统计数据 -->
      <div class="stats-grid">
        <div class="stat-card" v-for="(stat, index) in stats" :key="index">
          <div class="stat-icon">
            <span v-html="stat.icon"></span>
          </div>
          <div class="stat-number-container">
            <span class="stat-number">{{ state.values[index] }}</span>
            <span class="stat-plus">+</span>
          </div>
          <div class="stat-label">{{ stat.label }}</div>
          <span class="stat-index">{{ String(index + 1).padStart(2, '0') }}</span>
        </div>
      </div>

      <!-- 组织结构 -->
      <div class="org-section">
        <h3 class="org-title">
          <span class="highlight">研发团队</span> 组织架构
        </h3>
        <div class="org-grid">
          <div class="org-card" v-for="(team, index) in orgTeams" :key="index">
            <div class="org-image">
              <img :src="`/assets/img/team/${team.img}`" :alt="team.title" />
            </div>
            <div class="org-info">
              <h4 class="org-team-title">{{ team.title }}</h4>
              <p class="org-team-desc">{{ team.desc }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- 开发流程 -->
      <div class="process-section">
        <h3 class="process-title">
          <span class="highlight">标准化</span> 开发流程
        </h3>
        <div class="process-flow">
          <div class="process-step" v-for="(step, index) in devSteps" :key="index">
            <div class="step-number">{{ String(index + 1).padStart(2, '0') }}</div>
            <div class="step-content">
              <h4 class="step-title">{{ step.step }}</h4>
              <p class="step-desc">{{ step.desc }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive, onMounted, onUnmounted } from 'vue'

const stats = [
  {
    icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 014 10 15.3 15.3 0 01-4 10 15.3 15.3 0 01-4-10 15.3 15.3 0 014-10z"/></svg>',
    num: 35,
    label: '合作企业及机构'
  },
  {
    icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>',
    num: 100,
    label: '优质的研发成果'
  },
  {
    icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg>',
    num: 10,
    label: '每年的合作项目'
  },
  {
    icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75"/></svg>',
    num: 23,
    label: '经验丰富的工程师'
  }
]

const orgTeams = [
  { img: 'team-01.jpg', title: '过程管理组', desc: '负责项目执行过程改进、文件更新、基线及遗留事件处理方案等。' },
  { img: 'team-02.jpg', title: '研发组', desc: '负责为项目制定专业的技术解决方案并保证实施。' },
  { img: 'team-03.jpg', title: '质量保证组', desc: '负责按照技术标准和规范对项目产品进行检验，保证产品整体质量。' },
  { img: 'team-04.jpg', title: '运维实施组', desc: '负责项目实施运维，现场调配，技术支持等。' }
]

const devSteps = [
  { step: '需求分析', desc: '详细了解客户需求，确定项目目标和范围' },
  { step: '项目规划', desc: '制定详细的项目计划，包括时间表、团队和资源分配' },
  { step: '设计阶段', desc: '创建用户界面和体验的设计方案' },
  { step: '开发阶段', desc: '进行前端和后端开发，确保功能实现' },
  { step: '质量保证', desc: '进行全面的测试，确保产品质量和稳定性' },
  { step: '项目部署', desc: '将项目上线，并确保平稳过渡' },
  { step: '后续支持', desc: '提供持续的维护和支持服务' }
]

const state = reactive({
  values: stats.map(() => 0)
})
const animated = new Set()

const animateNumber = (index, target) => {
  if (animated.has(index)) return
  animated.add(index)

  const duration = 2000
  const start = performance.now()

  const update = (currentTime) => {
    const elapsed = currentTime - start
    const progress = Math.min(elapsed / duration, 1)
    const easeOutQuart = 1 - Math.pow(1 - progress, 4)
    state.values[index] = Math.floor(easeOutQuart * target)

    if (progress < 1) {
      requestAnimationFrame(update)
    } else {
      state.values[index] = target
    }
  }

  requestAnimationFrame(update)
}

onMounted(() => {
  // 页面加载后 1.2 秒开始数字增长动画（等 CSS 入场动画完成）
  const timer = setTimeout(() => {
    stats.forEach((stat, index) => {
      animateNumber(index, stat.num)
    })
  }, 1200)

  onUnmounted(() => {
    clearTimeout(timer)
  })
})
</script>

<style scoped>
.stats-section {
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
}

.section-title .highlight {
  color: #0066CC;
}

/* ========== 统计数据 ========== */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 32px;
  margin-bottom: 80px;
}

.stat-card {
  position: relative;
  padding: 40px 32px;
  background: #FFFFFF;
  border: 1px solid rgba(26, 43, 60, 0.08);
  border-radius: 16px;
  text-align: center;
  transition: all 0.3s ease;
}

.stat-card:hover {
  border-color: #0066CC;
  box-shadow: 0 8px 32px rgba(0, 102, 204, 0.12);
  transform: translateY(-4px);
}

.stat-icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 24px;
}

.stat-icon svg {
  width: 48px;
  height: 48px;
  color: #0066CC;
}

.stat-number-container {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 4px;
  margin-bottom: 12px;
}

.stat-number {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 48px;
  font-weight: 700;
  color: #0066CC;
  line-height: 1;
}

.stat-plus {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 24px;
  font-weight: 600;
  color: #00AA55;
}

.stat-label {
  font-size: 14px;
  color: #8A9AAC;
}

.stat-index {
  position: absolute;
  top: 16px;
  right: 16px;
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 24px;
  font-weight: 700;
  color: rgba(26, 43, 60, 0.06);
}

/* ========== 组织结构 ========== */
.org-section {
  margin-bottom: 80px;
}

.org-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 24px;
  font-weight: 600;
  color: #1A2B3C;
  text-align: center;
  margin-bottom: 48px;
}

.org-title .highlight {
  color: #0066CC;
}

.org-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
}

.org-card {
  background: #FFFFFF;
  border: 1px solid rgba(26, 43, 60, 0.08);
  border-radius: 12px;
  overflow: hidden;
  transition: all 0.3s ease;
}

.org-card:hover {
  border-color: #0066CC;
  box-shadow: 0 4px 16px rgba(26, 43, 60, 0.08);
}

.org-image {
  height: 140px;
  overflow: hidden;
}

.org-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.org-info {
  padding: 20px;
}

.org-team-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 16px;
  font-weight: 600;
  color: #1A2B3C;
  margin-bottom: 8px;
}

.org-team-desc {
  font-size: 13px;
  color: #5A6B7C;
  line-height: 1.6;
}

/* ========== 开发流程 ========== */
.process-section {
  padding: 64px;
  background: #FFFFFF;
  border-radius: 16px;
  border: 1px solid rgba(26, 43, 60, 0.08);
}

.process-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 24px;
  font-weight: 600;
  color: #1A2B3C;
  text-align: center;
  margin-bottom: 48px;
}

.process-title .highlight {
  color: #0066CC;
}

.process-flow {
  display: flex;
  justify-content: space-between;
  gap: 16px;
}

.process-step {
  flex: 1;
  text-align: center;
}

.step-number {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 28px;
  font-weight: 700;
  color: #0066CC;
  margin-bottom: 16px;
}

.step-content {
  padding: 20px 12px;
  background: #F5F7FA;
  border-radius: 8px;
}

.step-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #1A2B3C;
  margin-bottom: 8px;
}

.step-desc {
  font-size: 12px;
  color: #5A6B7C;
  line-height: 1.5;
}

/* ========== 响应式 ========== */
@media (max-width: 1024px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .org-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .process-flow {
    flex-wrap: wrap;
  }

  .process-step {
    flex: 1 1 calc(50% - 16px);
  }
}

@media (max-width: 768px) {
  .stats-section {
    padding: 80px 0;
  }

  .container {
    padding: 0 24px;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .org-grid {
    grid-template-columns: 1fr;
  }

  .process-section {
    padding: 32px 24px;
  }

  .process-step {
    flex: 1 1 100%;
  }

  .stat-number {
    font-size: 36px;
  }
}
</style>