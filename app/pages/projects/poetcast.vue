<script setup lang="ts">
const gallery = [
  { src: '/images/projects/poetcast/gallery-1.webp', alt: 'PoetCast episode still' },
  { src: '/images/projects/poetcast/gallery-2.webp', alt: 'PoetCast episode still' },
  { src: '/images/projects/poetcast/gallery-3.webp', alt: 'PoetCast episode still' },
  { src: '/images/projects/poetcast/gallery-4.webp', alt: 'PoetCast episode still' },
]

useHead({
  title: 'PoetCast | Retina Studios',
})
</script>

<template>
  <main>
    <section class="poetcast-hero" aria-label="PoetCast">
      <h1>PoetCast</h1>
    </section>
    <section class="poetcast-description">
      <div class="description-inner">
        <p>
          Κάπου ανάμεσα σε όσα βλέπουμε και σε όσα αισθανόμαστε, υπάρχουν πράγματα που
          περιμένουν να ακουστούν..

          ..μέσα στη σιωπή ή λίγο πριν χαθεί το φως ή μπορεί όχι.

          Ίσως να μην είναι όλα φτιαγμένα για να εξηγούνται άλλωστε..
        </p>
        <p>
          Το PoetCast είναι μια σειρά από σύντομα οπτικοακουστικά «σφηνάκια ποίησης».
          Κάθε επεισόδιο ενώνει τον ποιητικό λόγο με την εικόνα και τον ήχο, δημιουργώντας
          μια άμεση και σύγχρονη συνάντηση με το ποίημα.
        </p>
        <p class="follow-us">Ακολουθήστε μας</p>
        <nav class="poetcast-links" aria-label="PoetCast links">
          <a
            class="instagram-link"
            href="https://www.instagram.com/poet.cast.gr/"
            target="_blank"
            rel="noreferrer noopener"
          >
            <img src="/images/social/instagram.png" alt="" width="32" height="32" />
            <span>Instagram</span>
          </a>
          <a
            class="youtube-link"
            href="https://www.youtube.com/@PoetCasting"
            target="_blank"
            rel="noreferrer noopener"
          >
            <img src="/images/social/youtube.png" alt="" width="32" height="32" />
            <span>YouTube</span>
          </a>
          <a
            class="spotify-link"
            href="https://open.spotify.com/show/0InL2jltCXmoMlYpstllQi?si=4a1de131a3d94f10"
            target="_blank"
            rel="noreferrer noopener"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M12 0a12 12 0 1 0 0 24 12 12 0 0 0 0-24Zm5.5 17.31a.75.75 0 0 1-1.03.25c-2.83-1.73-6.4-2.12-10.61-1.16a.75.75 0 0 1-.33-1.46c4.61-1.05 8.56-.61 11.7 1.31.36.22.47.69.27 1.06Zm1.47-3.27a.94.94 0 0 1-1.29.31c-3.24-1.99-8.18-2.57-12.02-1.4a.94.94 0 1 1-.55-1.8c4.39-1.34 9.85-.69 13.55 1.58.44.27.58.85.31 1.31Zm.13-3.41C15.21 8.32 8.78 8.1 5.06 9.23a1.13 1.13 0 1 1-.66-2.16c4.27-1.3 11.37-1.05 15.85 1.61a1.13 1.13 0 0 1-1.15 1.95Z" />
            </svg>
            <span>Spotify</span>
          </a>
        </nav>
        <div class="poetcast-gallery">
          <img
            v-for="image in gallery"
            :key="image.src"
            :src="image.src"
            :alt="image.alt"
            width="1920"
            height="1080"
            loading="lazy"
            decoding="async"
          />
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.poetcast-hero {
  position: relative;
  display: flex;
  align-items: flex-end;
  min-height: 85svh;
  padding: clamp(1.5rem, 5vw, 4rem);
  background: #000 url('/images/projects/poetcast/hero.webp') center bottom / cover no-repeat;
}

.poetcast-hero h1 {
  margin: 0;
  color: #fff;
  font-family: 'American Typewriter', 'Courier New', monospace;
  font-size: clamp(2.5rem, 8vw, 7rem);
  font-weight: 700;
  line-height: 0.95;
  -webkit-text-stroke: 3px #000;
  paint-order: stroke fill;
}

.poetcast-description {
  padding: clamp(4rem, 10vw, 8rem) 1rem;
  background: #fff;
  color: #111;
}

.description-inner {
  width: min(760px, 100%);
  margin: 0 auto;
}

.poetcast-description p {
  margin: 0;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(1.35rem, 2.25vw, 1.85rem);
  line-height: 1.5;
  white-space: pre-line;
}

.poetcast-description p + p {
  margin-top: 1.5rem;
}

.poetcast-description .follow-us {
  margin-top: clamp(2.5rem, 5vw, 4rem);
  font-family: 'American Typewriter', 'Courier New', monospace;
  font-size: 1rem;
  font-weight: 700;
  text-align: center;
  white-space: normal;
}

.poetcast-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.75rem;
  margin-top: 1rem;
}

.poetcast-links a {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.8rem 1.1rem;
  border: 0;
  border-radius: 999px;
  color: inherit;
  font-family: 'American Typewriter', 'Courier New', monospace;
  font-weight: 400;
  text-decoration: none;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.poetcast-links .instagram-link {
  border-color: transparent;
  background: linear-gradient(135deg, #833ab4, #fd1d1d 52%, #fcb045);
  color: #fff;
}

.instagram-link img {
  display: block;
  width: 32px;
  height: 32px;
}

.poetcast-links .youtube-link {
  border-color: #f00;
  background: #f00;
  color: #fff;
}

.youtube-link img,
.spotify-link svg {
  display: block;
  width: 32px;
  height: 32px;
}

.spotify-link svg {
  fill: currentcolor;
}

.poetcast-links .spotify-link {
  border-color: #1ed760;
  background: #1ed760;
  color: #000;
}

.poetcast-links a:hover {
  background: #111;
  color: #fff;
}

.poetcast-links .instagram-link:hover {
  background: linear-gradient(135deg, #833ab4, #fd1d1d 52%, #fcb045);
  color: #fff;
}

.poetcast-links .youtube-link:hover {
  background: #f00;
  color: #fff;
}

.poetcast-links .spotify-link:hover {
  background: #1ed760;
  color: #000;
}

.poetcast-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
  margin-top: clamp(2.5rem, 6vw, 4rem);
}

.poetcast-gallery img {
  display: block;
  width: 100%;
  height: auto;
}

@media (max-width: 560px) {
  .poetcast-gallery {
    grid-template-columns: 1fr;
  }
}
</style>
