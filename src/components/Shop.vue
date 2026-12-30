<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import RoughBox from './RoughBox.vue'
import Modal from './Modal.vue'

const cards = [
  {
    num: '01',
    title: 'Логопед',
    desc: 'Постановка речи и коррекция звукопроизношения в игровой форме',
    icon: 'chat',
    color: '#E91E8C',
    rotation: -2,
    deco: 'star',
    age: 'от 3 до 7 лет',
    duration: '45 минут',
    group: 'до 6 человек',
  },
  {
    num: '02',
    title: 'Детский вокал',
    desc: 'Развитие музыкального слуха, ритма и уверенности в себе',
    icon: 'music',
    color: '#5B6ABF',
    rotation: 1.5,
    deco: 'note',
    age: 'от 5 до 12 лет',
    duration: '60 минут',
    group: 'до 8 человек',
  },
  {
    num: '03',
    title: 'Развивашки',
    desc: 'Комплексные занятия для гармоничного развития мышления',
    icon: 'star',
    color: '#26A69A',
    rotation: -1,
    deco: 'sparkle',
    age: 'от 2 до 5 лет',
    duration: '40 минут',
    group: 'до 5 человек',
  },
  {
    num: '04',
    title: 'Арт-студия',
    desc: 'Рисование, лепка и творческие проекты для самых маленьких',
    icon: 'palette',
    color: '#FF9EBB',
    rotation: 2.5,
    deco: 'heart',
    age: 'от 3 до 10 лет',
    duration: '50 минут',
    group: 'до 7 человек',
  },
  {
    num: '05',
    title: 'Подготовка к школе',
    desc: 'Чтение, счёт и письмо — всё, что нужно перед первым классом',
    icon: 'book',
    color: '#FFE66D',
    rotation: -1.5,
    deco: 'star',
    age: 'от 5 до 7 лет',
    duration: '60 минут',
    group: 'до 6 человек',
  },
]

const activeCard = ref(null)
const cardRect = ref(null)

const openModal = (card, event) => {
  const el = event.currentTarget
  const rect = el.getBoundingClientRect()
  cardRect.value = {
    top: rect.top,
    left: rect.left,
    width: rect.width,
    height: rect.height,
  }
  activeCard.value = card
}

const closeModal = () => {
  activeCard.value = null
  cardRect.value = null
}

const icons = {
  chat: `<path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>`,
  music: `<path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/>`,
  star: `<polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>`,
  palette: `<circle cx="13.5" cy="6.5" r=".5" fill="currentColor"/><circle cx="17.5" cy="10.5" r=".5" fill="currentColor"/><circle cx="8.5" cy="7.5" r=".5" fill="currentColor"/><circle cx="6.5" cy="12.5" r=".5" fill="currentColor"/><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10c.926 0 1.648-.746 1.648-1.688 0-.437-.18-.835-.437-1.125-.29-.289-.438-.652-.438-1.125a1.64 1.64 0 0 1 1.668-1.668h1.996c3.051 0 5.555-2.503 5.555-5.554C21.965 6.012 17.461 2 12 2z"/>`,
  book: `<path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/>`,
}

const decos = {
  star: `<path d="M12 2l2 6h6l-5 4 2 6-5-4-5 4 2-6-5-4h6z"/>`,
  note: `<path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/>`,
  sparkle: `<path d="M12 2l1.5 6.5L20 10l-6.5 1.5L12 18l-1.5-6.5L4 10l6.5-1.5z"/>`,
  heart: `<path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/>`,
}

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
    <div class="content-wrapper shop-content">
      <div class="shop-header" :class="{ visible: isVisible }">
        <div class="handwritten shop-badge">Направления</div>
        <h2 class="section-title">пять путей к развитию</h2>
        <p class="header-sub handwritten">выбери своё ✦</p>
      </div>

      <div class="cards-grid">
        <div
          v-for="(card, i) in cards"
          :key="i"
          class="brush-card"
          :class="{ visible: isVisible }"
          :style="{
            '--card-rotation': `${card.rotation}deg`,
            '--card-color': card.color,
            '--delay': `${i * 0.08}s`,
          }"
          @click="(e) => openModal(card, e)"
        >
          <svg class="brush-bg" viewBox="0 0 300 260" preserveAspectRatio="none">
            <defs>
              <filter :id="`brush-${i}`" x="-10%" y="-20%" width="120%" height="140%">
                <feTurbulence type="fractalNoise" baseFrequency="0.02 0.06" numOctaves="3" result="noise"/>
                <feDisplacementMap in="SourceGraphic" in2="noise" scale="8"/>
              </filter>
            </defs>
            <rect
              class="brush-rect"
              width="300"
              height="260"
              rx="12"
              fill="rgba(255,255,255,0.95)"
              :filter="`url(#brush-${i})`"
            />
          </svg>

          <RoughBox
            class="rough-border"
            :width="300"
            :height="260"
            :seed="card.seed || i + 100"
            :roughness="1.5"
            :bowing="1.2"
            :stroke="card.color"
            :stroke-width="2.5"
            fill="none"
            :radius="12"
          />

          <div class="tape" :style="{ background: card.color }"></div>

          <svg class="deco-icon" viewBox="0 0 24 24" :style="{ color: card.color }">
            <path v-html="decos[card.deco]" />
          </svg>

          <div class="stamp">{{ card.num }}</div>

          <div class="card-content">
            <svg class="card-icon" viewBox="0 0 24 24" fill="none" :stroke="card.color" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path v-html="icons[card.icon]" />
            </svg>
            <h3>{{ card.title }}</h3>
            <p>{{ card.desc }}</p>
            <span class="card-link">подробнее →</span>
          </div>
        </div>
      </div>
    </div>

    <Modal
      :is-open="activeCard !== null"
      :card="activeCard"
      :start-rect="cardRect"
      @close="closeModal"
    />
  </section>
</template>

<style scoped>
.shop-content {
  display: flex;
  flex-direction: column;
  height: 100%;
  padding-top: 0.8rem;
  padding-bottom: 1rem;
}

/* ===== Шапка ===== */
.shop-header {
  display: flex;
  flex-direction: row;
  align-items: baseline;
  justify-content: center;
  flex-wrap: wrap;
  gap: 0.7rem;
  margin-bottom: 0.8rem;
  opacity: 0;
  transform: translateY(-20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.shop-header.visible { opacity: 1; transform: translateY(0); }

.shop-badge {
  font-family: 'Lapsus', 'Caveat', cursive;
  font-size: 2.2rem;
  color: #FF9EBB;
  font-weight: 700;
}

.section-title {
  font-family: 'Nunito', sans-serif;
  font-size: clamp(3.5rem, 6vw, 5.5rem);
  font-weight: 900;
  color: #2D2D3F;
  margin: 0;
  line-height: 1.1;
  letter-spacing: -0.02em;
}

.header-sub {
  font-family: 'Caveat', cursive;
  font-size: 2.1rem;
  color: #4A4A6A;
  margin: 0;
  font-weight: 700;
}

/* ===== Сетка карточек ===== */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(2, 1fr);
  gap: 1rem;
  flex: 1;
  align-items: center;
  justify-items: center;
  max-height: calc(100vh - 180px);
  width: 100%;
  overflow: hidden;
}

.brush-card {
  position: relative;
  width: 100%;
  max-width: 300px;
  height: 250px;
  cursor: pointer;
  transform: rotate(var(--card-rotation));
  opacity: 0;
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
  transition-delay: var(--delay, 0s);
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.08));
}
.brush-card.visible { opacity: 1; }
.brush-card:hover {
  transform: rotate(0deg) translateY(-10px) scale(1.03);
  z-index: 10;
  filter: drop-shadow(0 8px 20px rgba(0, 0, 0, 0.12));
}

.brush-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  transition: transform 0.5s ease;
  overflow: visible;
}
.brush-card:hover .brush-bg { transform: scale(1.05); }

.brush-rect { transition: opacity 0.4s ease; opacity: 0.95; }
.brush-card:hover .brush-rect { opacity: 1; }

.rough-border {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 1;
  opacity: 0;
  transition: opacity 0.5s ease, transform 0.5s ease;
  pointer-events: none;
}
.brush-card:hover .rough-border { opacity: 1; transform: scale(1.02); }

.tape {
  position: absolute;
  top: -12px;
  left: 50%;
  transform: translateX(-50%) rotate(-2deg);
  width: 60px;
  height: 24px;
  opacity: 0.7;
  border-radius: 2px;
  transition: all 0.4s ease;
  z-index: 3;
}
.brush-card:hover .tape {
  transform: translateX(-50%) rotate(0deg) translateY(-3px);
  opacity: 0.9;
  width: 70px;
}

.deco-icon {
  position: absolute;
  top: 15px;
  right: 15px;
  width: 28px;
  height: 28px;
  opacity: 0.3;
  transition: all 0.4s ease;
  z-index: 2;
}
.brush-card:hover .deco-icon { opacity: 0.6; transform: scale(1.3) rotate(15deg); }

.stamp {
  position: absolute;
  bottom: 15px;
  right: 15px;
  font-family: 'Nunito', sans-serif;
  font-size: 4rem;
  font-weight: 900;
  color: var(--card-color);
  opacity: 0.12;
  line-height: 1;
  z-index: 1;
  transition: all 0.4s ease;
}
.brush-card:hover .stamp { opacity: 0.22; transform: scale(1.1) rotate(-10deg); }

.card-content {
  position: relative;
  z-index: 2;
  height: 100%;
  padding: 1.5rem 1.5rem 1.2rem;
  display: flex;
  flex-direction: column;
  color: #2D2D3F;
  overflow: hidden;
}

.card-icon {
  width: 44px;
  height: 44px;
  margin-bottom: 0.5rem;
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  flex-shrink: 0;
}
.brush-card:hover .card-icon { transform: scale(1.15) rotate(-8deg); }

.card-content h3 {
  font-family: 'Nunito', sans-serif;
  font-size: 2.3rem;
  font-weight: 800;
  color: #2D2D3F;
  margin: 0 0 0.3rem;
  line-height: 1.2;
}

.card-content p {
  font-size: 2rem;
  color: #4A4A6A;
  line-height: 1.4;
  margin: 0 0 0.5rem;
  flex: 1;
  font-weight: 600;
}

.card-link {
  text-decoration: none;
  color: var(--card-color);
  font-size: 0.9rem;
  font-weight: 700;
  transition: transform 0.3s ease;
  align-self: flex-start;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}
.brush-card:hover .card-link { transform: translateX(6px); }

/* ===== Планшет ===== */
@media (max-width: 1024px) {
  .cards-grid {
    grid-template-columns: repeat(2, 1fr);
    grid-template-rows: repeat(3, 1fr);
    gap: 1rem;
  }
  .brush-card { max-width: 260px; height: 210px; }
  .card-content h3 { font-size: 1.15rem; margin-bottom: 0.25rem; }
  .card-content p { font-size: 0.8rem; margin-bottom: 0.4rem; }
  .card-icon { width: 38px; height: 38px; margin-bottom: 0.4rem; }
  .stamp { font-size: 2.5rem; }
}

/* ===== Мобилка портрет ===== */
@media (max-width: 767px) and (orientation: portrait) {
  .shop-content { padding: 0.6rem 1.25rem 0.8rem; }

  .shop-header { margin-bottom: 0.6rem; gap: 0.5rem; }
  .shop-badge { font-size: 1.05rem; }
  .section-title { font-size: clamp(1.8rem, 7vw, 2.4rem); }
  .header-sub { font-size: 1rem; }

  .cards-grid {
    grid-template-columns: repeat(2, 1fr);
    grid-template-rows: repeat(3, 1fr);
    gap: 0.6rem;
    max-height: calc(100vh - 130px);
  }

  .brush-card {
    max-width: 100%;
    height: 180px;
    transform: rotate(0deg);
  }
  .brush-card:hover { transform: rotate(0deg) scale(1.02); }
  .brush-card:active { transform: rotate(0deg) scale(0.97); }

  .rough-border { display: none; }

  .card-content { padding: 0.9rem 0.9rem 0.7rem; }
  .card-icon { width: 28px; height: 28px; margin-bottom: 0.4rem; }
  .card-content h3 { font-size: 1.05rem; margin-bottom: 0.25rem; line-height: 1.2; }
  .card-content p {
    font-size: 0.82rem;
    line-height: 1.35;
    margin-bottom: 0.4rem;
    flex: 0 1 auto;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .card-link { font-size: 0.82rem; }

  .tape { top: -7px; width: 40px; height: 15px; }
  .brush-card:hover .tape { width: 46px; }
  .deco-icon { top: 8px; right: 8px; width: 18px; height: 18px; }
  .stamp { bottom: 7px; right: 8px; font-size: 1.9rem; }
}

/* ===== Мобилка landscape ===== */
@media (max-height: 500px) and (orientation: landscape) {
  .shop-content {
    padding-top: 0.4rem;
    padding-bottom: 0.4rem;
    transform: scale(0.88);
    transform-origin: center center;
  }

  .shop-header { margin-bottom: 0.4rem; gap: 0.6rem; flex-shrink: 0; }
  .shop-badge { font-size: 1rem; }
  .section-title { font-size: clamp(1.4rem, 3.5vw, 2rem); }
  .header-sub { font-size: 0.95rem; }

  .cards-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(2, 1fr);
    gap: 0.7rem;
    max-height: none;
    flex: 1;
    align-items: center;
    justify-items: center;
    overflow: visible;
  }

  .brush-card {
    max-width: 220px;
    height: 160px;
    transform: rotate(0deg);
  }
  .brush-card:hover { transform: rotate(0deg) scale(1.02); }
  .brush-card:active { transform: rotate(0deg) scale(0.97); }

  .rough-border { display: none; }

  .card-content { padding: 0.9rem 0.9rem 0.7rem; }
  .card-icon { width: 28px; height: 28px; margin-bottom: 0.35rem; }
  .card-content h3 { font-size: 0.95rem; margin-bottom: 0.25rem; }
  .card-content p {
    font-size: 0.78rem;
    line-height: 1.3;
    margin-bottom: 0.35rem;
    flex: 0 1 auto;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .card-link { font-size: 0.78rem; }

  .tape { top: -7px; width: 38px; height: 15px; }
  .deco-icon { top: 7px; right: 7px; width: 17px; height: 17px; }
  .stamp { bottom: 6px; right: 7px; font-size: 1.8rem; }
}
</style>