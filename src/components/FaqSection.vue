<template>
  <section id="faq" class="section faq-section">
    <ScrollDriftSection class="container" direction="right">
      <RevealOnScroll>
        <SectionIntro
          eyebrow="Preguntas frecuentes"
          title="Respuestas claras para objeciones reales."
          description="Todo el tono de esta seccion esta orientado a reducir friccion y aumentar confianza."
        />
      </RevealOnScroll>

      <div class="faq-list">
        <RevealOnScroll
          v-for="(faq, index) in faqs"
          :key="faq.question"
          :delay="`${index * 70}ms`"
        >
          <details class="faq-item">
            <summary>{{ faq.question }}</summary>
            <p>{{ faq.answer }}</p>
          </details>
        </RevealOnScroll>
      </div>
    </ScrollDriftSection>
  </section>
</template>

<script setup>
import RevealOnScroll from '@/components/RevealOnScroll.vue'
import ScrollDriftSection from '@/components/ScrollDriftSection.vue'
import SectionIntro from '@/components/SectionIntro.vue'

defineProps({
  faqs: {
    type: Array,
    required: true,
  },
})
</script>
