<template>
  <section id="projects" class="projects-section">
    <div class="container">
      <!-- 标题 -->
      <div class="section-header">
        <div class="section-label">项目案例</div>
        <h2 class="section-title">
          研发成果 <span class="highlight">展示</span>
        </h2>
        <p class="section-subtitle">
          精选代表性项目，展示技术实力与行业经验
        </p>
      </div>

      <!-- 项目网格 -->
      <div class="projects-grid">
        <div class="project-card" v-for="(project, index) in projects" :key="index">
          <div class="project-image" :style="{ background: project.bgColor }">
            <div class="project-icon">
              <component :is="project.iconComponent" />
            </div>
            <div class="project-overlay">
              <span class="view-detail">查看详情</span>
            </div>
          </div>
          <div class="project-content">
            <span class="project-index">{{ String(index + 1).padStart(2, '0') }}</span>
            <h3 class="project-title">{{ project.title }}</h3>
            <p class="project-desc">{{ project.desc }}</p>
            <div class="project-tags">
              <span class="project-tag" v-for="tag in project.tags" :key="tag">{{ tag }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { h } from 'vue'

// 项目图标
const IconMedical = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 48, height: 48 }, [
  h('path', { d: 'M22 12h-4l-3 9L9 3l-3 9H2' })
])

const IconPlatform = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 48, height: 48 }, [
  h('rect', { x: 3, y: 3, width: 18, height: 18, rx: 2 }),
  h('path', { d: 'M3 9h18M9 21V9' })
])

const IconPayment = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 48, height: 48 }, [
  h('rect', { x: 1, y: 4, width: 22, height: 16, rx: 2 }),
  h('path', { d: 'M1 10h22' })
])

const IconApproval = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 48, height: 48 }, [
  h('path', { d: 'M9 11l3 3L22 4' }),
  h('path', { d: 'M21 12v7a2 2 0 01-2 2H5a2 2 0 01-2-2V5a2 2 0 012-2h11' })
])

const IconIoT = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 48, height: 48 }, [
  h('circle', { cx: 12, cy: 12, r: 3 }),
  h('path', { d: 'M12 1v6m0 6v6M1 12h6m6 0h6' })
])

const IconMonitor = () => h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': 1.5, width: 48, height: 48 }, [
  h('rect', { x: 2, y: 3, width: 20, height: 14, rx: 2 }),
  h('path', { d: 'M8 21h8M12 17v4' })
])

const projects = [
  {
    iconComponent: IconMedical,
    bgColor: 'linear-gradient(135deg, #0066CC 0%, #0044AA 100%)',
    title: '阿波罗麻醉质控系统',
    desc: '建立了完整的围麻醉期工作流程，以及电子麻醉医嘱、医护工作绩效、质控系统各种报表的自动生成与下载等，严格根据国家最新麻醉质量控制中心要求设计。',
    tags: ['医疗', '质控系统', '移动端']
  },
  {
    iconComponent: IconPlatform,
    bgColor: 'linear-gradient(135deg, #00AA55 0%, #008844 100%)',
    title: '科技项目管理平台',
    desc: '主要实现科技项目全流程统一管理，为资金预算、项目申请、项目审评、项目立项、协议签订、年度检查、经费验收等项目管理工作提供了全面的在线服务。',
    tags: ['政务', '管理平台', '全流程']
  },
  {
    iconComponent: IconPayment,
    bgColor: 'linear-gradient(135deg, #FF6B35 0%, #E55A28 100%)',
    title: '津门便民支付APP',
    desc: '与津门日报工业联盟合作，主要为市民的生活缴费提供便利服务。包括交通违章网款缴纳，水电煤气费用缴纳，医院预约挂号缴费等日常便民缴费功能。',
    tags: ['民生', '移动支付', '便民服务']
  },
  {
    iconComponent: IconApproval,
    bgColor: 'linear-gradient(135deg, #3388DD 0%, #2266CC 100%)',
    title: '天津市科技计划项目管理信息系统APP',
    desc: 'APP主要为科技项目管理平台提供辅助业务操作支持，包含两部分核心功能：业务审批流程支持和业务数据查询统计。',
    tags: ['政务', '移动端', '审批系统']
  },
  {
    iconComponent: IconIoT,
    bgColor: 'linear-gradient(135deg, #0066CC 0%, #00AA55 100%)',
    title: '阿波罗麻醉质控互联平台系统',
    desc: '主要分为系统平台和移动巡访记录两部分。移动巡访记录主要为系统平台提供辅助支持服务，方便医护人员进行每日的移动巡访记录。',
    tags: ['医疗', '物联网', '移动应用']
  },
  {
    iconComponent: IconMonitor,
    bgColor: 'linear-gradient(135deg, #1A2B3C 0%, #2A3B4C 100%)',
    title: '电力电子APP',
    desc: '主要为电力系统的设备提供运行情况统计的功能，对电力系统业务线路的全部设备进行监控，包括摄像头、麦克风、温湿度传感器、智能断路终端等。',
    tags: ['物联网', '监控', '数据分析']
  }
]
</script>

<style scoped>
.projects-section {
  padding: 120px 0;
  background: #FFFFFF;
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

/* ========== 项目网格 ========== */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.project-card {
  position: relative;
  background: #F5F7FA;
  border-radius: 16px;
  overflow: hidden;
  transition: all 0.3s ease;
}

.project-card:hover {
  box-shadow: 0 8px 32px rgba(26, 43, 60, 0.12);
  transform: translateY(-4px);
}

.project-image {
  height: 200px;
  overflow: hidden;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.project-icon {
  color: rgba(255, 255, 255, 0.9);
}

.project-icon svg {
  width: 48px;
  height: 48px;
}

.project-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 102, 204, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.project-card:hover .project-overlay {
  opacity: 1;
}

.view-detail {
  padding: 12px 24px;
  background: #FFFFFF;
  color: #0066CC;
  border-radius: 8px;
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 14px;
  font-weight: 600;
}

.project-content {
  padding: 24px;
}

.project-index {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 14px;
  font-weight: 700;
  color: #0066CC;
  margin-bottom: 12px;
}

.project-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 18px;
  font-weight: 600;
  color: #1A2B3C;
  margin-bottom: 12px;
  line-height: 1.4;
}

.project-desc {
  font-size: 14px;
  color: #5A6B7C;
  line-height: 1.6;
  margin-bottom: 16px;
}

.project-tags {
  display: flex;
  gap: 8px;
}

.project-tag {
  padding: 4px 12px;
  background: rgba(0, 102, 204, 0.08);
  color: #0066CC;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

/* ========== 响应式 ========== */
@media (max-width: 1024px) {
  .projects-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .projects-section {
    padding: 80px 0;
  }

  .container {
    padding: 0 24px;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

  .project-image {
    height: 180px;
  }
}
</style>