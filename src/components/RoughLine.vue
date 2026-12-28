<script setup>
import { ref, onMounted } from 'vue'
import rough from 'roughjs'

const props = defineProps({
  width: { type: Number, default: 400 },
  stroke: { type: String, default: '#2D2D3F' },
  strokeWidth: { type: Number, default: 2 },
  seed: { type: Number, default: 1 },
})

const svgRef = ref(null)

onMounted(() => {
  if (!svgRef.value) return
  const rc = rough.svg(svgRef.value)
  const node = rc.line(0, 10, props.width, 10, {
    seed: props.seed,
    roughness: 2,
    bowing: 2,
    stroke: props.stroke,
    strokeWidth: props.strokeWidth,
  })
  svgRef.value.appendChild(node)
})
</script>

<template>
  <svg ref="svgRef" :width="width" height="20" style="display: block;" />
</template>