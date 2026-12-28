<script setup>
import { ref, onMounted, onUnmounted, watch, nextTick } from 'vue'
import RoughBox from './RoughBox.vue'

const props = defineProps({
  isOpen: Boolean,
  card: Object,
})

const emit = defineEmits(['close'])

const isAnimating = ref(false)

/* размеры окна для обводки, чтобы не вылезала */
const winW = ref(typeof window !== 'undefined' ? window.innerWidth : 520)
const winH = ref(typeof window !== 'undefined' ? window.innerHeight : 420)

const updateSize = () => {
  winW.value = window.innerWidth
  winH.value = window.innerHeight
}

const icons = {
  chat: `<path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>`,
  music: `<path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/>`,
  star: `<polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>`,
  palette: `<circle cx="13.5" cy="6.5" r=".5" fill="currentColor"/><circle cx="17.5" cy="10.5" r=".5" fill="currentColor"/><circle cx="8.5" cy="7.5" r=".5" fill="currentColor"/><circle cx="6.5" cy="12.5" r=".5" fill="currentColor"/><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10c.926 0 1.648-.746 1.648-1.688 0-.437-.18-.835-.437-1.125-.29-.289-.438-.652-.438-1.125a1.64 1.64 0 0 1 1.668-1.668h1.996c3.051 0 5.555-2.503 5.555-5.554C21.965 6.012 17.461 2 12 2z"/>`,
  book: `<path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/>`,
}

const close = () => {
  isAnimating.value = false
  emit('close')
}

const handleEsc = (e) => {
  if (e.key === 'Escape') close()
}

onMounted(() => {
  window.addEventListener('resize', updateSize)
  window.addEventListener('orientationchange', updateSize)
})

onUnmounted(() => {
  window.removeEventListener('resize', updateSize)
  window.removeEventListener('orientationchange', updateSize)
  document.removeEventListener('keydown', handleEsc)
  document.body.style.overflow = ''
})

watch(() => props.isOpen, async (val) => {
  if (val) {
    updateSize()
    document.addEventListener('keydown', handleEsc)
    document.body.style.overflow = 'hidden'
    await nextTick()
    requestAnimationFrame(() => {
      isAnimating.value = true
    })
  } else {
    document.removeEventListener('keydown', handleEsc)
    document.body.style.overflow = ''
  }
})
</script>

<template>
  <Transition name="modal">
    <div v-if="isOpen" class="modal-overlay">
      <div class="modal-card" :class="{ expanded: isAnimating }">
        <!-- белый мазок во весь экран -->
        <svg class="modal-bg" viewBox="0 0 100 100" preserveAspectRatio="none">
          <defs>
            <filter id="modal-brush" x="-5%" y="-5%" width="110%" height="110%">
              <feTurbulence type="fractalNoise" baseFrequency="0.02 0.06" numOctaves="3" result="noise"/>
              <feDisplacementMap in="SourceGraphic" in2="noise" scale="6"/>
            </filter>
          </defs>
          <rect
            class="modal-rect"
            x="2" y="2" width="96" height="96"
            rx="3"
            fill="rgba(255,255,255,0.97)"
            filter="url(#modal-brush)"
          />
        </svg>

        <!-- обводка по реальным размерам окна -->
        <RoughBox
          class="modal-border"
          :width="winW"
          :height="winH"
          :seed="999"
          :roughness="1.5"
          :bowing="1.2"
          :stroke="card?.color"
          :stroke-width="3"
          fill="none"
          :radius="16"
        />

        <div class="tape" :style="{ background: card?.color }"></div>

        <button class="close-btn" @click="close">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
            <path d="M18 6L6 18M6 6l12 12"/>
          </svg>
        </button>

        <div class="modal-content">
          <div class="modal-header">
            <svg class="modal-icon" viewBox="0 0 24 24" fill="none" :stroke="card?.color" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path v-html="icons[card?.icon]" />
            </svg>
            <div class="modal-title-wrap">
              <span class="modal-num">{{ card?.num }}</span>
              <h2>{{ card?.title }}</h2>
            </div>
          </div>

          <p class="modal-desc">{{ card?.desc }}</p>

          <div class="modal-details">
            <div class="detail">
              <span class="detail-label">Возраст</span>
              <span class="detail-value">{{ card?.age }}</span>
            </div>
            <div class="detail">
              <span class="detail-label">Длительность</span>
              <span class="detail-value">{{ card?.duration }}</span>
            </div>
            <div class="detail">
              <span class="detail-label">Группа</span>
              <span class="detail-value">{{ card?.group }}</span>
            </div>
          </div>

          <button class="modal-cta" :style="{ background: card?.color }">
            Записаться на занятие
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </Transition>
</template>

<style scoped>
/* ===== оверлей во весь экран ===== */
.modal-overlay {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(45, 45, 63, 0.35);
  backdrop-filter: blur(8px);
}

/* ===== карточка на весь экран ===== */
.modal-card {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transform: scale(0.96);
  transition: opacity 0.4s ease, transform 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
  z-index: 101;
}
.modal-card.expanded {
  opacity: 1;
  transform: scale(1);
}

/* белый мазок растянут на весь экран */
.modal-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  overflow: visible;
}
.modal-rect {
  transition: opacity 0.4s ease;
  opacity: 0.97;
}

/* обводка поверх мазка, размеры = окно */
.modal-border {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  pointer-events: none;
  opacity: 0;
  transition: opacity 0.5s ease 0.15s;
}
.modal-card.expanded .modal-border { opacity: 1; }

/* скотч сверху по центру */
.tape {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%) rotate(-1.5deg);
  width: 80px;
  height: 30px;
  opacity: 0.85;
  border-radius: 0 0 4px 4px;
  z-index: 5;
}

/* крестик — единственный способ закрыть */
.close-btn {
  position: absolute;
  top: 18px;
  right: 18px;
  width: 44px;
  height: 44px;
  border: none;
  background: rgba(255, 255, 255, 0.7);
  border-radius: 50%;
  cursor: pointer;
  display: grid;
  place-items: center;
  color: #2D2D3F;
  z-index: 6;
  backdrop-filter: blur(4px);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  opacity: 0;
  transition: opacity 0.3s ease 0.3s, transform 0.3s ease, background 0.3s ease;
}
.modal-card.expanded .close-btn { opacity: 1; }
.close-btn:hover { background: #fff; transform: rotate(90deg); }
.close-btn svg { width: 20px; height: 20px; }

/* ===== контент по центру, колонкой ===== */
.modal-content {
  position: relative;
  z-index: 2;
  width: 100%;
  max-width: 520px;
  padding: 0 2rem;
  display: flex;
  flex-direction: column;
  opacity: 0;
  transform: translateY(15px);
  transition: opacity 0.4s ease 0.2s, transform 0.4s ease 0.2s;
}
.modal-card.expanded .modal-content {
  opacity: 1;
  transform: translateY(0);
}

.modal-header {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  margin-bottom: 1rem;
}
.modal-icon { width: 60px; height: 60px; flex-shrink: 0; }
.modal-title-wrap { display: flex; flex-direction: column; gap: 2px; }
.modal-num {
  font-family: 'Nunito', sans-serif;
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--modal-color);
  letter-spacing: 0.05em;
}
.modal-header h2 {
  font-family: 'Nunito', sans-serif;
  font-size: 2rem;
  font-weight: 800;
  color: #2D2D3F;
  margin: 0;
  line-height: 1.2;
}
.modal-desc {
  font-size: 1.05rem;
  color: #4A4A6A;
  line-height: 1.55;
  margin: 0 0 1.8rem;
  font-weight: 500;
}
.modal-details {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}
.detail { display: flex; flex-direction: column; gap: 3px; flex: 1 1 calc(33% - 1rem); }
.detail-label {
  font-size: 0.75rem;
  color: #8A8AA0;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
.detail-value {
  font-family: 'Nunito', sans-serif;
  font-size: 1.05rem;
  font-weight: 700;
  color: #2D2D3F;
}
.modal-cta {
  align-self: flex-start;
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  padding: 1rem 2rem;
  border: none;
  border-radius: 14px;
  color: #fff;
  font-family: 'Nunito', sans-serif;
  font-size: 1.05rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
}
.modal-cta svg { width: 18px; height: 18px; transition: transform 0.3s ease; }
.modal-cta:hover { transform: translateY(-2px); filter: brightness(1.1); }
.modal-cta:hover svg { transform: translateX(4px); }

/* ===== анимация оверлея ===== */
.modal-enter-active { transition: opacity 0.3s ease; }
.modal-leave-active { transition: opacity 0.25s ease; }
.modal-enter-from,
.modal-leave-to { opacity: 0; }

/* ===== мобилка портрет ===== */
@media (max-width: 767px) and (orientation: portrait) {
  .modal-content { padding: 0 1.4rem; }
  .modal-icon { width: 48px; height: 48px; }
  .modal-header h2 { font-size: 1.6rem; }
  .modal-desc { font-size: 0.95rem; margin-bottom: 1.4rem; }
  .modal-details { gap: 0.8rem; margin-bottom: 1.5rem; }
  .detail { flex: 1 1 calc(50% - 0.4rem); }
  .detail:last-child { flex: 1 1 100%; }
  .modal-cta { width: 100%; justify-content: center; padding-bottom: calc(1rem + env(safe-area-inset-bottom, 0)); }
  .tape { width: 70px; height: 26px; }
  .close-btn { top: 14px; right: 14px; width: 40px; height: 40px; }
}

/* ===== мобилка landscape ===== */
@media (max-height: 500px) and (orientation: landscape) {
  .modal-content { max-width: 640px; padding: 0 1.5rem; }
  .modal-header { margin-bottom: 0.5rem; gap: 0.9rem; }
  .modal-icon { width: 44px; height: 44px; }
  .modal-header h2 { font-size: 1.4rem; }
  .modal-desc { font-size: 0.9rem; margin-bottom: 1rem; }
  .modal-details { gap: 1rem; margin-bottom: 1.2rem; }
  .detail { flex: 1; }
  .detail-label { font-size: 0.68rem; }
  .detail-value { font-size: 0.9rem; }
  .modal-cta { padding: 0.75rem 1.5rem; font-size: 0.95rem; }
  .tape { width: 66px; height: 24px; }
  .close-btn { top: 12px; right: 12px; width: 38px; height: 38px; }
}
</style>