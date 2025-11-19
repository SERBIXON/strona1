<script setup lang="ts">
import { availableLocales, loadLanguageAsync } from '~/modules/i18n'

const { t, locale } = useI18n()

async function toggleLocales() {
  const locales = availableLocales
  const newLocale = locales[(locales.indexOf(locale.value) + 1) % locales.length]
  await loadLanguageAsync(newLocale)
  locale.value = newLocale
}
</script>

<template>
  <nav class="menu" style="position: fixed; top: 0; left: 0; right: 0; z-index: 999;" flex="~ gap-5" absolute top-0 mt-6 justify-right text-2xl>
    <div class="menu-left" style="display:flex; gap:0.75rem; align-items:center;">
      <RouterLink icon-btn to="/" :title="t('button.home')">
        <div i-carbon-campsite />
      </RouterLink>

      <button icon-btn :title="t('button.toggle_dark')" @click="toggleDark()">
        <div i="carbon-sun dark:carbon-moon" />
      </button>

      <a icon-btn :title="t('button.toggle_langs')" @click="toggleLocales()">
        <div i-carbon-language />
      </a>

      <RouterLink icon-btn to="/about" :title="t('button.about')" data-test-id="about">
        <div i-carbon-dicom-overlay />
      </RouterLink>

      <a icon-btn rel="noreferrer" href="https://github.com/antfu/vitesse" target="_blank" title="GitHub">
        <div i-carbon-logo-github />
      </a>
    </div>

    <!-- Tekstowe linki po prawej stronie -->
    <div class="menu-right">
      <RouterLink class="text-btn" to="/artykuly">
        Artykuły
      </RouterLink>
      <RouterLink class="text-btn" to="/podstrona2">
        Podstrona 2
      </RouterLink>
      <RouterLink class="text-btn" to="/podstrona3">
        Podstrona 3
      </RouterLink>
    </div>

    <h1 class="archDom">
      usługi marketingowe
    </h1>
  </nav>
</template>
