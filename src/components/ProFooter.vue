<template>
  <footer id="contact" class="footer-section">
    <div class="container">
      <!-- 联系区域 -->
      <div class="contact-area">
        <div class="contact-info">
          <div class="footer-logo">
            <img src="/assets/img/logo/logo.png" alt="SINO-TEK 飞鹏盛元" class="footer-logo-img" />
          </div>
          <p class="contact-desc">
            专业软件定制解决方案 · 专注软件定制开发20年
          </p>

          <div class="contact-details">
            <div class="contact-item">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                <polyline points="22,6 12,13 2,6"/>
              </svg>
              <span>sunny.sun@sino-tek.com</span>
            </div>
            <div class="contact-item">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07 19.5 19.5 0 01-6-6 19.79 19.79 0 01-3.07-8.67A2 2 0 014.11 2h3a2 2 0 012 1.72 12.84 12.84 0 00.7 2.81 2 2 0 01-.45 2.11L8.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45 12.84 12.84 0 002.81.7A2 2 0 0122 16.92z"/>
              </svg>
              <span>022-83719540</span>
            </div>
            <div class="contact-item">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/>
                <circle cx="12" cy="10" r="3"/>
              </svg>
              <span>天津市华苑产业区华天道8号海泰信息广场D座601室</span>
            </div>
          </div>
        </div>

        <div class="contact-links">
          <div class="link-group">
            <h4 class="link-title">快速链接</h4>
            <ul class="link-list">
              <li><a href="#about">关于我们</a></li>
              <li><a href="#services">核心业务</a></li>
              <li><a href="#projects">项目案例</a></li>
              <li><a href="#news">新闻动态</a></li>
            </ul>
          </div>

          <div class="link-group">
            <h4 class="link-title">服务领域</h4>
            <ul class="link-list">
              <li><a href="#services">管理系统开发</a></li>
              <li><a href="#services">云计算平台</a></li>
              <li><a href="#services">移动端开发</a></li>
            </ul>
          </div>
        </div>
      </div>

      <!-- 底部版权 -->
      <div class="footer-bottom">
        <p class="copyright">
          © Tianjin Sino-tek Technologies Development Co.,Ltd.
        </p>
        <div class="footer-meta">
          <span>津ICP备XXXXXXXX号</span>
          <span class="divider">|</span>
          <span>技术支持：飞鹏盛元科技</span>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
</script>

<style scoped>
.footer-section {
  padding: 80px 0 40px;
  background: #1A2B3C;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 32px;
}

/* ========== 联系区域 ========== */
.contact-area {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 64px;
  padding-bottom: 48px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.footer-logo {
  margin-bottom: 8px;
}

.footer-logo-img {
  height: 48px;
  width: auto;
  object-fit: contain;
  background: #FFFFFF;
  padding: 6px 10px;
  border-radius: 8px;
}

.contact-desc {
  font-size: 16px;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 32px;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 15px;
  color: rgba(255, 255, 255, 0.8);
}

.contact-item svg {
  width: 20px;
  height: 20px;
  color: #00AA55;
}

/* ========== 快速链接 ========== */
.contact-links {
  display: flex;
  gap: 48px;
}

.link-group {
  flex: 1;
}

.link-title {
  font-family: 'IBM Plex Sans', 'Noto Sans SC', sans-serif;
  font-size: 16px;
  font-weight: 600;
  color: #FFFFFF;
  margin-bottom: 24px;
}

.link-list {
  list-style: none;
}

.link-list li {
  margin-bottom: 12px;
}

.link-list a {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.6);
  text-decoration: none;
  transition: color 0.3s ease;
}

.link-list a:hover {
  color: #0066CC;
}

/* ========== 底部版权 ========== */
.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 32px;
}

.copyright {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.5);
}

.footer-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.5);
}

.divider {
  color: rgba(255, 255, 255, 0.2);
}

/* ========== 响应式 ========== */
@media (max-width: 1024px) {
  .contact-area {
    grid-template-columns: 1fr;
    gap: 48px;
  }

  .contact-links {
    gap: 32px;
  }
}

@media (max-width: 768px) {
  .footer-section {
    padding: 60px 0 32px;
  }

  .container {
    padding: 0 24px;
  }

  .contact-links {
    flex-direction: column;
    gap: 32px;
  }

  .footer-bottom {
    flex-direction: column;
    gap: 16px;
    text-align: center;
  }
}
</style>