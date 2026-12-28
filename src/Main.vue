<script setup>
import { ref, onMounted, watch } from 'vue'
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import Shop from './components/Shop.vue'
import Footer from './components/Footer.vue'

const activeSection = ref(0)
const containerRef = ref(null)
const sections = ref([])

const scrollToSection = (index) => {
  sections.value[index]?.scrollIntoView({ behavior: 'smooth' })
}

/* ---- точки-переключатели ---- */
const dotColors = ['#FF9EBB', '#FFE66D', '#FF9EBB']

const shapePaths = {
  heart:     'M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z',
  sparkle:   'M12 2 L13.2 9.5 L20 12 L13.2 14.5 L12 22 L10.8 14.5 L4 12 L10.8 9.5 Z',
  flower:    'M12 12 C12 8 9 6 7 8 C5 10 7 13 12 12 C12 8 15 6 17 8 C19 10 17 13 12 12 C16 12 18 15 16 17 C14 19 11 17 12 12 C12 16 9 18 7 16 C5 14 7 11 12 12 C8 12 6 9 8 7 C10 5 13 7 12 12',
  bow:       'M12 14 C8 14 4 12 4 9 C4 6 7 5 10 7 C11 8 12 10 12 12 C12 10 13 8 14 7 C17 5 20 6 20 9 C20 12 16 14 12 14 Z M11 14 L11 18 C11 19 12 20 12 20 C12 20 13 19 13 18 L13 14 Z',
  cloud:     'M18 16 C20 16 21 14 21 12 C21 10 19 9 18 9 C18 6 15 4 12 4 C9 4 7 6 7 9 C5 9 3 11 3 13 C3 15 5 16 7 16 Z',
  drop:      'M12 2 C12 2 6 10 6 14 C6 17.3 8.7 20 12 20 C15.3 20 18 17.3 18 14 C18 10 12 2 12 2 Z',
  star:      'M12 2 L14.5 8.5 L21 9.5 L16 14 L17.5 21 L12 17.5 L6.5 21 L8 14 L3 9.5 L9.5 8.5 Z',
  leaf:      'M12 2 C12 2 18 8 18 14 C18 18 15 21 12 21 C9 21 6 18 6 14 C6 8 12 2 12 2 Z M12 21 L12 8',
  butterfly: 'M12 12 C12 8 8 6 5 8 C2 10 3 14 6 15 C8 16 10 14 12 12 C14 14 16 16 18 15 C21 14 22 10 19 8 C16 6 12 8 12 12 Z M11 12 L11 18 L13 18 L13 12 Z',
  cherry:    'M8 14 C8 11 10 9 12 9 C14 9 16 11 16 14 C16 17 14 19 12 19 C10 19 8 17 8 14 Z M12 9 C12 6 14 4 16 4 C16 4 17 6 15 8',
}

const randomShapes = ['heart', 'sparkle', 'flower', 'bow', 'cloud', 'drop', 'star', 'leaf', 'butterfly', 'cherry']

const activeShape = ref(randomShapes[Math.floor(Math.random() * randomShapes.length)])

// Функция для выбора новой формы (исключая текущую)
const pickShape = () => {
  let newShape
  do {
    newShape = randomShapes[Math.floor(Math.random() * randomShapes.length)]
  } while (newShape === activeShape.value && randomShapes.length > 1)
  return newShape
}

// При смене секции — новая случайная форма
watch(activeSection, () => {
  activeShape.value = pickShape()
})

onMounted(() => {
  sections.value = Array.from(document.querySelectorAll('.snap-section'))

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        activeSection.value = parseInt(entry.target.dataset.index)
      }
    })
  }, { root: containerRef.value, threshold: 0.5 })

  sections.value.forEach(sec => observer.observe(sec))
})
</script>

<template>
  <div class="app-wrapper">
    <div class="watercolor-bg">
      <img src="/fon.jpg" alt="" />
    </div>

    <!-- <Header :hidden="activeSection === 0" /> -->

    <main ref="containerRef" class="snap-container">
      <Hero data-index="0" />
      <Shop data-index="1" />
      <Footer data-index="2" />
    </main>

    <div class="scroll-dots">
      <button
        v-for="(color, i) in dotColors"
        :key="i"
        :class="['dot', { active: activeSection === i }]"
        @click="scrollToSection(i)"
        :aria-label="`Раздел ${i + 1}`"
      >
        <svg viewBox="0 0 24 24" class="dot-svg">
          <path
            :d="shapePaths[activeSection === i ? activeShape : 'circle']"
            :fill="activeSection === i ? color : 'none'"
            :stroke="color"
            stroke-width="2"
            stroke-linejoin="round"
            stroke-linecap="round"
          />
        </svg>
      </button>
    </div>
  </div>
</template>

<style scoped>
.app-wrapper {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

/* ===== Фон — mobile-first ===== */
.watercolor-bg {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 100vw;          /* шире экрана — чтобы не было белых краёв при повороте */
  height: auto;
  max-height: none;
  z-index: 0;
  pointer-events: none;
  opacity: 0.6;          /* чуть ярче на мобилке */
}

.watercolor-bg img {
  width: 100%;
  height: auto;
  display: block;
  min-height: 100vh;     /* гарантируем что заполняет экран по вертикали */
  object-fit: cover;
}

/* Планшет+ */
@media (min-width: 768px) {
  .watercolor-bg {
    width: 100vw;
    opacity: 0.5;
  }
  .watercolor-bg img {
    min-height: auto;
    object-fit: contain;
  }
}

/* Десктоп */
@media (min-width: 1024px) {
  .watercolor-bg {
    width: 95vw;
    max-height: 100vh;
  }
}

/* остальное без изменений */
.snap-container {
  height: 100vh;
  overflow-y: scroll;
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
  position: relative;
  z-index: 1;
  scrollbar-width: none;
  -ms-overflow-style: none;
}
.snap-container::-webkit-scrollbar { display: none; }

.snap-section {
  height: 100vh;
  width: 100%;
  scroll-snap-align: start;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  position: relative;
}

.content-wrapper {
  width: 100%;
  max-width: 1200px;
  padding: 0 1.5rem;
  box-sizing: border-box;
}

@media (min-width: 768px) {
  .content-wrapper { padding: 0 3rem; }
}

/* точки */
.scroll-dots {
  position: fixed;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  z-index: 50;
}

@media (min-width: 768px) {
  .scroll-dots { right: 2rem; gap: 1rem; }
}

.dot {
  width: 24px;
  height: 24px;
  padding: 0;
  border: none;
  background: none;
  cursor: pointer;
  display: grid;
  place-items: center;
}

.dot-svg {
  width: 14px;
  height: 14px;
  transition: width .3s ease, height .3s ease, transform .3s ease;
}

.dot:hover .dot-svg { transform: scale(1.2); }

.dot.active .dot-svg {
  width: 22px;
  height: 22px;
}
</style>