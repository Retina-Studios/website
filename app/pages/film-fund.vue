<script setup lang="ts">
useSeoMeta({
  title: 'Retina x Emphasis Film Fund | Retina Studios',
  description: 'Η Retina Studios και το Emphasis Art Centre προσφέρουν €1.000 σε μετρητά και ενοικίαση εξοπλισμού αξίας €1.000 για ταινία μικρού μήκους στη Βόρεια Ελλάδα.',
})
</script>

<template>
  <main class="fund-page">
    <section class="fund-hero" aria-labelledby="fund-title">
      <div class="fund-intro">
        <h1 id="fund-title">Retina x Emphasis<br />Film Fund</h1>
        <p class="fund-subtitle">
          1ο κοινό χρηματοδοτικό πρόγραμμα της Retina Studios και του Emphasis Art Centre για ταινίες μικρού μήκους στη Βόρεια Ελλάδα
        </p>
        <ul class="fund-award" role="list">
          <li>
            <strong>€1.000</strong>
            <span>σε μετρητά</span>
          </li>
          <li>
            <strong>€1.000</strong>
            <span>σε ενοικίαση εξοπλισμού</span>
          </li>
        </ul>
      </div>
    </section>

    <section class="fund-deadlines" aria-labelledby="fund-deadlines-title">
      <div class="fund-deadlines-inner">
        <h2 id="fund-deadlines-title">Προθεσμίες υποβολής</h2>
        <dl class="deadline-list">
          <div>
            <dt>Έναρξη υποβολών</dt>
            <dd><time datetime="2027-01-01">1 Ιανουαρίου 2027</time></dd>
          </div>
          <div>
            <dt>Πρώτη προθεσμία</dt>
            <dd><time datetime="2027-03-01">1 Μαρτίου 2027</time></dd>
          </div>
          <div>
            <dt>Κανονική προθεσμία</dt>
            <dd><time datetime="2027-04-01">1 Απριλίου 2027</time></dd>
          </div>
          <div>
            <dt>Τελική προθεσμία</dt>
            <dd><time datetime="2027-05-01">1 Μαΐου 2027</time></dd>
          </div>
        </dl>
        <a class="fund-button" href="#apply">
          Οδηγίες υποβολής <span class="fund-button-arrow" aria-hidden="true">→</span>
        </a>
      </div>
    </section>

    <section class="fund-about" aria-labelledby="fund-about-title">
      <h2 id="fund-about-title">Σχετικά με το Retina x Emphasis Film Fund</h2>
      <p class="fund-section-copy">
        Η Retina Studios παρουσιάζει το Retina x Emphasis Film Fund σε συνεργασία με το
        <a href="https://emphasis-art.org/">Emphasis Art Centre</a>, τον μη κερδοσκοπικό φορέα του προγράμματος.
        Στόχος μας είναι να βοηθήσουμε τους δημιουργούς να περάσουν από το σενάριο στα γυρίσματα.
      </p>
      <p class="fund-section-copy">
        Το πρόγραμμα στηρίζει μια ταινία που θα γυριστεί στη Βόρεια Ελλάδα, με €1.000 σε μετρητά και ενοικίαση εξοπλισμού αξίας €1.000.
      </p>
    </section>

    <section class="fund-sponsors" aria-labelledby="fund-sponsors-title">
      <h2 id="fund-sponsors-title">Χορηγοί</h2>
      <p class="fund-section-copy">
        Οι χορηγοί του Retina x Emphasis Film Fund συμβάλλουν στην παραγωγή ταινιών μικρού μήκους στη Βόρεια Ελλάδα.
        Τα ονόματά τους θα ανακοινωθούν εδώ.
      </p>
      <ul class="sponsor-list" role="list" aria-label="Θέσεις για λογότυπα χορηγών">
        <li v-for="position in 13" :key="position" class="sponsor-logo-placeholder">
          Λογότυπο
        </li>
      </ul>
    </section>

    <section class="fund-jury" aria-labelledby="fund-jury-title">
      <h2 id="fund-jury-title">Κριτική επιτροπή</h2>
      <p class="fund-section-copy">
        Η κριτική επιτροπή θα διαβάσει τα σενάρια και θα επιλέξει το έργο που θα λάβει την ενίσχυση.
      </p>
      <ul class="jury-list" role="list">
        <li class="jury-card">
          <div class="jury-portrait">
            <img
              src="/images/retina-fund/kiki-tsiridou.webp"
              alt="Κική Τσιρίδου"
              width="720"
              height="616"
              loading="lazy"
              decoding="async"
            />
          </div>
          <h3>Κική Τσιρίδου</h3>
          <p>Σεναριογράφος · Εκπαιδευτικός</p>
          <p class="jury-bio">
            Ενεργή στην κινηματογραφική δημιουργία στη Δράμα, με εμπειρία στη συγγραφή σεναρίου
            και την εκπαίδευση νέων δημιουργών.
          </p>
        </li>
        <li class="jury-card">
          <div class="jury-portrait">
            <img
              src="/images/retina-fund/vasilis-loules.webp"
              alt="Βασίλης Λουλές"
              width="720"
              height="897"
              loading="lazy"
              decoding="async"
            />
          </div>
          <h3>Βασίλης Λουλές</h3>
          <p>Σκηνοθέτης μυθοπλασίας και ντοκιμαντέρ</p>
          <p class="jury-bio">
            Σκηνοθέτησε το ντοκιμαντέρ «Φιλιά εις τα παιδιά» και βραβευμένες ταινίες μικρού μήκους.
            Συνεργάστηκε με την ΕΡΤ ως συντονιστής του προγράμματος «μικροφίλμ» για ταινίες μικρού μήκους.
          </p>
        </li>
        <li class="jury-card">
          <div class="jury-portrait-placeholder">
            <img src="/images/retina-fund/judge-placeholder.svg" alt="" width="24" height="24" />
          </div>
          <h3>Όνομα κριτή</h3>
          <p>Ιδιότητα</p>
        </li>
      </ul>
    </section>

    <section id="apply" class="fund-process" aria-labelledby="fund-process-title">
      <h2 id="fund-process-title">Πώς να υποβάλετε αίτηση</h2>
      <p class="fund-section-copy">Ο σύνδεσμος υποβολής θα αναρτηθεί εδώ μόλις είναι διαθέσιμος.</p>
      <ol class="fund-steps">
        <li>Υποβάλετε το σενάριο της ταινίας σας.</li>
        <li>Η κριτική επιτροπή αξιολογεί τις υποβολές και επιλέγει το σενάριο που θα λάβει την ενίσχυση.</li>
        <li>Η Retina Studios ανακοινώνει τον νικητή.</li>
      </ol>
    </section>
  </main>
</template>

<style scoped>
@font-face {
  font-family: 'RetinaAvenirHeavy';
  src: url('/fonts/avenir-heavy.woff2') format('woff2');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'RetinaFundGeologica';
  src: url('/fonts/geologica-thin.woff2') format('woff2');
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

:global(body) {
  margin: 0;
}

.fund-page {
  color: #111;
  font-family: 'RetinaFundGeologica', Arial, sans-serif;
  font-weight: 300;
}

.fund-hero {
  position: relative;
  isolation: isolate;
  display: grid;
  align-items: center;
  min-height: clamp(30rem, 74svh, 49rem);
  background: #f9d342;
}

.fund-hero::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background: url('/images/retina-fund/hero.webp') left center / cover no-repeat;
  transform: scaleX(-1);
  filter: grayscale(1);
  mix-blend-mode: multiply;
  opacity: 0.24;
  mask-image: linear-gradient(270deg, transparent, #000 72%);
}

.fund-intro,
.fund-deadlines-inner,
.fund-about,
.fund-process,
.fund-sponsors,
.fund-jury {
  width: min(980px, calc(100% - 2rem));
  margin-inline: auto;
  padding-block: 3rem;
}

h2 {
  font-family: 'RetinaAvenirHeavy', Arial, sans-serif;
}

.fund-intro {
  container-type: inline-size;
}

h1 {
  margin: 0;
  font-size: 10cqi;
  white-space: nowrap;
  font-variant-caps: small-caps;
  font-weight: 900;
  line-height: 1;
}

.fund-subtitle {
  max-width: 44ch;
  margin: 0.75rem 0 0;
  font-size: clamp(1.125rem, 2.5vw, 1.5rem);
  line-height: 1.4;
}

.fund-award {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem 3rem;
  margin: 1.75rem 0;
  padding: 0;
  list-style: none;
}

.fund-award li {
  display: grid;
  gap: 0.25rem;
}

.fund-award strong {
  font-family: 'RetinaAvenirHeavy', Arial, sans-serif;
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 700;
  line-height: 1;
}

.fund-button {
  display: inline-flex;
  align-items: center;
  gap: 0.65rem;
  padding: 0.7rem 1.25rem;
  border: 1px solid #111;
  border-radius: 999px;
  background: #111;
  color: #fff;
  text-decoration: none;
}

.fund-button:hover {
  background: transparent;
  color: #111;
}

.fund-button-arrow {
  font: 1.25em/1 Arial, sans-serif;
}

h2 {
  margin: 0 0 1.5rem;
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  line-height: 1.2;
}

.fund-about h2,
.fund-sponsors h2,
.fund-jury h2,
.fund-process h2 {
  margin-bottom: 0.625rem;
}

.fund-deadlines {
  background: #fff8e5;
}

.fund-deadlines-inner {
  padding-block: clamp(3.75rem, 6vw, 5.5rem);
}

.deadline-list {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 1.25rem;
  margin: 0;
}

.deadline-list > div {
  border-top: 3px solid #f9d342;
  padding-top: 0.75rem;
}

.deadline-list dd {
  margin: 0.35rem 0 0;
  font-size: 1.125rem;
  font-weight: 700;
}

.fund-deadlines .fund-button {
  margin-top: clamp(2.5rem, 4vw, 3.5rem);
}

.fund-process,
.fund-sponsors,
.fund-jury {
  border-top: 1px solid #e5e5e5;
}

.fund-steps {
  margin: 0;
  padding-inline-start: 1.5rem;
  line-height: 1.6;
}

.fund-steps li + li {
  margin-top: 0.75rem;
}

.fund-section-copy {
  max-width: 65ch;
  margin: 0 0 1.5rem;
  line-height: 1.6;
}

.fund-section-copy:last-child {
  margin-bottom: 0;
}

.sponsor-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(7.5rem, 1fr));
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.sponsor-logo-placeholder {
  display: grid;
  place-items: center;
  aspect-ratio: 1;
  border: 1px solid #e5e5e5;
  background: #fafafa;
  color: #555;
}

.jury-list {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.25rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.jury-card {
  border: 1px solid #e5e5e5;
  padding: 1rem;
}

.jury-portrait-placeholder {
  display: grid;
  place-items: center;
  aspect-ratio: 4 / 5;
  background: #f2f2f2;
}

.jury-portrait {
  aspect-ratio: 4 / 5;
  overflow: hidden;
  background: #f2f2f2;
}

.jury-portrait img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.jury-portrait-placeholder img {
  width: min(36%, 7rem);
  height: auto;
  opacity: 0.38;
}

.jury-card h3 {
  margin: 1rem 0 0.25rem;
  font-family: 'RetinaAvenirHeavy', Arial, sans-serif;
  font-size: 1.25rem;
}

.jury-card p {
  margin: 0;
  color: #555;
}

.jury-card .jury-bio {
  margin-top: 1rem;
  line-height: 1.55;
}

@media (max-width: 800px) {
  .deadline-list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 620px) {
  .fund-hero::before {
    background-position: 15% center;
    opacity: 0.16;
    mask-image: none;
  }

  .jury-list {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 420px) {
  .deadline-list {
    grid-template-columns: 1fr;
  }
}
</style>
