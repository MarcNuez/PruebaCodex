<template>
  <section class="section">
    <ScrollDriftSection class="container" direction="left">
      <RevealOnScroll>
        <SectionIntro
          eyebrow="Comparativa"
          title="Una posicion propia entre el lenguaje fitness y el producto demasiado clinico."
          description="La marca se plantea como una categoria intermedia: wellness premium con criterio nutricional y lenguaje humano."
        />
      </RevealOnScroll>

      <div class="comparison-grid">
        <RevealOnScroll
          v-for="(item, index) in comparison"
          :key="item.title"
          :delay="`${index * 100}ms`"
        >
          <article class="comparison-card" :class="{ featured: item.featured }">
            <h3>{{ item.title }}</h3>
            <ul>
              <li v-for="point in item.items" :key="point">{{ point }}</li>
            </ul>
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
  comparison: {
    type: Array,
    required: true,
  },
})
</script>
