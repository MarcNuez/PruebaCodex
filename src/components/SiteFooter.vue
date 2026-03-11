<template>
  <footer class="site-footer">
    <div class="container footer-grid">
      <div>
        <a href="#inicio" class="brand footer-brand">
          <img :src="brandMark" alt="LaMatria" class="brand-mark" />
          <span>LaMatria</span>
        </a>
        <p class="footer-claim">{{ footer.claim }}</p>
      </div>

      <div>
        <h3>Enlaces</h3>
        <nav class="footer-links">
          <a v-for="item in navigation" :key="item.href" :href="item.href">{{ item.label }}</a>
        </nav>
      </div>

      <div>
        <h3>Contacto</h3>
        <a :href="`mailto:${footer.email}`">{{ footer.email }}</a>
        <a :href="`tel:${footer.phone}`">{{ footer.phone }}</a>
        <div class="footer-social">
          <a v-for="network in footer.social" :key="network" href="#contacto">{{ network }}</a>
        </div>
      </div>

      <div>
        <h3>Legal</h3>
        <div class="footer-links">
          <a v-for="item in footer.legal" :key="item" href="#">{{ item }}</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import brandMark from '@/assets/brand-mark.svg'

defineProps({
  navigation: {
    type: Array,
    required: true,
  },
  footer: {
    type: Object,
    required: true,
  },
})
</script>
