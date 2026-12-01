<script setup>
import LanguageMenu from './LanguageMenu.vue'
import { pagePath, withBase } from '../site.js'
defineProps({ lang: { type: String, required: true }, page: { type: String, required: true }, t: { type: Object, required: true } })
</script>

<template>
  <header class="dt-header">
    <div class="page-width header-inner">
      <a :href="page === 'home' ? '#top' : pagePath(lang)" class="brand">
        <img :src="withBase('/favicon.svg')" width="34" height="34" alt="">
        <span class="wordmark">DialogTrack</span>
      </a>
      <nav v-if="page === 'home'" class="dt-nav" :aria-label="t.navAria">
        <a href="#how">{{ t.navHow }}</a>
        <a href="#languages">{{ t.navLang }}</a>
        <a href="#next">{{ t.navNext }}</a>
        <a href="#faq">{{ t.navFaq }}</a>
      </nav>
      <a v-else :href="pagePath(lang)" class="home-link">{{ t.home }}</a>
      <LanguageMenu :lang="lang" :page="page" :label="t.langAria" />
    </div>
  </header>
</template>
