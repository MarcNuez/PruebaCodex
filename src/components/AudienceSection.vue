<template>
  <section class="section audience-section">
    <ScrollDriftSection class="container audience-shell" direction="left">
      <RevealOnScroll>
        <SectionIntro
          eyebrow="Para quien es"
          title="Para quienes quieren cuidarse mejor, sin adoptar una identidad fitness."
          description="Una propuesta orientada a personas que valoran la salud preventiva, la fuerza funcional y la sencillez."
        />
      </RevealOnScroll>

      <div class="audience-list">
        <RevealOnScroll
          v-for="(item, index) in audiences"
          :key="item"
          :delay="`${index * 90}ms`"
        >
          <article class="audience-card">
            <span>{{ index + 1 }}</span>
            <p>{{ item }}</p>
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
  audiences: {
    type: Array,
    required: true,
  },
})
</script>
