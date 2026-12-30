<script setup>
import Main from './Main.vue'
</script>

<template>
  <Main />
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

@font-face {
  font-family: 'Lapsus';
  src: url('/fonts/Lapsus-Regular.woff2') format('woff2');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
@font-face {
  font-family: 'Lapsus';
  src: url('/fonts/Lapsus-Bold.woff2') format('woff2');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

html, body {
  font-family: 'Nunito', sans-serif;
  color: #2D2D3F;
  background-color: #FFFFFF;
  overflow: hidden;
  height: 100vh;
  width: 100vw;
  -webkit-font-smoothing: antialiased;
}

.handwritten {
  font-family: 'Lapsus', 'Caveat', cursive;
}

.cursive {
  font-family: 'Caveat', cursive;
}

/* Глобальный сброс горизонтального скролла */
html, body {
  overflow-x: hidden;
  width: 100%;
  margin: 0;
  padding: 0;
}

.app-wrapper {
  overflow-x: hidden;
}

.snap-container {
  overflow-x: hidden;
}

.snap-section {
  overflow-x: hidden;
}
</style>