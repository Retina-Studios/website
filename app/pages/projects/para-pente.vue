<script setup lang="ts">
const episodeThumbnails = [
  {
    src: '/images/projects/para-pente/episode-thumbnail.webp',
    alt: 'Συνέντευξη Γιώργου Αυτιά με τον Σπύρο Λάτσα — Ευρωεκλογές 2024',
  },
  {
    src: '/images/projects/para-pente/episode-5.webp',
    alt: 'Παρά Πέντε με τον Όμιλο Κουρτίδη και την Άντζελα Γκερέκου',
  },
  {
    src: '/images/projects/para-pente/episode-1.webp',
    alt: 'Ο πρώην Υφυπουργός Εξωτερικών Ιωάννης Βαληνάκης στο Παρά Πέντε',
  },
  {
    src: '/images/projects/para-pente/episode-2.webp',
    alt: 'Ο περιφερειάρχης Ανατολικής Μακεδονίας και Θράκης Χριστόδουλος Τοψίδης στο Παρά Πέντε',
  },
  {
    src: '/images/projects/para-pente/episode-3.webp',
    alt: 'Ο βουλευτής ΣΥΡΙΖΑ Π.Σ. Δράμας Θεόφιλος Ξανθόπουλος στο Παρά Πέντε',
  },
  {
    src: '/images/projects/para-pente/episode-4.webp',
    alt: 'Η ηθοποιός Μελίνα Μποτέλλη στο Παρά Πέντε',
  },
]

useHead({
  title: 'Para Pente | Retina Studios',
})
</script>

<template>
  <main>
    <section class="para-pente-hero" aria-label="Para Pente">
      <h1>ΠΑΡΑ ΠΕΝΤΕ</h1>
    </section>
    <section class="para-pente-description">
      <div class="description-inner">
        <p>
          Το «Παρά Πέντε» με τον Σπύρο Λάτσα είναι μια τηλεοπτική εκπομπή του Alfa TV
          που φέρνει στο προσκήνιο ανθρώπους, ιδέες και ζητήματα της Δράμας, αλλά και
          της ευρύτερης κοινωνικής και πολιτικής επικαιρότητας. Η Retina Studios ανέλαβε
          την παραγωγή της πρώτης σεζόν.
        </p>
        <div class="episode-grid">
          <img
            v-for="thumbnail in episodeThumbnails"
            :key="thumbnail.src"
            :src="thumbnail.src"
            :alt="thumbnail.alt"
            width="1280"
            height="720"
            loading="lazy"
            decoding="async"
          />
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.para-pente-hero {
  position: relative;
  display: flex;
  align-items: flex-end;
  min-height: 85svh;
  padding: clamp(1.5rem, 5vw, 4rem);
  background: #000 url('/images/projects/para-pente/hero.webp') center / cover no-repeat;
}

.para-pente-hero h1 {
  margin: 0;
  color: #fff;
  font-family: 'Arial Black', 'Arial', sans-serif;
  font-size: clamp(2.5rem, 8vw, 7rem);
  line-height: 0.95;
  text-shadow: 0 2px 12px rgb(0 0 0 / 0.45);
}

.para-pente-description {
  padding: clamp(4rem, 10vw, 8rem) 1rem;
  background: #fff;
  color: #113d65;
}

.description-inner {
  width: min(760px, 100%);
  margin: 0 auto;
}

p {
  margin: 0;
  font-family: 'RetinaProxima', 'Helvetica Neue', Arial, sans-serif;
  font-size: clamp(1.2rem, 2vw, 1.6rem);
  line-height: 1.55;
}

.episode-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
  margin-top: clamp(2.5rem, 6vw, 4rem);
}

.episode-grid img {
  display: block;
  width: 100%;
  height: auto;
}

@media (max-width: 560px) {
  .episode-grid {
    grid-template-columns: 1fr;
  }
}
</style>
