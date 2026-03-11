<template>
  <section
    id="inicio"
    class="hero-section section"
    :class="`hero-section--${activeLayout}`"
    :style="heroStyle"
  >
    <div class="container">
      <Transition name="hero-layout" mode="out-in">
        <ScrollDriftSection :key="activeLayout" class="hero-layout-shell" direction="right" :distance="26">
          <div v-if="activeLayout === 'split'" class="hero-layout hero-layout--split">
            <div class="hero-grid">
              <RevealOnScroll delay="80ms">
                <div class="hero-copy">
                  <p class="section-eyebrow">{{ hero.eyebrow }}</p>
                  <h1>{{ hero.title }}</h1>
                  <p class="hero-description">{{ hero.description }}</p>

                  <div class="hero-actions">
                    <a :href="hero.primaryCta.href" class="button button-primary">{{ hero.primaryCta.label }}</a>
                    <a :href="hero.secondaryCta.href" class="button button-secondary">{{ hero.secondaryCta.label }}</a>
                  </div>

                  <ul class="hero-highlights">
                    <li v-for="highlight in highlights" :key="highlight">{{ highlight }}</li>
                  </ul>
                </div>
              </RevealOnScroll>

              <RevealOnScroll delay="180ms">
                <div class="hero-visual">
                  <div class="hero-card">
                    <img :src="hero.image" :alt="hero.imageAlt" />
                    <div class="hero-card-content">
                      <span class="product-tag">Formula limpia</span>
                      <h3>Proteina para fuerza y bienestar diario</h3>
                      <p>{{ hero.note }}</p>
                    </div>
                  </div>
                </div>
              </RevealOnScroll>
            </div>

            <div class="hero-stats">
              <RevealOnScroll
                v-for="(item, index) in stats"
                :key="`split-${item.label}`"
                :delay="`${120 + index * 100}ms`"
              >
                <article class="stat-card">
                  <strong>{{ item.value }}</strong>
                  <span>{{ item.label }}</span>
                </article>
              </RevealOnScroll>
            </div>
          </div>

          <div v-else-if="activeLayout === 'center-stage'" class="hero-layout hero-layout--center-stage">
            <RevealOnScroll delay="80ms">
              <div class="hero-center-copy">
                <p class="section-eyebrow">{{ hero.eyebrow }}</p>
                <h1>{{ hero.title }}</h1>
                <p class="hero-description hero-description--centered">{{ hero.description }}</p>

                <div class="hero-actions hero-actions--centered">
                  <a :href="hero.primaryCta.href" class="button button-primary">{{ hero.primaryCta.label }}</a>
                  <a :href="hero.secondaryCta.href" class="button button-secondary">{{ hero.secondaryCta.label }}</a>
                </div>
              </div>
            </RevealOnScroll>

            <div class="hero-stats hero-stats--wide">
              <RevealOnScroll
                v-for="(item, index) in stats"
                :key="`center-${item.label}`"
                :delay="`${120 + index * 100}ms`"
              >
                <article class="stat-card stat-card--centered">
                  <strong>{{ item.value }}</strong>
                  <span>{{ item.label }}</span>
                </article>
              </RevealOnScroll>
            </div>

            <div class="hero-center-bottom">
              <RevealOnScroll delay="220ms">
                <div class="hero-wide-visual">
                  <img :src="hero.image" :alt="hero.imageAlt" />
                </div>
              </RevealOnScroll>

              <RevealOnScroll delay="260ms">
                <div class="hero-note-card">
                  <span class="product-tag">Ritual diario</span>
                  <p>{{ hero.note }}</p>
                  <ul class="hero-highlights hero-highlights--compact">
                    <li v-for="highlight in highlights" :key="`center-highlight-${highlight}`">{{ highlight }}</li>
                  </ul>
                </div>
              </RevealOnScroll>
            </div>
          </div>

          <div v-else-if="activeLayout === 'gallery'" class="hero-layout hero-layout--gallery">
            <div class="hero-gallery-grid">
              <RevealOnScroll delay="90ms">
                <div class="hero-gallery-visual">
                  <div class="hero-card hero-card--tall">
                    <img :src="hero.image" :alt="hero.imageAlt" />
                  </div>

                  <div class="hero-gallery-stats">
                    <article v-for="item in stats" :key="`gallery-${item.label}`" class="stat-card stat-card--compact">
                      <strong>{{ item.value }}</strong>
                      <span>{{ item.label }}</span>
                    </article>
                  </div>
                </div>
              </RevealOnScroll>

              <RevealOnScroll delay="170ms">
                <div class="hero-copy hero-copy--gallery">
                  <p class="section-eyebrow">{{ hero.eyebrow }}</p>
                  <h1>{{ hero.title }}</h1>
                  <p class="hero-description">{{ hero.description }}</p>

                  <div class="hero-actions">
                    <a :href="hero.primaryCta.href" class="button button-primary">{{ hero.primaryCta.label }}</a>
                    <a :href="hero.secondaryCta.href" class="button button-secondary">{{ hero.secondaryCta.label }}</a>
                  </div>

                  <div class="hero-note-card hero-note-card--inline">
                    <span class="product-tag">Bienestar premium</span>
                    <p>{{ hero.note }}</p>
                  </div>

                  <ul class="hero-highlights hero-highlights--gallery">
                    <li v-for="highlight in highlights" :key="`gallery-highlight-${highlight}`">{{ highlight }}</li>
                  </ul>
                </div>
              </RevealOnScroll>
            </div>
          </div>

          <div v-else-if="activeLayout === 'immersive'" class="hero-layout hero-layout--immersive">
            <RevealOnScroll delay="60ms">
              <div class="hero-immersive-copy">
                <p class="section-eyebrow section-eyebrow--light">{{ hero.eyebrow }}</p>
                <h1>{{ hero.title }}</h1>
                <p class="hero-description hero-description--light">{{ hero.description }}</p>

                <div class="hero-actions hero-actions--centered">
                  <a :href="hero.primaryCta.href" class="button button-primary">{{ hero.primaryCta.label }}</a>
                  <a :href="hero.secondaryCta.href" class="button button-secondary button-secondary--light">{{ hero.secondaryCta.label }}</a>
                </div>

                <div class="hero-pill-row">
                  <span v-for="highlight in highlights" :key="`immersive-${highlight}`" class="feature-pill feature-pill--light">
                    {{ highlight }}
                  </span>
                </div>
              </div>
            </RevealOnScroll>

            <div class="hero-stats hero-stats--immersive">
              <RevealOnScroll
                v-for="(item, index) in stats"
                :key="`immersive-stat-${item.label}`"
                :delay="`${120 + index * 100}ms`"
              >
                <article class="stat-card stat-card--light">
                  <strong>{{ item.value }}</strong>
                  <span>{{ item.label }}</span>
                </article>
              </RevealOnScroll>
            </div>
          </div>

          <div v-else class="hero-layout hero-layout--stacked">
            <div class="hero-stack-grid">
              <RevealOnScroll delay="80ms">
                <div class="hero-copy-card">
                  <p class="section-eyebrow">{{ hero.eyebrow }}</p>
                  <h1>{{ hero.title }}</h1>
                  <p class="hero-description">{{ hero.description }}</p>

                  <div class="hero-actions">
                    <a :href="hero.primaryCta.href" class="button button-primary">{{ hero.primaryCta.label }}</a>
                    <a :href="hero.secondaryCta.href" class="button button-secondary">{{ hero.secondaryCta.label }}</a>
                  </div>
                </div>
              </RevealOnScroll>

              <RevealOnScroll delay="160ms">
                <div class="hero-card hero-card--stacked-image">
                  <img :src="hero.image" :alt="hero.imageAlt" />
                  <div class="hero-card-content">
                    <span class="product-tag">Diseno sereno</span>
                    <p>{{ hero.note }}</p>
                  </div>
                </div>
              </RevealOnScroll>

              <RevealOnScroll delay="220ms">
                <div class="hero-side-rail">
                  <ul class="hero-highlights hero-highlights--rail">
                    <li v-for="highlight in highlights" :key="`stacked-highlight-${highlight}`">{{ highlight }}</li>
                  </ul>

                  <div class="hero-rail-stats">
                    <article v-for="item in stats" :key="`stacked-stat-${item.label}`" class="stat-card stat-card--compact">
                      <strong>{{ item.value }}</strong>
                      <span>{{ item.label }}</span>
                    </article>
                  </div>
                </div>
              </RevealOnScroll>
            </div>
          </div>
        </ScrollDriftSection>
      </Transition>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'
import RevealOnScroll from '@/components/RevealOnScroll.vue'
import ScrollDriftSection from '@/components/ScrollDriftSection.vue'

const props = defineProps({
  hero: {
    type: Object,
    required: true,
  },
  stats: {
    type: Array,
    required: true,
  },
  highlights: {
    type: Array,
    required: true,
  },
  activeLayout: {
    type: String,
    required: true,
  },
})

const heroStyle = computed(() => ({
  '--hero-cover-image': props.hero.image ? `url("${props.hero.image}")` : 'none',
}))
</script>
