<template>
  <div class="app-shell">
    <ControlPanel
      :themes="themeOptions"
      :active-theme="activeTheme"
      :scroll-animations="scrollAnimationOptions"
      :active-scroll-animation="activeScrollAnimation"
      :header-layouts="headerLayoutOptions"
      :active-header-layout="activeHeaderLayout"
      :hero-layouts="heroLayoutOptions"
      :active-hero-layout="activeHeroLayout"
      :views="viewOptions"
      :active-view="activeView"
      :show-home-layout-controls="activeView === 'home'"
      :show-wellness-animation-controls="activeView === 'wellness'"
      @theme-change="setTheme"
      @scroll-animation-change="setScrollAnimation"
      @header-layout-change="setHeaderLayout"
      @hero-layout-change="setHeroLayout"
      @view-change="setView"
    />

    <Transition name="view-fade" mode="out-in">
      <HomeView
        v-if="activeView === 'home'"
        key="home"
        :active-header-layout="activeHeaderLayout"
        :active-hero-layout="activeHeroLayout"
      />
      <WellnessLandingView
        v-else
        key="wellness"
        :scroll-animation="activeScrollAnimation"
      />
    </Transition>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import ControlPanel from '@/components/ControlPanel.vue'
import { themeOptions } from '@/data/siteContent'
import HomeView from '@/views/HomeView.vue'
import WellnessLandingView from '@/views/WellnessLandingView.vue'

const defaultTheme = 'lamatria'
const defaultHeaderLayout = 'classic'
const defaultHeroLayout = 'split'
const defaultView = 'home'
const defaultScrollAnimation = 'soft-slide'

const activeTheme = ref(defaultTheme)
const activeHeaderLayout = ref(defaultHeaderLayout)
const activeHeroLayout = ref(defaultHeroLayout)
const activeView = ref(defaultView)
const activeScrollAnimation = ref(defaultScrollAnimation)

const headerLayoutOptions = [
  { value: 'classic', label: 'Barra compacta' },
  { value: 'centered', label: 'Composicion centrada' },
  { value: 'immersive', label: 'Imagen completa' },
]

const heroLayoutOptions = [
  { value: 'split', label: 'Editorial' },
  { value: 'center-stage', label: 'Centro limpio' },
  { value: 'gallery', label: 'Galeria' },
  { value: 'immersive', label: 'Portada' },
  { value: 'stacked', label: 'Tarjetas' },
]

const viewOptions = [
  { value: 'home', label: 'Base actual' },
  { value: 'wellness', label: 'Landing 46-60' },
]

const scrollAnimationOptions = [
  { value: 'soft-slide', label: 'Deslizamiento' },
  { value: 'fade', label: 'Fundido suave' },
  { value: 'depth', label: 'Profundidad' },
  { value: 'lift', label: 'Elevacion' },
]

const isValidTheme = (theme) => themeOptions.some((option) => option.value === theme)
const isValidHeaderLayout = (layout) => headerLayoutOptions.some((option) => option.value === layout)
const isValidHeroLayout = (layout) => heroLayoutOptions.some((option) => option.value === layout)
const isValidView = (view) => viewOptions.some((option) => option.value === view)
const isValidScrollAnimation = (animation) => scrollAnimationOptions.some((option) => option.value === animation)

const setTheme = (theme) => {
  const nextTheme = isValidTheme(theme) ? theme : defaultTheme

  activeTheme.value = nextTheme
  document.documentElement.dataset.theme = nextTheme
  window.localStorage.setItem('lamatria-theme', nextTheme)
}

const setHeaderLayout = (layout) => {
  const nextLayout = isValidHeaderLayout(layout) ? layout : defaultHeaderLayout

  activeHeaderLayout.value = nextLayout
  window.localStorage.setItem('lamatria-header-layout', nextLayout)
}

const setHeroLayout = (layout) => {
  const nextLayout = isValidHeroLayout(layout) ? layout : defaultHeroLayout

  activeHeroLayout.value = nextLayout
  window.localStorage.setItem('lamatria-hero-layout', nextLayout)
}

const setView = (view) => {
  const nextView = isValidView(view) ? view : defaultView

  activeView.value = nextView
  window.localStorage.setItem('lamatria-active-view', nextView)
}

const setScrollAnimation = (animation) => {
  const nextAnimation = isValidScrollAnimation(animation) ? animation : defaultScrollAnimation

  activeScrollAnimation.value = nextAnimation
  window.localStorage.setItem('lamatria-scroll-animation', nextAnimation)
}

onMounted(() => {
  setTheme(window.localStorage.getItem('lamatria-theme') || defaultTheme)
  setScrollAnimation(window.localStorage.getItem('lamatria-scroll-animation') || defaultScrollAnimation)
  setHeaderLayout(window.localStorage.getItem('lamatria-header-layout') || defaultHeaderLayout)
  setHeroLayout(window.localStorage.getItem('lamatria-hero-layout') || defaultHeroLayout)
  setView(window.localStorage.getItem('lamatria-active-view') || defaultView)
})
</script>

<style scoped>
.view-fade-enter-active,
.view-fade-leave-active {
  transition: opacity 260ms ease, transform 300ms ease;
}

.view-fade-enter-from,
.view-fade-leave-to {
  opacity: 0;
  transform: translateY(14px);
}
</style>
