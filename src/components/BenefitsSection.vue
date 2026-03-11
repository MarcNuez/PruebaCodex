<template>
  <section id="beneficios" class="section">
    <ScrollDriftSection class="container" direction="right">
      <RevealOnScroll>
        <SectionIntro
          eyebrow="Beneficios"
          title="Una propuesta creada para sentirse util, creible y facil de mantener."
          description="LaMatria se apoya en necesidades reales: conservar fuerza, mejorar la sensacion de energia y cuidar el cuerpo sin entrar en una narrativa extrema."
        />
      </RevealOnScroll>

      <div class="card-grid benefits-grid">
        <RevealOnScroll
          v-for="(benefit, index) in benefits"
          :key="benefit.title"
          :delay="`${index * 90}ms`"
        >
          <article class="feature-card">
            <span class="feature-pill">Beneficio {{ index + 1 }}</span>
            <h3>{{ benefit.title }}</h3>
            <p>{{ benefit.text }}</p>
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
  benefits: {
    type: Array,
    required: true,
  },
})
</script>
