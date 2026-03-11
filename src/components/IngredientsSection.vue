<template>
  <section id="ingredientes" class="section">
    <ScrollDriftSection class="container" direction="right">
      <RevealOnScroll>
        <SectionIntro
          eyebrow="Ingredientes y confianza"
          title="Ciencia comprensible, formulacion limpia y una experiencia amable."
          description="Esta seccion esta planteada para reducir objeciones y construir confianza desde la transparencia."
        />
      </RevealOnScroll>

      <div class="two-column-grid ingredients-layout">
        <div class="stack-list">
          <RevealOnScroll
            v-for="(pillar, index) in pillars"
            :key="pillar.title"
            :delay="`${index * 80}ms`"
          >
            <article class="trust-card">
              <h3>{{ pillar.title }}</h3>
              <p>{{ pillar.text }}</p>
            </article>
          </RevealOnScroll>
        </div>

        <div class="ingredients-panel">
          <RevealOnScroll
            v-for="(ingredient, index) in ingredients"
            :key="ingredient.name"
            :delay="`${120 + index * 80}ms`"
          >
            <article class="ingredient-row">
              <h3>{{ ingredient.name }}</h3>
              <p>{{ ingredient.benefit }}</p>
            </article>
          </RevealOnScroll>
        </div>
      </div>
    </ScrollDriftSection>
  </section>
</template>

<script setup>
import RevealOnScroll from '@/components/RevealOnScroll.vue'
import ScrollDriftSection from '@/components/ScrollDriftSection.vue'
import SectionIntro from '@/components/SectionIntro.vue'

defineProps({
  pillars: {
    type: Array,
    required: true,
  },
  ingredients: {
    type: Array,
    required: true,
  },
})
</script>
