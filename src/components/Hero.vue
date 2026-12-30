<template>
  <section class="snap-section" ref="sectionRef">
    <div class="content-wrapper hero-content" :class="{ visible: isVisible }">
      <div class="hero-badge handwritten" :class="hoverMap.badge">Студия развития детей</div>

      <h1>
        <span class="line" :class="hoverMap.l0">Раскрываем</span>
        <span class="line" :class="hoverMap.l1"><span class="cursive accent">таланты</span></span>
        <span class="line" :class="hoverMap.l2">ваших детей</span>
      </h1>

      <p class="description" :class="hoverMap.desc">Логопедия, вокал и развивашки — всё, что нужно для гармоничного роста</p>

      <button class="btn-primary">
        <svg class="btn-bg" viewBox="0 0 280 60" preserveAspectRatio="none">
          <defs>
            <filter id="brush" x="-10%" y="-20%" width="120%" height="140%">
              <feTurbulence type="fractalNoise" baseFrequency="0.02 0.06" numOctaves="3" result="noise"/>
              <feDisplacementMap in="SourceGraphic" in2="noise" scale="7"/>
            </filter>
          </defs>
          <rect class="brush-rect" width="280" height="60" rx="14" filter="url(#brush)"/>
        </svg>
        <span class="btn-text">Записаться на занятие</span>
        <svg class="arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
          <path d="M5 12h14M12 5l7 7-7 7"/>
        </svg>
      </button>
    </div>

    <div class="scribbles">
      <span v-for="(s, i) in scribbles" :key="i" :class="['scribble', s.cls]">
        <span class="scribble-inner" :style="innerStyle(i)" :class="{ appeared: isVisible }">
          {{ s.text }}
        </span>
      </span>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const sectionRef = ref(null)
const isVisible = ref(false)
let observer = null

const hoverAnims = ['hv-tilt', 'hv-lift', 'hv-grow', 'hv-wiggle', 'hv-slide', 'hv-tilt2']
const pick = () => hoverAnims[Math.floor(Math.random() * hoverAnims.length)]
const hoverMap = ref({})

const scribbles = [
  { text: 'с любовью ♡', cls: 's1' },
  { text: 'здесь и сейчас', cls: 's2' },
  { text: '★ важно!', cls: 's3' },
  { text: 'ура!', cls: 's4' },
  { text: 'для самых маленьких ♡', cls: 's5' },
  { text: '♡ ♡ ♡', cls: 's6' },
  { text: 'всё получится', cls: 's7' },
  { text: '✨', cls: 's8' },
  { text: 'попробуй!', cls: 's9' },
  { text: 'мы рядом ♡', cls: 's10' },
  { text: 'начни сегодня', cls: 's11' },
  { text: 'это весело!', cls: 's12' },
  { text: 'растём вместе', cls: 's13' },
  { text: '★', cls: 's14' },
  { text: 'открывай мир ♡', cls: 's15' },
  { text: 'мечтай!', cls: 's16' },
  { text: '♡', cls: 's17' },
  { text: 'вперёд!', cls: 's18' },
]

const params = scribbles.map(() => ({
  dur:   (4 + Math.random() * 4).toFixed(2),
  delay: (Math.random() * -6).toFixed(2),
  dist:  (3 + Math.random() * 5).toFixed(1),
}))

const innerStyle = (i) => ({
  '--dur':   `${params[i].dur}s`,
  '--delay': `${params[i].delay}s`,
  '--dist':  `${params[i].dist}px`,
  '--app-delay': `${i * 0.07}s`,
})

onMounted(() => {
  hoverMap.value = {
    badge: pick(), l0: pick(), l1: pick(), l2: pick(), desc: pick(),
  }

  observer = new IntersectionObserver(
    ([entry]) => { isVisible.value = entry.isIntersecting },
    { threshold: 0.2 }
  )
  if (sectionRef.value) observer.observe(sectionRef.value)
})

onBeforeUnmount(() => {
  if (observer) observer.disconnect()
})
</script>

<style scoped>
/* ===== Mobile-first базовые стили ===== */
.hero-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  position: relative;
  z-index: 2;
  opacity: 0;
  transform: translateY(18px);
  transition: opacity 0.7s ease, transform 0.7s ease;
  padding: 0 1rem;
}
.hero-content.visible { opacity: 1; transform: translateY(0); }

.hero-badge {
  font-family: 'Lapsus', 'Caveat', cursive;
  font-size: 1.1rem;
  color: #FF9EBB;
  margin-bottom: 1rem;
  font-weight: 700;
  transition: transform 0.35s ease;
  cursor: default;
}

h1 {
  font-family: 'Nunito', sans-serif;
  font-size: clamp(2.2rem, 10vw, 6.5rem);
  font-weight: 800;
  line-height: 1.05;
  margin: 0 0 1rem;
  color: #2D2D3F;
  letter-spacing: -0.02em;
}
h1 .line {
  display: block;
  transition: transform 0.35s ease;
  cursor: default;
}
h1 .accent {
  color: #FF9EBB;
  font-size: 1.1em;
  display: inline-block;
  transform: rotate(-2deg);
  font-family: 'Caveat', cursive;
  font-weight: 700;
  position: relative;
}
h1 .accent::after {
  content: '';
  position: absolute;
  bottom: -3px;
  left: -5%;
  width: 110%;
  height: 6px;
  border-radius: 4px;
  transform: rotate(-1deg);
  z-index: -1;
}

.description {
  font-size: 0.95rem;
  color: #2D2D3F;
  line-height: 1.45;
  margin: 0 0 1.8rem;
  font-weight: 600;
  max-width: 320px;
  transition: transform 0.35s ease;
  cursor: default;
}

.hv-tilt:hover  { transform: rotate(2deg); }
.hv-lift:hover  { transform: translateY(-4px); }
.hv-grow:hover  { transform: scale(1.05); }
.hv-wiggle:hover{ transform: rotate(-2deg) scale(1.02); }
.hv-slide:hover { transform: translateX(6px); }
.hv-tilt2:hover { transform: rotate(-3deg); }

.btn-primary {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.6rem;
  padding: 0.9rem 1.8rem;
  width: 100%;
  max-width: 280px;
  background: transparent;
  border: none;
  cursor: pointer;
  font-family: 'Nunito', sans-serif;
  transform: rotate(-1deg);
  transition: transform 0.3s ease;
}
.btn-bg { position: absolute; inset: 0; width: 100%; height: 100%; z-index: 0; overflow: visible; }
.brush-rect { fill: #FFE66D; transition: fill 0.3s ease; }
.btn-text, .arrow {
  position: relative; z-index: 1;
  color: #2D2D3F; font-weight: 700; font-size: 1rem;
  transition: color 0.3s ease;
}
.arrow { width: 16px; height: 16px; transition: transform 0.3s ease; }
.btn-primary:hover { transform: rotate(-1deg) translateY(-3px); }
.btn-primary:hover .brush-rect { fill: #FF9EBB; }
.btn-primary:hover .btn-text,
.btn-primary:hover .arrow { color: #FFFFFF; }
.btn-primary:hover .arrow { transform: translateX(4px); }
.btn-primary:active { transform: rotate(-1deg) translateY(0); }

/* ===== Заметки ===== */
.scribbles {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;  /* было 100vw */
  height: 100vh;
  pointer-events: none;
  z-index: 10;
  overflow: hidden;  /* добавлено */
}
.scribble {
  position: absolute;
  font-family: 'Lapsus', 'Caveat', cursive;
  font-weight: 700;
  white-space: nowrap;
  user-select: none;
}

.scribble-inner {
  display: inline-block;
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 0.5s ease, transform 0.5s ease;
  transition-delay: var(--app-delay, 0s);
  animation: scribble-float var(--dur, 5s) var(--delay, 0s) ease-in-out infinite;
}

.scribble-inner.appeared {
  opacity: 0.5;
  transform: translateY(0);
}

@keyframes scribble-float {
  0%, 100% { transform: translateY(0); }
  50%      { transform: translateY(calc(var(--dist, 4px) * -1)); }
}

/* ===== Мобильные позиции заметок (по умолчанию) ===== */
.scribble { display: none; }
.s1, .s4, .s7, .s9, .s12, .s13, .s16, .s18 { display: block; }

.s1  { top: 8vh;  left: 4vw;  transform: rotate(-12deg); color: #FF9EBB; font-size: 0.95rem; }
.s4  { top: 10vh; right: 4vw; transform: rotate(14deg);  color: #FFE66D; font-size: 1.1rem; }
.s7  { top: 35vh; left: 3vw;  transform: rotate(18deg);  color: #FF9EBB; font-size: 0.9rem; }
.s9  { bottom: 28vh; left: 4vw;  transform: rotate(10deg);  color: #FF9EBB; font-size: 1rem; }
.s12 { bottom: 18vh; right: 3vw; transform: rotate(-12deg); color: #FFE66D; font-size: 0.95rem; }
.s13 { bottom: 10vh; left: 5vw;  transform: rotate(-8deg);  color: #FF9EBB; font-size: 1rem; }
.s16 { bottom: 22vh; right: 5vw; transform: rotate(-14deg); color: #FFE66D; font-size: 0.9rem; }
.s18 { bottom: 6vh;  right: 4vw; transform: rotate(16deg);  color: #FFE66D; font-size: 0.95rem; }

/* ===== Горизонталка на мобилке (landscape, высота < 500px) ===== */
@media (max-height: 500px) and (orientation: landscape) {
  .hero-content {
    transform: scale(0.8);
    transform-origin: center center;
    padding: 0 2rem;
  }

  .hero-content.visible {
    transform: scale(0.8) translateY(0);
  }

  h1 {
    font-size: clamp(1.8rem, 6vw, 4rem);
    margin: 0 0 0.6rem;
  }

  .hero-badge {
    font-size: 1rem;
    margin-bottom: 0.6rem;
  }

  .description {
    font-size: 0.85rem;
    margin: 0 0 1rem;
    max-width: 400px;
  }

  .btn-primary {
    padding: 0.7rem 1.5rem;
    max-width: 240px;
  }

  .btn-text, .arrow { font-size: 0.9rem; }

  /* Заметки — только по краям, не мешают */
  .scribble { display: none; }
  .s1, .s4, .s13, .s18 { display: block; }

  .s1  { top: 5vh;  left: 2vw;  font-size: 0.85rem; }
  .s4  { top: 5vh;  right: 2vw; font-size: 0.95rem; }
  .s13 { bottom: 5vh; left: 2vw;  font-size: 0.9rem; }
  .s18 { bottom: 5vh; right: 2vw; font-size: 0.85rem; }
}

/* ===== Планшет (768px+) ===== */
@media (min-width: 768px) {
  .hero-content { padding: 0 2rem; }

  .hero-badge { font-size: 1.3rem; margin-bottom: 1.3rem; }

  h1 {
    font-size: clamp(2.8rem, 7vw, 6.5rem);
    margin-bottom: 1.3rem;
  }

  .description {
    font-size: 1.05rem;
    max-width: 420px;
    margin-bottom: 2.2rem;
  }

  .btn-primary {
    padding: 1rem 2.2rem;
    max-width: 300px;
  }
  .btn-text, .arrow { font-size: 1.05rem; }

  .scribble { display: block; }

  .scribble-inner.appeared {
    opacity: 0.6;
  }

  .s1  { top: 10vh; left: 8vw;  transform: rotate(-12deg); color: #FF9EBB; font-size: 1.3rem; }
  .s2  { top: 20vh; left: 5vw;  transform: rotate(8deg);   color: #FFE66D; font-size: 1rem; opacity: 0.8; }
  .s3  { top: 7vh;  left: 18vw; transform: rotate(-15deg); color: #FF9EBB; font-size: 1.1rem; }
  .s4  { top: 12vh; right: 8vw; transform: rotate(14deg);  color: #FFE66D; font-size: 1.4rem; }
  .s5  { top: 22vh; right: 5vw; transform: rotate(-10deg); color: #FF9EBB; font-size: 1.05rem; opacity: 0.8; }
  .s6  { top: 8vh;  right: 20vw;transform: rotate(12deg);  color: #FFE66D; font-size: 1.2rem; }
  .s7  { top: 38vh; left: 6vw;  transform: rotate(20deg);  color: #FF9EBB; font-size: 1.15rem; }
  .s8  { top: 52vh; left: 5vw;  transform: rotate(-14deg); color: #FFE66D; font-size: 1.4rem; opacity: 0.7; }
  .s9  { top: 68vh; left: 7vw;  transform: rotate(10deg);  color: #FF9EBB; font-size: 1.2rem; }
  .s10 { top: 42vh; right: 6vw; transform: rotate(-20deg); color: #FFE66D; font-size: 1.15rem; }
  .s11 { top: 58vh; right: 5vw; transform: rotate(16deg);  color: #FF9EBB; font-size: 1rem; opacity: 0.8; }
  .s12 { top: 72vh; right: 7vw; transform: rotate(-12deg); color: #FFE66D; font-size: 1.25rem; }
  .s13 { bottom: 22vh; left: 8vw;  transform: rotate(-8deg);  color: #FF9EBB; font-size: 1.2rem; }
  .s14 { bottom: 12vh; left: 6vw;  transform: rotate(14deg);  color: #FFE66D; font-size: 1.5rem; opacity: 0.7; }
  .s15 { bottom: 40vh; left: 5vw;  transform: rotate(-18deg); color: #FF9EBB; font-size: 1.05rem; }
  .s16 { bottom: 20vh; right: 8vw; transform: rotate(-16deg); color: #FFE66D; font-size: 1.25rem; }
  .s17 { bottom: 10vh; right: 18vw; transform: rotate(10deg);  color: #FF9EBB; font-size: 1.6rem; opacity: 0.7; }
  .s18 { bottom: 28vh; right: 5vw; transform: rotate(18deg);  color: #FFE66D; font-size: 1.15rem; }
}

/* ===== Большой десктоп (1024px+) ===== */
@media (min-width: 1024px) {
  h1 { font-size: clamp(3rem, 8vw, 6.5rem); }
  .description { font-size: 1.15rem; max-width: 500px; }
  .btn-primary { padding: 1.1rem 2.5rem; max-width: 320px; }
  .btn-text, .arrow { font-size: 1.1rem; }
}
</style>