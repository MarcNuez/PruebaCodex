<template>
  <div ref="element" class="scroll-drift" :style="driftStyle">
    <slot />
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const props = defineProps({
  direction: {
    type: String,
    default: 'right',
  },
  distance: {
    type: Number,
    default: 34,
  },
})

const element = ref(null)
const offset = ref(0)

let ticking = false
let handleScroll = null
let handleResize = null
let mediaQuery = null

const canAnimate = () => {
  if (typeof window === 'undefined') return false
  return window.innerWidth >= 900 && !mediaQuery?.matches
}

const updateOffset = () => {
  ticking = false

  if (!element.value || !canAnimate()) {
    offset.value = 0
    return
  }

  const rect = element.value.getBoundingClientRect()
  const viewportCenter = window.innerHeight / 2
  const elementCenter = rect.top + rect.height / 2
  const progress = Math.max(-1, Math.min(1, (viewportCenter - elementCenter) / window.innerHeight))
  const directionFactor = props.direction === 'left' ? -1 : 1

  offset.value = progress * props.distance * directionFactor
}

const requestUpdate = () => {
  if (!ticking) {
    ticking = true
    window.requestAnimationFrame(updateOffset)
  }
}

const driftStyle = computed(() => ({
  transform: `translate3d(${offset.value}px, 0, 0)`,
}))

onMounted(() => {
  mediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  handleScroll = () => requestUpdate()
  handleResize = () => requestUpdate()

  window.addEventListener('scroll', handleScroll, { passive: true })
  window.addEventListener('resize', handleResize)
  mediaQuery.addEventListener('change', handleResize)

  requestUpdate()
})

onBeforeUnmount(() => {
  if (handleScroll) window.removeEventListener('scroll', handleScroll)
  if (handleResize) window.removeEventListener('resize', handleResize)
  if (mediaQuery && handleResize) mediaQuery.removeEventListener('change', handleResize)
})
</script>
