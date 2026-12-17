<script setup lang="ts">
definePageMeta({
  layout: false,
})

useSeoMeta({
  title: 'Retina x Emphasis Film Fund | Retina Studios',
  description: 'Η Retina Studios και το Emphasis Art Centre προσφέρουν €1.000 σε μετρητά και ενοικίαση εξοπλισμού αξίας €1.000 για ταινία μικρού μήκους που θα γυριστεί στη Βόρεια Ελλάδα.',
})

const jury = [
  {
    name: 'Κική Τσιρίδου',
    photo: '/images/retina-fund/kiki-tsiridou.webp',
    role: 'Σεναριογράφος · Εκπαιδευτικός',
    bio: 'Ενεργή στην κινηματογραφική δημιουργία στη Δράμα, με εμπειρία στη συγγραφή σεναρίου και την εκπαίδευση νέων δημιουργών.',
  },
  {
    name: 'Βασίλης Λουλές',
    photo: '/images/retina-fund/vasilis-loules.webp',
    role: 'Σκηνοθέτης μυθοπλασίας και ντοκιμαντέρ',
    bio: 'Σκηνοθέτησε το ντοκιμαντέρ «Φιλιά εις τα παιδιά» και βραβευμένες ταινίες μικρού μήκους. Συνεργάστηκε με την ΕΡΤ ως συντονιστής του προγράμματος «μικροφίλμ» για ταινίες μικρού μήκους.',
  },
  null,
  null,
  null,
]

const requirements = [
  {
    title: 'Ποιοι μπορούν να υποβάλουν',
    items: [
      'Δικαίωμα συμμετοχής έχουν Έλληνες/Ελληνίδες σεναριογράφοι, σκηνοθέτες και παραγωγοί, ανεξαρτήτως ηλικίας.',
      'Η πρόταση πρέπει να αφορά ταινία μικρού μήκους που θα γυριστεί στη Βόρεια Ελλάδα.',
      'Δεν απαιτείται να υπάρχει παραγωγός στην ομάδα. Αν η αίτηση κατατίθεται από παραγωγό, πρέπει να συμμετέχει και σεναριογράφος ή σκηνοθέτης.',
      'Μπορούν να υποβληθούν περισσότερα από ένα έργα, αλλά μόνο ένα έργο ανά αιτούντα μπορεί να φτάσει στην τελική επιλογή.',
    ],
  },
  {
    title: 'Το έργο',
    items: [
      'Γίνονται δεκτές πρωτότυπες, αδημοσίευτες ταινίες μυθοπλασίας και ντοκιμαντέρ.',
      'Δεν γίνονται δεκτά music videos, fashion films, branded έργα, ολοκληρωμένες ταινίες ή αιτήσεις αποκλειστικά για finishing funds.',
      'Το σενάριο δεν μπορεί να ξεπερνά τις 30 σελίδες και πρέπει να υποβληθεί ανώνυμα, χωρίς ονόματα δημιουργών στο ίδιο το αρχείο.',
      'Ο/η αιτών/ούσα οφείλει να κατέχει τα δικαιώματα του υλικού και να έχει εξασφαλίσει τη συναίνεση όλων των συνδημιουργών ή δικαιούχων προσαρμογής.',
    ],
  },
  {
    title: 'Υλικό αίτησης',
    items: [
      'Όλα τα γραπτά υλικά υποβάλλονται ηλεκτρονικά, σε PDF και στα ελληνικά.',
      'Η αίτηση περιλαμβάνει logline έως 30 λέξεις, σύνοψη έως 250 λέξεις και σκηνοθετική προσέγγιση έως 250 λέξεις.',
      'Χρειάζονται επίσης moodboard, βιογραφικό σκηνοθέτη και, όπου υπάρχουν, προφίλ IMDb των βασικών συντελεστών.',
      'Οι φιναλίστ θα κληθούν να καταθέσουν ενδεικτικό προϋπολογισμό, χρηματοδοτικό πλάνο, βασικές τοποθεσίες, συντελεστές και ένα πρόχειρο χρονοδιάγραμμα γυρισμάτων και ολοκλήρωσης.',
    ],
  },
  {
    title: 'Χρήση AI και βραβείο',
    items: [
      'Κάθε χρήση γενετικής τεχνητής νοημοσύνης πρέπει να δηλώνεται. Έργα που έχουν γραφτεί ουσιαστικά από AI, ή σχεδιάζουν παραγόμενο ή ουσιωδώς αλλοιωμένο δημιουργικό υλικό, δεν είναι επιλέξιμα.',
      'Το βραβείο είναι προσωπικό, μη μεταβιβάσιμο και χρησιμοποιείται αποκλειστικά για το επιλεγμένο έργο.',
      'Οι δημιουργοί διατηρούν τα δικαιώματα του έργου τους. Συμφωνούν μόνο στην προβολή του έργου και της συμμετοχής τους από το Fund.',
      'Η ταινία θα πρέπει να αναφέρει τη στήριξη του Retina x Emphasis Film Fund στους τίτλους και στο προωθητικό υλικό της.',
    ],
  },
]

const faq = [
  ['Ποιος είναι ο σκοπός του Film Fund;', 'Να δώσει σε μια ταινία μικρού μήκους που θα γυριστεί στη Βόρεια Ελλάδα το επόμενο ουσιαστικό βήμα προς την παραγωγή της — με οικονομική ενίσχυση, εξοπλισμό και ορατότητα.'],
  ['Μπορώ να υποβάλω περισσότερες από μία προτάσεις;', 'Ναι. Κάθε πρόταση αξιολογείται ανεξάρτητα, όμως μόνο μία πρόταση ανά αιτούντα μπορεί να προκριθεί στην τελική επιλογή.'],
  ['Μπορώ να υποβάλω το ίδιο σενάριο και σε άλλους διαγωνισμούς ή προγράμματα;', 'Ναι, εφόσον διατηρείτε τα πλήρη δικαιώματα του έργου και τηρούνται οι όροι των άλλων προγραμμάτων.'],
  ['Μπορώ να συμμετάσχω αν ζω εκτός Ελλάδας;', 'Ναι, εφόσον είστε Έλληνας/Ελληνίδα δημιουργός και το έργο πληροί την προϋπόθεση να γυριστεί στη Βόρεια Ελλάδα.'],
  ['Γίνονται δεκτές προσαρμογές;', 'Ναι, μόνο αν έχετε εξασφαλίσει όλα τα απαραίτητα δικαιώματα προσαρμογής και τις σχετικές άδειες πριν από την υποβολή.'],
  ['Χρειάζεται να κατοχυρώσω το σενάριο πριν υποβάλω αίτηση;', 'Δεν είναι προϋπόθεση του Fund. Παραμένετε όμως υπεύθυνοι για την προστασία του έργου σας και για την κατοχή των δικαιωμάτων του.'],
  ['Μπορεί η ταινία να είναι σε γλώσσα διαφορετική από τα ελληνικά;', 'Ναι. Τα υλικά της αίτησης υποβάλλονται στα ελληνικά, αλλά η ολοκληρωμένη ταινία μπορεί να είναι σε οποιαδήποτε γλώσσα.'],
  ['Μπορεί να κάνει αίτηση ομάδα χωρίς σεναριογράφο, σκηνοθέτη ή παραγωγό;', 'Δεν απαιτείται παραγωγός. Η πρόταση χρειάζεται τουλάχιστον σεναριογράφο ή σκηνοθέτη· ένας παραγωγός που υποβάλλει αίτηση πρέπει να έχει συνδεδεμένο σεναριογράφο ή σκηνοθέτη.'],
  ['Χρειάζεται να έχω εξασφαλίσει χρηματοδότηση πριν υποβάλω αίτηση;', 'Όχι. Το Fund απευθύνεται σε έργα που βρίσκονται καθ’ οδόν προς την παραγωγή τους. Οι φιναλίστ θα παρουσιάσουν έναν ρεαλιστικό προϋπολογισμό και χρηματοδοτικό πλάνο.'],
  ['Αποκτά η Retina Studios δικαιώματα στο υλικό μου;', 'Όχι. Οι δημιουργοί διατηρούν τα δικαιώματα του έργου τους. Το Fund διατηρεί μόνο το δικαίωμα να αναφέρει και να προβάλλει τη συμμετοχή και το επιλεγμένο έργο στο πλαίσιο της πρωτοβουλίας.'],
  ['Μπορεί μια ολοκληρωμένη ταινία να υποβληθεί για finishing funds;', 'Όχι. Η ενίσχυση αφορά έργα που προορίζονται για παραγωγή και όχι ολοκληρωμένες ταινίες ή αιτήματα αποκλειστικά για finishing funds.'],
  ['Πού θα δημοσιεύονται οι ανακοινώσεις και πώς θα ενημερωθώ;', 'Οι ανακοινώσεις θα δημοσιεύονται σε αυτή τη σελίδα και στα κανάλια της Retina Studios. Οι επιλεγμένες προτάσεις θα ενημερωθούν επίσης απευθείας στο email που δήλωσαν.'],
  ['Τι κάνω αν δεν λάβω επιβεβαίωση της αίτησής μου;', 'Ελέγξτε αρχικά τον φάκελο ανεπιθύμητης αλληλογραφίας. Αν δεν υπάρχει επιβεβαίωση μέσα σε εύλογο χρονικό διάστημα, επικοινωνήστε μαζί μας πριν από τη λήξη της προθεσμίας.'],
  ['Τι συμβαίνει μετά την επιλογή;', 'Η επιλεγμένη ομάδα θα συνεργαστεί με το Fund για τα επόμενα πρακτικά βήματα, την αποδέσμευση της ενίσχυσης και την αναφορά της στήριξης στους τίτλους και την επικοινωνία της ταινίας.'],
  ['Θα λάβω feedback για την αίτησή μου;', 'Ναι. Κάθε σενάριο που υποβάλλεται θα λάβει feedback από την ομάδα του Fund.'],
  ['Με ποιον μπορώ να επικοινωνήσω για ερωτήσεις;', 'Για διευκρινίσεις σχετικά με την πρόσκληση, επικοινωνήστε με τη Retina Studios στο info@retinastudios.gr.'],
]

const juryDialog = ref<HTMLDialogElement | null>(null)
const selectedJuror = ref<(typeof jury)[number]>(null)

async function showJuror(juror: (typeof jury)[number]) {
  selectedJuror.value = juror
  await nextTick()
  juryDialog.value?.showModal()
}
</script>

<template>
  <main class="fund-page">
    <section class="fund-hero" aria-labelledby="fund-title">
      <div class="fund-intro">
        <h1 id="fund-title">Retina x Emphasis<br />Film Fund</h1>
        <p class="fund-subtitle">
          1ο χρηματοδοτικό πρόγραμμα για ταινίες μικρού μήκους που θα γυριστούν στη Βόρεια Ελλάδα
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

    <section class="fund-about-section" aria-labelledby="fund-about-title">
      <div class="fund-about">
        <h2 id="fund-about-title">Σχετικά με το Retina x Emphasis Film Fund</h2>
        <div class="fund-story">
          <p>
            Οι ταινίες σπάνια προχωρούν με ένα μόνο βήμα. Χτίζονται σταδιακά: με μια ιδέα που
            παίρνει μορφή, με ανθρώπους που συναντιούνται γύρω από αυτήν και με τις ευκαιρίες
            που δίνουν σε ένα σχέδιο λόγο να συνεχίσει.
          </p>
          <p>
            Το Retina x Emphasis Film Fund θέλει να είναι μια τέτοια αφετηρία: να βοηθήσει μια
            ιδέα να γίνει πιο συγκεκριμένη, να φέρει μια ομάδα πιο κοντά και να ανοίξει τον δρόμο
            για το επόμενο βήμα, μέχρι η ταινία να βρεθεί πιο κοντά στην υλοποίησή της.
          </p>
        </div>
        <p class="fund-section-copy">
          Η <a href="/">Retina Studios</a> παρουσιάζει το Retina x Emphasis Film Fund σε συνεργασία με το
          <a href="https://emphasis-art.org/">Emphasis Art Centre</a>.
          Στόχος μας είναι να βοηθήσουμε τους δημιουργούς να περάσουν από το σενάριο στα γυρίσματα.
        </p>
      </div>
    </section>

    <section class="fund-contributors" aria-label="Χορηγοί και κριτική επιτροπή">
      <div class="fund-contributors-inner">
        <section class="fund-sponsors" aria-labelledby="fund-sponsors-title">
          <h2 id="fund-sponsors-title">Χορηγοί</h2>
          <p class="fund-section-copy">
            Το Retina x Emphasis Film Fund πραγματοποιείται χάρη στους χορηγούς που πιστεύουν
            στις νέες ιδέες και στους ανθρώπους που τις κάνουν πράξη. Η στήριξή τους δίνει σε
            αυτή την πρωτοβουλία τη δυνατότητα να γίνει το πρώτο βήμα για μια νέα ταινία.
          </p>
          <ul class="sponsor-list" role="list" aria-label="Θέσεις για λογότυπα χορηγών">
            <li v-for="position in 12" :key="position" class="sponsor-logo-placeholder">
              Λογότυπο
            </li>
          </ul>
        </section>

        <section class="fund-jury" aria-labelledby="fund-jury-title">
          <h2 id="fund-jury-title">Κριτική επιτροπή</h2>
          <p class="fund-section-copy">
            Η επιτροπή συγκροτείται από επαγγελματίες του κινηματογράφου με διαφορετικές
            διαδρομές, ειδικότητες και δημιουργικές οπτικές. Η πολυφωνία αυτή φέρνει τις προτάσεις
            σε διάλογο με διαφορετικές πλευρές της κινηματογραφικής πρακτικής.
          </p>
          <ul class="jury-list" role="list">
            <li v-for="(juror, index) in jury" :key="index">
              <button type="button" class="jury-card" aria-haspopup="dialog" @click="showJuror(juror)">
                <img
                  class="jury-portrait"
                  :class="{ 'jury-placeholder': !juror }"
                  :src="juror?.photo ?? '/images/retina-fund/judge-placeholder.svg'"
                  alt=""
                  loading="lazy"
                  decoding="async"
                />
                <span>{{ juror?.name ?? 'Προσεχώς' }}</span>
              </button>
            </li>
          </ul>
          <dialog ref="juryDialog" class="jury-dialog" aria-labelledby="juror-name" @click.self="juryDialog?.close()">
            <article>
              <button type="button" class="jury-close" aria-label="Κλείσιμο" @click="juryDialog?.close()">×</button>
              <img v-if="selectedJuror" :src="selectedJuror.photo" alt="" />
              <h3 id="juror-name">{{ selectedJuror?.name ?? 'Μέλος της κριτικής επιτροπής' }}</h3>
              <template v-if="selectedJuror">
                <strong>{{ selectedJuror.role }}</strong>
                <p>{{ selectedJuror.bio }}</p>
              </template>
              <p v-else>Το όνομα και το βιογραφικό του μέλους θα ανακοινωθούν σύντομα.</p>
            </article>
          </dialog>
        </section>
      </div>
    </section>

    <section class="fund-requirements" aria-labelledby="fund-requirements-title">
      <h2 id="fund-requirements-title">Όροι συμμετοχής</h2>
      <div class="requirements-list">
        <section v-for="requirement in requirements" :key="requirement.title" class="requirement-group">
          <h3>{{ requirement.title }}</h3>
          <ul>
            <li v-for="item in requirement.items" :key="item">{{ item }}</li>
          </ul>
        </section>
      </div>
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

    <section class="fund-faq" aria-labelledby="fund-faq-title">
      <h2 id="fund-faq-title">Συχνές ερωτήσεις</h2>
      <div class="faq-list">
        <details v-for="item in faq" :key="item[0]">
          <summary>{{ item[0] }}</summary>
          <p>{{ item[1] }}</p>
        </details>
      </div>
    </section>
  </main>
  <footer class="fund-footer">
    <img
      src="/images/branding/retina-logo-invert.png"
      alt="Retina Studios"
      width="134"
      height="103"
    />
  </footer>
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

.fund-footer {
  display: grid;
  min-height: 15rem;
  place-items: center;
  padding: 2rem;
  background: #000;
}

.fund-footer img {
  display: block;
  width: 134px;
  height: 103px;
  object-fit: contain;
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
.fund-faq,
.fund-requirements,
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

.fund-about-section {
  padding-top: clamp(1.75rem, 3vw, 2.5rem);
  padding-bottom: clamp(5rem, 8vw, 7rem);
  background: #fff8e5;
}

.fund-about {
  padding: clamp(1.75rem, 4vw, 3rem);
  background: #111;
  color: #fff;
  box-shadow: 0.75rem 0.75rem 0 #f9d342;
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

.fund-contributors {
  background: #f9d342;
}

.fund-contributors-inner {
  width: min(980px, calc(100% - 2rem));
  margin-inline: auto;
}

.fund-contributors .fund-sponsors,
.fund-contributors .fund-jury {
  width: auto;
  margin-inline: 0;
}

.fund-contributors .fund-sponsors {
  border-top: 0;
}

.fund-steps {
  margin: 0;
  padding-inline-start: 1.5rem;
  line-height: 1.6;
}

.fund-steps li + li {
  margin-top: 0.75rem;
}

.fund-faq {
  padding-bottom: clamp(4rem, 7vw, 6rem);
}

.faq-list {
  border-top: 1px solid #111;
}

.faq-list details {
  border-bottom: 1px solid #111;
}

.faq-list summary {
  position: relative;
  cursor: pointer;
  padding: 1.125rem 2.5rem 1.125rem 0;
  font-family: 'RetinaAvenirHeavy', Arial, sans-serif;
  font-size: 1.125rem;
  list-style: none;
}

.faq-list summary::-webkit-details-marker {
  display: none;
}

.faq-list summary::after {
  position: absolute;
  top: 50%;
  right: 0;
  content: '+';
  font: 2rem / 1 'RetinaFundGeologica', Arial, sans-serif;
  transform: translateY(-50%);
}

.faq-list details[open] summary::after {
  content: '−';
}

.faq-list p {
  max-width: 70ch;
  margin: 0;
  padding: 0 2.5rem 1.25rem 0;
  line-height: 1.6;
}

.fund-section-copy {
  margin: 0 0 1.5rem;
  line-height: 1.6;
}

.fund-section-copy:last-child {
  margin-bottom: 0;
}

.fund-section-copy a {
  padding: 0 0.1em;
  color: #111;
  font-weight: 400;
  text-decoration-color: currentcolor;
  text-decoration-thickness: 1px;
  text-underline-offset: 0.18em;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.fund-about .fund-section-copy a {
  color: #fff;
}

.fund-about .fund-section-copy a:hover {
  background: #fff;
  color: #111;
}

.fund-about .fund-section-copy a:focus-visible {
  outline-color: #fff;
}

.fund-section-copy a:hover {
  background: #111;
  color: #fff;
}

.fund-section-copy a:focus-visible {
  outline: 2px solid #111;
  outline-offset: 3px;
}

.fund-story {
  margin: 0 0 1.5rem;
}

.fund-story p {
  margin: 0;
  line-height: 1.6;
}

.fund-story p + p {
  margin-top: 1rem;
}

.requirements-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1.5rem;
}

.requirement-group {
  padding: 1.5rem;
  background: #fff8e5;
}

.requirement-group h3 {
  margin: 0 0 0.875rem;
  font-family: 'RetinaAvenirHeavy', Arial, sans-serif;
  font-size: 1.25rem;
}

.requirement-group ul {
  margin: 0;
  padding-inline-start: 1.25rem;
  line-height: 1.55;
}

.requirement-group li + li {
  margin-top: 0.75rem;
}

.sponsor-list {
  display: grid;
  grid-template-columns: repeat(6, minmax(0, 1fr));
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.sponsor-logo-placeholder {
  display: grid;
  place-items: center;
  aspect-ratio: 1;
  border: 1px solid #111;
  background: #fff;
  color: #111;
}

.jury-list {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.jury-list li {
  flex: 0 0 calc((100% - 2rem) / 3);
  min-width: 0;
}

.jury-card,
.jury-close {
  cursor: pointer;
  background: white;
  color: #111;
  border: 1px solid #111;
}

.jury-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  width: 100%;
  height: 100%;
  min-height: 5rem;
  padding: 0.75rem;
  font: 700 1.125rem 'RetinaAvenirHeavy', Arial, sans-serif;
  text-align: center;
}

.jury-portrait {
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  background: #f2f2f2;
}

.jury-placeholder {
  object-fit: scale-down;
}

.jury-card:hover,
.jury-card:focus-visible {
  background: #111;
  color: #fff;
}

.jury-close:hover {
  background: #f9d342;
}

.jury-dialog {
  width: min(28rem, 90vw);
  border: 0;
  padding: 0;
  overscroll-behavior: contain;
}

.jury-dialog::backdrop {
  background: rgb(0 0 0 / 70%);
}

.jury-dialog article {
  padding: 3.5rem 1.5rem 1.5rem;
  line-height: 1.55;
}

.jury-close {
  position: absolute;
  top: 0.5rem;
  right: 0.5rem;
  width: 44px;
  height: 44px;
  font-size: 1.75rem;
}

.jury-dialog img {
  display: block;
  width: 100%;
  max-height: 40dvh;
  object-fit: contain;
}

.jury-dialog h3 {
  margin: 1rem 0 0.25rem;
  font-size: 1.5rem;
}

@media (max-width: 800px) {
  .deadline-list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .sponsor-list {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .requirements-list {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 620px) {
  .fund-hero::before {
    background-position: 15% center;
    opacity: 0.16;
    mask-image: none;
  }

  .jury-list {
    gap: 0.375rem;
  }

  .jury-list li {
    flex-basis: calc((100% - 0.75rem) / 3);
  }

  .jury-card {
    padding: 0.25rem;
    font-size: clamp(0.8125rem, 3.75vw, 1rem);
    overflow-wrap: anywhere;
  }
}

@media (max-width: 420px) {
  .deadline-list {
    grid-template-columns: 1fr;
  }

  .sponsor-list {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
