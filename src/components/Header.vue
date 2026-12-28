<script setup>
import RoughLine from './RoughLine.vue'

defineProps({
  hidden: Boolean
})

const scrollTo = (index) => {
  const sections = document.querySelectorAll('.snap-section')
  sections[index]?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <header :class="['header', { 'header--hidden': hidden }]">
    <div class="header-inner">
      <div class="logo handwritten">Студия Речи ✦</div>
      <nav class="nav">
        <a href="#" @click.prevent="scrollTo(0)">Главная</a>
        <a href="#" @click.prevent="scrollTo(1)">Направления</a>
        <a href="#" @click.prevent="scrollTo(2)">Контакты</a>
      </nav>
    </div>
    <div class="header-line">
      <RoughLine :width="1200" stroke="#2D2D3F" :stroke-width="2" :seed="42" />
    </div>
  </header>
</template>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(15px);
  transform: translateY(0);
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  padding: 0 2rem;
}

.header--hidden {
  transform: translateY(-100%);
}

.header-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1rem 0.5rem; /* Уменьшил нижний отступ с 1.2rem до 0.5rem */
  max-width: 1200px;
  margin: 0 auto;
}

.header-line {
  display: flex;
  justify-content: center;
  overflow: hidden;
  margin-top: -1px; /* Минимальный отступ, чтобы линия была близко к тексту */
}

.header-line svg {
  display: block;
}

.logo {
  font-size: 1.8rem;
  font-weight: 700;
  color: #2D2D3F;
}

.nav {
  display: flex;
  gap: 2rem;
}

.nav a {
  text-decoration: none;
  color: #2D2D3F;
  font-size: 0.95rem;
  font-weight: 600;
  transition: color 0.3s;
}

.nav a:hover {
  color: #E91E8C;
}
</style>