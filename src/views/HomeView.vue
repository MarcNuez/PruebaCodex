<template>
  <div class="page-shell">
    <SiteHeader
      :items="navigation"
      :active-header-layout="activeHeaderLayout"
      :header-image="hero.image"
    />
    <main>
      <HeroSection
        :hero="hero"
        :stats="heroStats"
        :highlights="heroHighlights"
        :active-layout="activeHeroLayout"
      />
      <StorySection :problem="problem" />
      <BenefitsSection :benefits="benefits" />
      <HowItWorksSection :steps="howItWorks" />
      <IngredientsSection :pillars="trustPillars" :ingredients="ingredients" />
      <AudienceSection :audiences="audiences" />
      <TestimonialsSection :testimonials="testimonials" />
      <ComparisonSection :comparison="comparison" />
      <FaqSection :faqs="faqs" />
      <FinalCtaSection :cta="finalCta" />
      <ContactSection :options="contactOptions" />
    </main>
    <SiteFooter :navigation="navigation" :footer="footer" />
  </div>
</template>

<script setup>
import SiteHeader from '@/components/SiteHeader.vue'
import HeroSection from '@/components/HeroSection.vue'
import StorySection from '@/components/StorySection.vue'
import BenefitsSection from '@/components/BenefitsSection.vue'
import HowItWorksSection from '@/components/HowItWorksSection.vue'
import IngredientsSection from '@/components/IngredientsSection.vue'
import AudienceSection from '@/components/AudienceSection.vue'
import TestimonialsSection from '@/components/TestimonialsSection.vue'
import ComparisonSection from '@/components/ComparisonSection.vue'
import FaqSection from '@/components/FaqSection.vue'
import FinalCtaSection from '@/components/FinalCtaSection.vue'
import ContactSection from '@/components/ContactSection.vue'
import SiteFooter from '@/components/SiteFooter.vue'
import {
  navigation,
  hero,
  heroStats,
  heroHighlights,
  problem,
  benefits,
  howItWorks,
  trustPillars,
  ingredients,
  audiences,
  testimonials,
  comparison,
  faqs,
  finalCta,
  contactOptions,
  footer,
} from '@/data/siteContent'

defineProps({
  activeHeaderLayout: {
    type: String,
    required: true,
  },
  activeHeroLayout: {
    type: String,
    required: true,
  },
})
</script>
