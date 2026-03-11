<template>
  <section id="testimonios" class="section tinted-section">
    <ScrollDriftSection class="container" direction="right">
      <RevealOnScroll>
        <SectionIntro
          eyebrow="Testimonios"
          title="Historias cercanas, sin exageracion y con una mejora mas creible."
          description="Ejemplos de copy testimonial para la landing. Sustituir por testimonios reales cuando el producto entre en validacion comercial."
        />
      </RevealOnScroll>

      <div class="card-grid testimonials-grid">
        <RevealOnScroll
          v-for="(testimonial, index) in testimonials"
          :key="testimonial.name"
          :delay="`${index * 100}ms`"
        >
          <article class="testimonial-card">
            <p class="testimonial-quote">"{{ testimonial.quote }}"</p>
            <div class="testimonial-meta">
              <strong>{{ testimonial.name }}</strong>
              <span>{{ testimonial.role }}</span>
            </div>
          </article>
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
  testimonials: {
    type: Array,
    required: true,
  },
})
</script>
