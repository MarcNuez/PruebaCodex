<template>
  <aside class="control-panel" aria-label="Panel de visualizacion">
    <p class="control-panel-title">Vista</p>

    <label class="control-panel-field" for="control-theme-select">
      <span>Tono</span>
      <select
        id="control-theme-select"
        :value="activeTheme"
        @change="emit('theme-change', $event.target.value)"
      >
        <option v-for="theme in themes" :key="theme.value" :value="theme.value">
          {{ theme.label }}
        </option>
      </select>
    </label>

    <label
      v-if="showWellnessAnimationControls"
      class="control-panel-field"
      for="control-animation-select"
    >
      <span>Scroll</span>
      <select
        id="control-animation-select"
        :value="activeScrollAnimation"
        @change="emit('scroll-animation-change', $event.target.value)"
      >
        <option v-for="animation in scrollAnimations" :key="animation.value" :value="animation.value">
          {{ animation.label }}
        </option>
      </select>
    </label>

    <template v-if="showHomeLayoutControls">
      <label class="control-panel-field" for="control-header-select">
        <span>Header</span>
        <select
          id="control-header-select"
          :value="activeHeaderLayout"
          @change="emit('header-layout-change', $event.target.value)"
        >
          <option v-for="layout in headerLayouts" :key="layout.value" :value="layout.value">
            {{ layout.label }}
          </option>
        </select>
      </label>

      <label class="control-panel-field" for="control-hero-select">
        <span>Principal</span>
        <select
          id="control-hero-select"
          :value="activeHeroLayout"
          @change="emit('hero-layout-change', $event.target.value)"
        >
          <option v-for="layout in heroLayouts" :key="layout.value" :value="layout.value">
            {{ layout.label }}
          </option>
        </select>
      </label>
    </template>

    <label class="control-panel-field" for="control-view-select">
      <span>Pagina</span>
      <select
        id="control-view-select"
        :value="activeView"
        @change="emit('view-change', $event.target.value)"
      >
        <option v-for="view in views" :key="view.value" :value="view.value">
          {{ view.label }}
        </option>
      </select>
    </label>
  </aside>
</template>

<script setup>
defineProps({
  themes: {
    type: Array,
    required: true,
  },
  activeTheme: {
    type: String,
    required: true,
  },
  scrollAnimations: {
    type: Array,
    required: true,
  },
  activeScrollAnimation: {
    type: String,
    required: true,
  },
  headerLayouts: {
    type: Array,
    required: true,
  },
  activeHeaderLayout: {
    type: String,
    required: true,
  },
  heroLayouts: {
    type: Array,
    required: true,
  },
  activeHeroLayout: {
    type: String,
    required: true,
  },
  views: {
    type: Array,
    required: true,
  },
  activeView: {
    type: String,
    required: true,
  },
  showHomeLayoutControls: {
    type: Boolean,
    default: true,
  },
  showWellnessAnimationControls: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits([
  'theme-change',
  'scroll-animation-change',
  'header-layout-change',
  'hero-layout-change',
  'view-change',
])
</script>
