<template>
  <section class="section final-cta-section">
    <ScrollDriftSection class="container" direction="left" :distance="28">
      <RevealOnScroll>
        <div class="final-cta-card">
          <p class="section-eyebrow">Cierre</p>
          <h2>{{ cta.title }}</h2>
          <p>{{ cta.text }}</p>
          <div class="hero-actions">
            <a :href="cta.primary.href" class="button button-primary">{{ cta.primary.label }}</a>
            <a :href="cta.secondary.href" class="button button-secondary">{{ cta.secondary.label }}</a>
          </div>
        </div>
      </RevealOnScroll>
    </ScrollDriftSection>
  </section>
</template>

<script setup>
import RevealOnScroll from '@/components/RevealOnScroll.vue'
import ScrollDriftSection from '@/components/ScrollDriftSection.vue'

defineProps({
  cta: {
    type: Object,
    required: true,
  },
})
</script>
