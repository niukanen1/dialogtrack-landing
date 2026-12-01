<script setup>
import { ref } from 'vue'
import { betaEmail, site, visibleFaq, withBase } from '../site.js'
import speech from '../speech-languages.json'

const props = defineProps({ lang: { type: String, required: true }, t: { type: Object, required: true } })
const demo = ref(speech.find(item => item.code === props.lang) ?? speech[0])
const media = (/** @type {string} */ name) => withBase('/product/' + name + '.webp')
const upcoming = [
  { icon: 'home', tone: 'blue' },
  { icon: 'mic', tone: 'indigo', art: 'dictation', width: 800, height: 556 },
  { icon: 'book', tone: 'orange', art: 'dictionary', width: 800, height: 556 },
  { icon: 'people', tone: 'green', art: 'people', width: 800, height: 556 },
  { icon: 'voice', tone: 'blue', art: 'live', width: 500, height: 379 },
]
const featureIcons = [
  { icon: 'record', tone: 'red' },
  { icon: 'voice', tone: 'blue' },
  { icon: 'book', tone: 'orange' },
]
const email = betaEmail(props.t.emailSubject)
</script>

<template>
  <main id="top">
    <section class="hero">
      <div class="page-width hero-grid">
        <div class="hero-copy">
          <p class="platform-tag"><span class="platform-dot" aria-hidden="true"></span>{{ t.heroTag }}</p>
          <h1>{{ t.h1a }} <span>{{ t.h1b }}</span></h1>
          <p class="hero-lead">{{ t.heroSub }}</p>
          <a class="button button-primary" :href="email">{{ t.cta }} <span class="button-arrow" aria-hidden="true">↗</span></a>
          <p class="hero-fact">{{ t.heroFact }}</p>
        </div>

        <figure class="hero-figure">
          <div class="hero-stage">
            <img class="hero-shot" :src="media('home')" :alt="t.heroAlt" width="1180" height="820" fetchpriority="high">
          </div>
          <figcaption class="preview-caption"><span aria-hidden="true"></span>{{ t.preview }} · {{ t.soon }}</figcaption>
        </figure>
      </div>
    </section>

    <section id="how" class="page-width section-space">
      <p class="section-label">{{ t.release }}</p>
      <h2 class="section-title">{{ t.howH2 }}</h2>
      <div class="feature-grid">
        <article v-for="(card, index) in t.features" :key="card.title" class="feature-card">
          <span :class="['tile-icon', 'tone-' + featureIcons[index].tone, 'icon-' + featureIcons[index].icon]" aria-hidden="true"><i></i></span>
          <div>
            <h3>{{ card.title }}</h3>
            <p>{{ card.text }}</p>
          </div>
        </article>
      </div>
    </section>

    <section id="archive" class="page-width section-space">
      <div class="archive-panel">
        <div class="archive-copy">
          <h2 class="section-title">{{ t.archiveH2 }}</h2>
          <p>{{ t.archiveText }}</p>
          <div class="release-note">
            <p class="section-label">{{ t.release }}</p>
            <p>{{ t.releaseNote }}</p>
          </div>
        </div>
        <figure class="archive-figure">
          <div class="archive-stage">
            <img :src="media('archive')" :alt="t.archiveAlt" width="1180" height="820" loading="lazy">
          </div>
          <figcaption class="preview-caption"><span aria-hidden="true"></span>{{ t.preview }} · {{ t.soon }}</figcaption>
        </figure>
      </div>
    </section>

    <section id="languages" class="page-width section-space language-section">
      <h2 class="section-title">{{ t.langH2 }}</h2>
      <p class="section-lead">{{ t.langSub }}</p>
      <div class="language-grid">
        <ul class="speech-list" :aria-label="t.langPickAria">
          <li v-for="item in speech" :key="item.code">
            <button type="button" class="speech-chip" :lang="item.code" :aria-pressed="item.code === demo.code" @click="demo = item">{{ item.name }}</button>
          </li>
        </ul>
        <div class="language-example">
          <div aria-live="polite" class="caption-demo">
            <div class="sample-heading">
              <span>{{ t.sampleLabel }}</span>
              <span :lang="demo.code">{{ demo.code.toUpperCase() }}</span>
            </div>
            <p :lang="demo.code">{{ demo.sample }}</p>
          </div>
          <div class="translation-note">
            <span class="translation-pair" aria-hidden="true">EN ↔ RU</span>
            <div>
              <h3>{{ t.trTitle }}</h3>
              <p>{{ t.trText }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="next" class="roadmap section-space">
      <div class="page-width">
        <h2 class="section-title">{{ t.nextH2 }}</h2>
        <p class="section-lead">{{ t.nextSub }}</p>
        <div class="roadmap-grid">
          <article v-for="(card, index) in t.upcoming" :key="card.title" :class="['roadmap-card', 'roadmap-' + upcoming[index].icon]">
            <div class="roadmap-copy">
              <div class="roadmap-top">
                <span :class="['tile-icon', 'tone-' + upcoming[index].tone, 'icon-' + upcoming[index].icon]" aria-hidden="true"><i></i></span>
                <span class="status-tag">{{ t.soon }}</span>
              </div>
              <h3>{{ card.title }}</h3>
              <p>{{ card.text }}</p>
            </div>
            <div v-if="upcoming[index].art" class="roadmap-art">
              <img :src="media(upcoming[index].art || '')" :alt="card.alt" :width="upcoming[index].width" :height="upcoming[index].height" loading="lazy">
            </div>
          </article>
        </div>
      </div>
    </section>

    <section v-if="site.features.pricing" id="pricing" class="page-width section-space">
      <h2 class="section-title">{{ t.priceTitle }}</h2>
      <p class="section-lead">{{ t.pricePlaceholder }}</p>
    </section>

    <section id="faq" class="page-width section-space faq">
      <h2 class="section-title">{{ t.faqH2 }}</h2>
      <div class="faq-list">
        <details v-for="question in visibleFaq(t.faq)" :key="question.q">
          <summary>{{ question.q }}<span aria-hidden="true" class="faq-plus">+</span></summary>
          <p>{{ question.a }}</p>
        </details>
      </div>
    </section>

    <section id="beta" class="page-width section-space">
      <div class="contact-panel">
        <div>
          <h2 class="section-title">{{ t.contactH2 }}</h2>
          <p class="section-lead">{{ t.contactText }}</p>
        </div>
        <div class="contact-action">
          <a class="button button-primary" :href="email">{{ t.cta }} <span class="button-arrow" aria-hidden="true">↗</span></a>
          <a class="contact-email" :href="'mailto:' + site.email">{{ site.email }}</a>
        </div>
      </div>
    </section>
  </main>
</template>
