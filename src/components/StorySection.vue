<template>
  <section class="section story-section">
    <ScrollDriftSection class="container two-column-grid story-grid" direction="left">
      <RevealOnScroll>
        <div>
          <SectionIntro
            :eyebrow="problem.eyebrow"
            :title="problem.title"
            :description="problem.intro"
          />

          <div class="story-points">
            <article
              v-for="(point, index) in problem.points"
              :key="point.title"
              class="story-point"
            >
              <span class="story-point-index">0{{ index + 1 }}</span>
              <div>
                <h3>{{ point.title }}</h3>
                <p>{{ point.text }}</p>
              </div>
            </article>
          </div>
        </div>
      </RevealOnScroll>

      <RevealOnScroll delay="140ms">
        <div class="story-visual">
          <img :src="problem.image" :alt="problem.imageAlt" />
        </div>
      </RevealOnScroll>
    </ScrollDriftSection>
  </section>
</template>

<script setup>
import RevealOnScroll from '@/components/RevealOnScroll.vue'
import ScrollDriftSection from '@/components/ScrollDriftSection.vue'
import SectionIntro from '@/components/SectionIntro.vue'

defineProps({
  problem: {
    type: Object,
    required: true,
  },
})
</script>
