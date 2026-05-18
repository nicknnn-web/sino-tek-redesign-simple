<template>
  <section id="news" class="news-section">
    <div class="container">
      <!-- 标题 -->
      <div class="section-header">
        <div class="section-label">新闻动态</div>
        <h2 class="section-title">
          最新 <span class="highlight">资讯</span>
        </h2>
      </div>

      <!-- 新闻时间线 -->
      <div class="news-grid">
        <div class="news-card" v-for="(item, index) in newsItems" :key="index">
          <div class="news-date">
            <span class="date-month">{{ getMonth(item.date) }}</span>
            <span class="date-year">{{ getYear(item.date) }}</span>
          </div>
          <div class="news-image">
            <img :src="`/assets/img/news/${item.img}`" :alt="item.title" />
          </div>
          <div class="news-content">
            <h3 class="news-title">{{ item.title }}</h3>
            <span class="news-tag">新闻动态</span>
          </div>
        </div>
      </div>

      <!-- 合作伙伴 -->
      <div class="partners-section">
        <h3 class="partners-title">
          <span class="highlight">合作伙伴</span>
        </h3>
        <div class="partners-grid">
          <div class="partner-item" v-for="(partner, index) in partners" :key="index">
            {{ partner }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const newsItems = [
  {
    date: '2023年9月',
    img: 'new-01.jpg',
    title: '全面响应"互联网+科技服务"政策，支持科技企业、服务机构、政府部门等用户在移动应用、应用便利性、管理科学化等方面的服务需求'
  },
  {
    date: '2022年5月',
    img: 'new-01.jpg',
    title: '铁路局小程序全部功能已开发完成，并且已于2021年7月底正式上线运行。'
  }
]

// 核实后的合作伙伴名称
const partners = [
  '人民银行', '交通银行', '农业银行',
  '新疆中保司法鉴定中心', '广西融安司法鉴定中心',
  '中国汽车技术研究中心', '中国汽车工业工程有限公司',
  '天津市科技局', '天津市科学技术信息研究所',
  '新疆生产建设兵团', '天津市水务局',
  '天津市高新技术成果转化中心', '天津市稀贵金属及合金产业中心',
  '天津日报工业联盟', '铁道部第一设计院',
  'Vishay通用半导体', 'Danaher-Setra传感控制',
  '天津医科大学总医院', '天津市第一中心医院',
  '天津骨科医院', '天津市教育科学院附属医院'
]

const getMonth = (date) => {
  const match = date.match(/(\d+)月/)
  return match ? match[1] + '月' : date
}

const getYear = (date) => {
  const match = date.match(/(\d+)年/)
  return match ? match[1] : ''
}
</script>

<style scoped>
.news-section {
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
}

.section-title .highlight {
  color: #0066CC;
}

/* ========== 新闻网格 ========== */
.news-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
  margin-bottom: 80px;
}

.news-card {
  display: flex;
  gap: 24px;
  padding: 24px;
  background: #F5F7FA;
  border-radius: 12px;
  border: 1px solid rgba(26, 43, 60, 0.08);
  transition: all 0.3s ease;
}

.news-card:hover {
  border-color: #0066CC;
  box-shadow: 0 4px 16px rgba(26, 43, 60, 0.08);
}

.news-date {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  min-width: 80px;
}

.date-month {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 24px;
  font-weight: 700;
  color: #0066CC;
}

.date-year {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 14px;
  color: #8A9AAC;
}

.news-image {
  width: 160px;
  height: 120px;
  border-radius: 8px;
  overflow: hidden;
}

.news-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.news-content {
  flex: 1;
}

.news-title {
  font-size: 16px;
  font-weight: 500;
  color: #1A2B3C;
  line-height: 1.6;
  margin-bottom: 16px;
}

.news-tag {
  display: inline-block;
  padding: 4px 12px;
  background: rgba(0, 102, 204, 0.08);
  color: #0066CC;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

/* ========== 合作伙伴 ========== */
.partners-section {
  padding: 64px;
  background: #F5F7FA;
  border-radius: 16px;
}

.partners-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 24px;
  font-weight: 600;
  color: #1A2B3C;
  text-align: center;
  margin-bottom: 48px;
}

.partners-title .highlight {
  color: #0066CC;
}

.partners-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  justify-content: center;
}

.partner-item {
  padding: 12px 20px;
  background: #FFFFFF;
  border: 1px solid rgba(26, 43, 60, 0.08);
  border-radius: 8px;
  font-size: 14px;
  color: #5A6B7C;
  transition: all 0.3s ease;
}

.partner-item:hover {
  border-color: #0066CC;
  color: #0066CC;
}

/* ========== 响应式 ========== */
@media (max-width: 768px) {
  .news-section {
    padding: 80px 0;
  }

  .container {
    padding: 0 24px;
  }

  .news-grid {
    grid-template-columns: 1fr;
  }

  .news-card {
    flex-direction: column;
  }

  .news-date {
    flex-direction: row;
    align-items: center;
    gap: 12px;
  }

  .news-image {
    width: 100%;
    height: 160px;
  }

  .partners-section {
    padding: 32px 24px;
  }
}
</style>