<script setup lang="ts">
defineOptions({
  name: 'IndexPage',
})
const { t } = useI18n()
useHead({
  title: () => t('button.home'),
})
</script>

<template>
  <meta name="keywords" content="Usługi reklamowe">

  <!-- BLOK 1: HERO / INTRO -->
  <section class="hero">
    <div class="hero-content">
      <h1>Agencja Reklamowa</h1>

      <img src="C:\Users\Jakub\Documents\GitHub\vitesse\public\uslugiReklamowe.jpg" alt="kreacja reklamowa ">

      <p style="font-size: x-large;">
        Tworzymy kampanie, identyfikacje wizualne i kreacje marketingowe, które zwiększają widoczność i rozpoznawalność Twojej marki.
      </p>

      <RouterLink to="/artykuly" class="btn-hero" style="font-size: larger;">
        Poznaj nasze usługi
      </RouterLink>
    </div>
  </section>

  <!-- BLOK 2: TRZY GŁÓWNE FILARY STRONY -->
  <section class="pillars">
    <div class="obrazek2">
      <img src="C:\Users\Jakub\Documents\GitHub\vitesse\public\marketing.jpg">

      <div class="overlay-text">
        <h2 class="pillars-title" style="font-size: xx-large;">
          Co oferujemy?
        </h2>

        <h3 style="font-size: larger;">
          Kampanie reklamowe
        </h3>
        <p>
          Kompleksowe działania marketingowe — od strategii i kreacji <br> po przygotowanie materiałów i realizację kampanii.
        </p>

        <h3 style="font-size: xx-large;">
          Strategie marketingowe
        </h3>
        <p>
          Pomagamy markom rozwijać się szybciej dzięki analizie rynku, planowaniu komunikacji
          oraz tworzeniu spójnych rozwiązań brandingowych.
          <br><br>
        </p>

        <h3 style="font-size: xx-large;">
          Kreacja wizualna
        </h3>
        <p>
          Projektujemy grafiki, identyfikacje i materiały reklamowe, które skutecznie przyciągają uwagę odbiorców.
          <br><br>
        </p>
      </div>
    </div>
  </section>

  <!-- BLOK 3: POLECANE PROJEKTY / USŁUGI -->
  <section class="featured">
    <h2 style="font-size: xx-large;">
      Najczęściej wybierane usługi
    </h2><br>
    <div class="grid">
      <div style="display: flex; align-items: center; gap: 20px;">
        <img src="C:\Users\Jakub\Documents\GitHub\vitesse\public\brandingIndentyfikacja.webp" class="domPrzestronny" style="width: 80%; height: 80%;">
        <div class="text" style="display: flex; flex-direction: column;">
          <h3 style="font-size: xx-large;">
            Branding i identyfikacja wizualna
          </h3>
          <p style="font-size: x-large;">
            Tworzymy logotypy, księgi znaku i kompletną identyfikację, która buduje profesjonalny obraz marki.
          </p>
          <RouterLink to="/podstrona1" class="btn">
            Zobacz usługę
          </RouterLink>
        </div>
      </div>
    </div>
  </section>

  <section>
    <div>
      <h3>Zdjęcie 2</h3>

      <div style="display: flex; align-items: center; gap: 20px; flex-direction: row-reverse;">
        <img
          src="C:\Users\Jakub\Documents\GitHub\vitesse\public\materialyReklamowe.jpg"
          class="domPrzestronny"
          style="width: 80%; height: 80%;"
        >

        <div class="text" style="display: flex; flex-direction: column;">
          <h3 style="font-size: xx-large;">
            Materiały reklamowe
          </h3>
          <p style="font-size: x-large;">
            Projektujemy grafiki, ulotki, banery oraz treści do social media — estetyczne, spójne i skuteczne sprzedażowo.
          </p>
          <RouterLink to="/podstrona2" class="btn">
            Zobacz usługę
          </RouterLink>
        </div>
      </div>
    </div>
  </section>

  <!-- obrazek 3 -->
  <section>
    <div>
      <h3>Zdjęcie 3</h3>

      <div style="display: flex; align-items: center; gap: 20px;">
        <img src="C:\Users\Jakub\Documents\GitHub\vitesse\public\marketingInternetowy.jpg" class="domPrzestronny" style="width: 80%; height: 80%;">

        <div class="text" style="display: flex; flex-direction: column;">
          <h3 style="font-size: xx-large;">
            Marketing internetowy
          </h3>
          <p style="font-size: x-large;">
            Prowadzimy kampanie Google Ads, Meta Ads, SEO oraz działania content marketingowe, które zwiększają widoczność marki.
          </p>
          <RouterLink to="/podstrona3" class="btn">
            Zobacz usługę
          </RouterLink>
        </div>
      </div>
    </div>
  </section>

  <!-- BLOK 4: GALERIA / REALIZACJE -->
  <section class="gallery">
    <h2 style="font-size: xx-large; color: lightseagreen;">
      Nasze Realizacje
    </h2>
    <div class="gallery-row">
      <div class="gallery-item">
        Projekt 1
      </div>
      <div class="gallery-item">
        Projekt 2
      </div>
      <div class="gallery-item">
        Projekt 3
      </div>
      <div class="gallery-item">
        Projekt 4
      </div>
    </div>
  </section>

  <!-- BLOK 5: ARTYKUŁY / BLOG -->
  <section class="articles" style="max-width: 1200px; margin: auto;">
    <h2 style="font-size: xx-large; text-align: center; margin-bottom: 30px;">
      Najnowsze Artykuły
    </h2>

    <table style="width: 100%; border-spacing: 20px;">
      <tr>
        <td style="vertical-align: top; border: 1px solid #ddd; padding: 20px; border-radius: 10px; background-color: #111b5c;">
          <h3>Jak stworzyć skuteczną kampanię?</h3>
          <p>Najważniejsze elementy, które decydują o tym, czy reklama przyciągnie uwagę odbiorców.</p>
          <a href="#">Czytaj więcej →</a>
        </td>

        <td style="vertical-align: top; border: 1px solid #ddd; padding: 20px; border-radius: 10px; background-color: #111b5c;">
          <h3>Trendy marketingowe 2025</h3>
          <p>Nowe narzędzia, formaty i kierunki, które dominują w branży reklamowej.</p>
          <a href="#">Czytaj więcej →</a>
        </td>

        <td style="vertical-align: top; border: 1px solid #ddd; padding: 20px; border-radius: 10px; background-color: #111b5c;">
          <h3>Dlaczego branding jest kluczowy?</h3>
          <p>Silna identyfikacja wizualna zwiększa zaufanie i wyróżnia markę na rynku.</p>
          <a href="#">Czytaj więcej →</a>
        </td>
      </tr>
    </table>
  </section>
</template>
