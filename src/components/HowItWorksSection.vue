<template>
  <section id="como-funciona" class="section tinted-section">
    <ScrollDriftSection class="container" direction="left">
      <RevealOnScroll>
        <SectionIntro
          eyebrow="Como funciona"
          title="Menos complejidad. Mas claridad para acompanar tu rutina."
          description="No necesitas aprender un lenguaje nuevo ni reorganizar tu vida. Solo un apoyo diario con sentido."
        />
      </RevealOnScroll>

      <div class="steps-grid">
        <RevealOnScroll
          v-for="(step, index) in steps"
          :key="step.step"
          :delay="`${index * 100}ms`"
        >
          <article class="step-card">
            <span class="step-number">{{ step.step }}</span>
            <h3>{{ step.title }}</h3>
            <p>{{ step.text }}</p>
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
  steps: {
    type: Array,
    required: true,
  },
})
</script>
