<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const sectionRef = ref(null)
const isVisible = ref(false)
let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => { isVisible.value = entry.isIntersecting },
    { threshold: 0.15 }
  )
  if (sectionRef.value) observer.observe(sectionRef.value)
})

onBeforeUnmount(() => {
  if (observer) observer.disconnect()
})
</script>

<template>
  <section class="snap-section" ref="sectionRef">
    <div class="content-wrapper footer-content">
      <div class="footer-header" :class="{ visible: isVisible }">
        <h2 class="handwritten section-title">Контакты</h2>
        <p class="handwritten header-sub">давайте знакомиться</p>
      </div>

      <div class="footer-scatter">
        <!-- Адрес -->
        <div class="footer-item address" :class="{ visible: isVisible }">
          <span class="footer-label handwritten">Адрес</span>
          <p>г. Москва<br>ул. Примерная, д. 10</p>
        </div>

        <!-- Телефон -->
        <div class="footer-item phone" :class="{ visible: isVisible }">
          <span class="footer-label handwritten">Телефон</span>
          <a href="tel:+79991234567">+7 (999) 123-45-67</a>
        </div>

        <!-- Email -->
        <div class="footer-item email" :class="{ visible: isVisible }">
          <span class="footer-label handwritten">Email</span>
          <a href="mailto:hello@studiarechi.ru">hello@studiarechi.ru</a>
        </div>

        <!-- Соцсети -->
        <div class="footer-item socials" :class="{ visible: isVisible }">
          <span class="footer-label handwritten">Мы в соцсетях</span>
          <div class="social-links">
            <a href="#">Telegram</a>
            <a href="#">ВКонтакте</a>
            <a href="#">Instagram</a>
          </div>
        </div>
      </div>

      <div class="footer-bottom" :class="{ visible: isVisible }">
        <span>© 2026 Студия Речи</span>
        <span class="handwritten">сделано с ♡</span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.footer-content {
  display: flex;
  flex-direction: column;
  height: 100%;
  padding-top: 3rem;
  padding-bottom: 2rem;
}

.footer-header {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  margin-bottom: 3rem;
  flex-wrap: wrap;
  gap: 1rem;
  opacity: 0;
  transform: translateY(-20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.footer-header.visible { opacity: 1; transform: translateY(0); }

.section-title {
  font-family: 'Caveat', cursive;
  font-size: clamp(3rem, 6vw, 5rem);
  font-weight: 700;
  color: #2D2D3F;
  margin: 0;
  line-height: 1;
}
.header-sub {
  font-family: 'Caveat', cursive;
  font-size: 1.3rem;
  color: #4A4A6A;
  margin: 0;
}

/* ===== Разброс (десктоп = базовый) ===== */
.footer-scatter {
  position: relative;
  flex: 1;
  width: 100%;
  max-height: calc(100vh - 250px);
}

.footer-item {
  position: absolute;
  opacity: 0;
  transition: all 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
  text-align: left;
  max-width: 200px;
}
.footer-item.visible { opacity: 1; }

.footer-item.address { left: -30%;  top: 42%; transform: rotate(-3deg); transition-delay: 0.1s; }
.footer-item.phone   { left: 19%; top: 52%; transform: rotate(2.5deg); transition-delay: 0.2s; }
.footer-item.email   { left: 72%; top: 44%; transform: rotate(-2deg); transition-delay: 0.3s; }
.footer-item.socials { left: 115%; top: 50%; transform: rotate(3deg); transition-delay: 0.4s; }

.footer-item:hover { transform: rotate(0deg) scale(1.06); z-index: 10; }

.footer-label {
  display: block;
  font-family: 'Caveat', cursive;
  font-size: 1.3rem;
  color: #E91E8C;
  font-weight: 700;
  margin-bottom: 0.5rem;
}
.footer-item p,
.footer-item a {
  font-family: 'Nunito', sans-serif;
  font-size: 1.05rem;
  font-weight: 700;
  color: #2D2D3F;
  line-height: 1.5;
  text-decoration: none;
  transition: color 0.3s ease;
}
.footer-item a:hover { color: #E91E8C; }

.social-links { display: flex; flex-direction: column; }
.social-links a { font-size: 0.95rem; font-weight: 600; }

/* ===== Низ ===== */
.footer-bottom {
  display: flex;
  justify-content: space-between;
  font-size: 0.85rem;
  color: #4A4A6A;
  font-weight: 600;
  margin-top: 2rem;
  padding-top: 1rem;
  opacity: 0;
  transform: translateY(10px);
  transition: opacity 0.5s ease, transform 0.5s ease;
  transition-delay: 0.5s;
}
.footer-bottom.visible { opacity: 1; transform: translateY(0); }
.footer-bottom .handwritten { font-family: 'Caveat', cursive; font-size: 1rem; }

/* ===== Мобилка портрет: вертикальная лестница ===== */
@media (max-width: 767px) and (orientation: portrait) {
  .footer-content { padding-top: 2rem; padding-bottom: 1.5rem; }

  .footer-header {
    flex-direction: column;
    align-items: center;
    text-align: center;
    margin-bottom: 1rem;
    gap: 0.3rem;
  }
  .section-title { font-size: clamp(2.5rem, 10vw, 3.5rem); }
  .header-sub { font-size: 1.1rem; }

  .footer-scatter { display: block; max-height: none; }

  .footer-item { max-width: 55%; }

  .footer-item.address {
    top: 6%; left: 8%; right: auto;
    transform: rotate(-2.5deg);
  }
  .footer-item.phone {
    top: 26%; right: 8%; left: auto;
    transform: rotate(2deg);
  }
  .footer-item.email {
    top: 48%; left: 10%; right: auto;
    transform: rotate(-1.5deg);
  }
  .footer-item.socials {
    bottom: 8%; right: 6%; left: auto;
    transform: rotate(2.5deg);
  }

.footer-item.address { left: 10%;  top: 2%; transform: rotate(-3deg); transition-delay: 0.1s; }
.footer-item.phone   { left: 30%; top: 25%; transform: rotate(2.5deg); transition-delay: 0.2s; }
.footer-item.email   { left: 22%; top: 44%; transform: rotate(-2deg); transition-delay: 0.3s; }
.footer-item.socials { left: 45%; top: 62%; transform: rotate(3deg); transition-delay: 0.4s; }
}

/* ===== Мобилка landscape: горизонтальная линия ===== */
@media (max-height: 500px) and (orientation: landscape) {
  .footer-content {
    padding-top: 0.8rem;
    padding-bottom: 0.8rem;
    transform: scale(0.82);
    transform-origin: center center;
  }

  .footer-header {
    flex-direction: row;
    align-items: baseline;
    justify-content: center;
    gap: 1rem;
    margin-bottom: 0.8rem;
  }
  .section-title { font-size: clamp(2rem, 5vw, 3rem); }
  .header-sub { font-size: 1rem; }

  .footer-scatter { max-height: none; }

  .footer-item { max-width: 140px; }

  .footer-item.address {
    left: 2%; top: 42%; right: auto;
    transform: rotate(-2.5deg);
  }
  .footer-item.phone {
    left: 26%; top: 52%; right: auto;
    transform: rotate(2deg);
  }
  .footer-item.email {
    left: 50%; top: 44%; right: auto;
    transform: rotate(-1.5deg);
  }
  .footer-item.socials {
    left: 74%; top: 50%; right: auto;
    transform: rotate(2.5deg);
  }

  .footer-item.address { left: -30%;  top: 42%; transform: rotate(-3deg); transition-delay: 0.1s; }
.footer-item.phone   { left: 19%; top: 52%; transform: rotate(2.5deg); transition-delay: 0.2s; }
.footer-item.email   { left: 72%; top: 44%; transform: rotate(-2deg); transition-delay: 0.3s; }
.footer-item.socials { left: 115%; top: 50%; transform: rotate(3deg); transition-delay: 0.4s; }

  .footer-label { font-size: 1rem; margin-bottom: 0.3rem; }
  .footer-item p, .footer-item a { font-size: 0.85rem; line-height: 1.4; }
  .social-links { gap: 0.25rem; }
  .social-links a { font-size: 0.82rem; }
}
</style>