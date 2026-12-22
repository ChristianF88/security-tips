<script setup>
// Language switch (DE / EN / IT), shown on every slide of decks whose headmatter sets `langSwitch: true`.
// The choice is kept for all slides and across reloads; text is marked with lang="de|en|it" and hidden by CSS.
import { computed, ref, watchEffect } from 'vue'
import { useNav } from '@slidev/client'

const LANGS = ['de', 'en', 'it']
const { slides } = useNav()
const enabled = computed(() => !!slides.value?.[0]?.meta?.slide?.frontmatter?.langSwitch)
const saved = typeof localStorage !== 'undefined' ? localStorage.getItem('deck-lang') : null
const lang = ref(LANGS.includes(saved) ? saved : 'de')

watchEffect(() => {
  if (typeof document === 'undefined') return
  if (enabled.value) document.documentElement.dataset.deckLang = lang.value
  else delete document.documentElement.dataset.deckLang
  try { localStorage.setItem('deck-lang', lang.value) } catch {}
})
</script>

<template>
  <div v-if="enabled" class="lang-switch" @click.stop @keydown.stop>
    <button v-for="l in LANGS" :key="l" type="button" :class="{ on: l === lang }" :aria-pressed="l === lang" @click="lang = l">{{ l.toUpperCase() }}</button>
  </div>
</template>
