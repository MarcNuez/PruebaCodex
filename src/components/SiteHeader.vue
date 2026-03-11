<template>
  <header
    class="site-header"
    :class="`site-header--${activeHeaderLayout}`"
    :style="headerStyle"
  >
    <div class="container">
      <Transition name="header-layout" mode="out-in">
        <div :key="activeHeaderLayout" class="header-layout-shell">
          <div v-if="activeHeaderLayout === 'classic'" class="header-variant header-variant--classic">
            <div class="header-inner">
              <a href="#inicio" class="brand" @click="closeMenu">
                <img :src="brandMark" alt="LaMatria" class="brand-mark" />
                <span>LaMatria</span>
              </a>

              <nav class="desktop-nav" aria-label="Principal">
                <a v-for="item in items" :key="item.href" :href="item.href">{{ item.label }}</a>
              </nav>

              <div class="header-controls">
                <button
                  class="mobile-menu-button"
                  type="button"
                  :aria-expanded="String(isOpen)"
                  aria-label="Abrir menu"
                  @click="isOpen = !isOpen"
                >
                  <span />
                  <span />
                </button>

                <a href="#contacto" class="button button-primary header-cta">Quiero saber mas</a>
              </div>
            </div>
          </div>

          <div v-else-if="activeHeaderLayout === 'centered'" class="header-variant header-variant--centered">
            <div class="header-topline">
              <a href="#inicio" class="brand" @click="closeMenu">
                <img :src="brandMark" alt="LaMatria" class="brand-mark" />
                <span>LaMatria</span>
              </a>

              <div class="header-controls">
                <button
                  class="mobile-menu-button"
                  type="button"
                  :aria-expanded="String(isOpen)"
                  aria-label="Abrir menu"
                  @click="isOpen = !isOpen"
                >
                  <span />
                  <span />
                </button>
              </div>
            </div>

            <div class="header-mainline">
              <nav class="desktop-nav desktop-nav--centered" aria-label="Principal">
                <a v-for="item in items" :key="item.href" :href="item.href">{{ item.label }}</a>
              </nav>

              <a href="#contacto" class="button button-primary header-cta header-cta--wide">
                Quiero saber mas
              </a>
            </div>
          </div>

          <div v-else class="header-variant header-variant--immersive">
            <div class="header-topline">
              <a href="#inicio" class="brand" @click="closeMenu">
                <img :src="brandMark" alt="LaMatria" class="brand-mark" />
                <span>LaMatria</span>
              </a>

              <div class="header-controls header-controls--immersive">
                <button
                  class="mobile-menu-button"
                  type="button"
                  :aria-expanded="String(isOpen)"
                  aria-label="Abrir menu"
                  @click="isOpen = !isOpen"
                >
                  <span />
                  <span />
                </button>
              </div>
            </div>

            <div class="header-showcase">
              <nav class="desktop-nav desktop-nav--immersive" aria-label="Principal">
                <a v-for="item in items" :key="item.href" :href="item.href">{{ item.label }}</a>
              </nav>

              <a href="#contacto" class="button button-primary header-cta header-cta--hero">
                Quiero saber mas
              </a>
            </div>
          </div>
        </div>
      </Transition>

      <div v-if="isOpen" class="mobile-nav-shell">
        <nav class="mobile-nav" aria-label="Principal movil">
          <a
            v-for="item in items"
            :key="item.href"
            :href="item.href"
            @click="closeMenu"
          >
            {{ item.label }}
          </a>

          <a href="#contacto" class="button button-primary" @click="closeMenu">Quiero saber mas</a>
        </nav>
      </div>
    </div>
  </header>
</template>

<script setup>
import { computed, ref } from 'vue'
import brandMark from '@/assets/brand-mark.svg'

const props = defineProps({
  items: {
    type: Array,
    required: true,
  },
  activeHeaderLayout: {
    type: String,
    required: true,
  },
  headerImage: {
    type: String,
    default: '',
  },
})

const isOpen = ref(false)

const headerStyle = computed(() => ({
  '--header-cover-image': props.headerImage ? `url("${props.headerImage}")` : 'none',
}))

const closeMenu = () => {
  isOpen.value = false
}
</script>
