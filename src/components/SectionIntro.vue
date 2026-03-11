<template>
  <div class="section-intro">
    <p v-if="eyebrow" class="section-eyebrow">{{ eyebrow }}</p>
    <h2>{{ title }}</h2>
    <p v-if="description" class="section-description">{{ description }}</p>
  </div>
</template>

<script setup>
defineProps({
  eyebrow: String,
  title: {
    type: String,
    required: true,
  },
  description: String,
})
</script>
