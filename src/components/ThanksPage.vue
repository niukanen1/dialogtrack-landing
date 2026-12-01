<script setup>
import { site } from '../site.js'
defineProps({ t: { type: Object, required: true } })
</script>

<template>
  <main class="page-width section-space thanks-main">
    <h1 class="section-title">{{ t.h1 }}</h1>
    <p class="section-lead">{{ t.lead }}</p>
    <a class="contact-email" :href="'mailto:' + site.email">{{ site.email }}</a>
  </main>
</template>
