<template>
  <section id="about" class="about-section">
    <div class="container">
      <!-- 标题 -->
      <div class="section-header">
        <div class="section-label">关于我们</div>
        <h2 class="section-title">
          深耕行业领域 <span class="highlight">20年</span> 技术沉淀
        </h2>
        <p class="section-subtitle">
          自2004年起，飞鹏公司陆续服务了金融、政法科技服务、检验鉴定、医疗、教育等多个行业领域
        </p>
      </div>

      <!-- 内容区域 -->
      <div class="about-content">
        <!-- 左侧：公司介绍 -->
        <div class="about-main">
          <div class="about-text">
            <p>
              平均行业服务年限超过5年，最长行业服务年限超过10年。能够详细并持续的了解行业领域业务需要，为客户提供精练的专业技术解决方案，获得了客户的信任和支持。
            </p>
            <p>
              先后获得ISO90001、ISO27001认证，以及CMMI3认证。多次被评为国家级高新技术企业和软件企业，并拥有五十余件软件著作权和产品登记证书。
            </p>
          </div>

          <!-- 认证展示 -->
          <div class="cert-grid">
            <div class="cert-item">
              <div class="cert-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
              </div>
              <span class="cert-name">ISO90001</span>
            </div>
            <div class="cert-item">
              <div class="cert-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                </svg>
              </div>
              <span class="cert-name">ISO27001</span>
            </div>
            <div class="cert-item">
              <div class="cert-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                </svg>
              </div>
              <span class="cert-name">CMMI3</span>
            </div>
            <div class="cert-item">
              <div class="cert-icon">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/>
                </svg>
              </div>
              <span class="cert-name">国家高新技术企业</span>
            </div>
          </div>
        </div>

        <!-- 右侧：数据统计 -->
        <div class="about-stats">
          <div class="stat-card">
            <div class="stat-value">
              <span class="stat-num">5</span>
              <span class="stat-unit">年+</span>
            </div>
            <div class="stat-label">平均行业服务年限</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">
              <span class="stat-num">10</span>
              <span class="stat-unit">年+</span>
            </div>
            <div class="stat-label">最长行业服务年限</div>
          </div>
        </div>
      </div>

      <!-- 认证详情 -->
      <div class="cert-details">
        <div class="cert-group">
          <h4 class="cert-group-title">国家认证</h4>
          <ul class="cert-list">
            <li>天津市高新技术企业</li>
            <li>国家高新技术企业认证</li>
            <li>软件企业、国科小企业认证</li>
          </ul>
        </div>
        <div class="cert-group">
          <h4 class="cert-group-title">行业标准认证</h4>
          <ul class="cert-list">
            <li>ISO90001 质量管理体系</li>
            <li>ISO27001 信息安全管理体系</li>
            <li>CMMI3 软件能力成熟度</li>
          </ul>
        </div>
        <div class="cert-group">
          <h4 class="cert-group-title">软著认证</h4>
          <ul class="cert-list">
            <li>软件著作证书 50+ 件</li>
            <li>产品登记证书</li>
            <li>多项技术专利</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.about-section {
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

/* ========== 内容区域 ========== */
.about-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 48px;
  margin-bottom: 64px;
}

.about-text {
  font-size: 16px;
  color: #5A6B7C;
  line-height: 1.8;
}

.about-text p {
  margin-bottom: 20px;
}

.about-text p:last-child {
  margin-bottom: 0;
}

/* ========== 认证展示 ========== */
.cert-grid {
  display: flex;
  gap: 24px;
  margin-top: 32px;
}

.cert-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 20px;
  background: #F5F7FA;
  border-radius: 8px;
  border: 1px solid rgba(26, 43, 60, 0.08);
}

.cert-icon svg {
  width: 24px;
  height: 24px;
  color: #00AA55;
}

.cert-name {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #1A2B3C;
}

/* ========== 数据统计 ========== */
.about-stats {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.stat-card {
  padding: 32px;
  background: linear-gradient(135deg, #F5F7FA, #E8ECF1);
  border-radius: 16px;
  text-align: center;
}

.stat-value {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 4px;
}

.stat-num {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 48px;
  font-weight: 700;
  color: #0066CC;
  line-height: 1;
}

.stat-unit {
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 24px;
  font-weight: 600;
  color: #00AA55;
}

.stat-label {
  font-size: 14px;
  color: #8A9AAC;
  margin-top: 12px;
}

/* ========== 认证详情 ========== */
.cert-details {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.cert-group {
  padding: 32px;
  background: #F5F7FA;
  border-radius: 12px;
  border: 1px solid rgba(26, 43, 60, 0.08);
}

.cert-group-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 16px;
  font-weight: 600;
  color: #1A2B3C;
  margin-bottom: 20px;
}

.cert-list {
  list-style: none;
}

.cert-list li {
  font-size: 14px;
  color: #5A6B7C;
  padding: 8px 0;
  border-bottom: 1px solid rgba(26, 43, 60, 0.06);
  display: flex;
  align-items: center;
  gap: 8px;
}

.cert-list li:last-child {
  border-bottom: none;
}

.cert-list li::before {
  content: '';
  width: 6px;
  height: 6px;
  background: #00AA55;
  border-radius: 50%;
}

/* ========== 响应式 ========== */
@media (max-width: 1024px) {
  .about-content {
    grid-template-columns: 1fr;
  }

  .about-stats {
    flex-direction: row;
  }

  .cert-details {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .about-section {
    padding: 80px 0;
  }

  .container {
    padding: 0 24px;
  }

  .cert-grid {
    flex-wrap: wrap;
  }

  .about-stats {
    flex-direction: column;
  }

  .stat-number {
    font-size: 36px;
  }
}
</style>