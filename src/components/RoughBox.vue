<script setup>
import { ref, onMounted, watch } from 'vue'
import rough from 'roughjs'

const props = defineProps({
  width: { type: Number, default: 300 },
  height: { type: Number, default: 200 },
  seed: { type: Number, default: 1 },
  roughness: { type: Number, default: 1.5 },
  bowing: { type: Number, default: 1 },
  stroke: { type: String, default: '#2D2D3F' },
  strokeWidth: { type: Number, default: 2 },
  fill: { type: String, default: 'rgba(255,255,255,0.85)' },
  fillStyle: { type: String, default: 'solid' },
  radius: { type: Number, default: 8 },
})

const svgRef = ref(null)

const draw = () => {
  if (!svgRef.value) return
  const rc = rough.svg(svgRef.value)
  svgRef.value.innerHTML = ''
  
  const node = rc.rectangle(4, 4, props.width - 8, props.height - 8, {
    seed: props.seed,
    roughness: props.roughness,
    bowing: props.bowing,
    stroke: props.stroke,
    strokeWidth: props.strokeWidth,
    fill: props.fill,
    fillStyle: props.fillStyle,
    strokeLineJoin: 'round',
  })
  svgRef.value.appendChild(node)
}

onMounted(draw)
watch(() => [props.width, props.height, props.seed], draw)
</script>

<template>
  <svg 
    ref="svgRef" 
    :width="width" 
    :height="height"
    style="display: block;"
  />
</template>