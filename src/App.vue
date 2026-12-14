<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue';
import { gsap } from 'gsap';
import WatchIcon from './components/WatchIcon.vue';
import WatchModal from './components/WatchModal.vue';
import WatchCard from './components/WatchCard.vue';


const watches = ref([]), loading = ref(true), error = ref('');
const featured = computed(() => watches.value.find(w => w.vedette));
const filter = ref('Toutes');
const types = computed(() => ['Toutes', ...new Set(watches.value.map(w => w.type))]);
const filtered = computed(() =>
    filter.value === 'Toutes' ? watches.value : watches.value.filter(w => w.type === filter.value)
);
const grid = ref(null), count = ref(null);
const selected = ref(null);
const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
let tl;
const spotlight = ref(null);
let observer;

async function selectFilter(type) {
  filter.value = type;
  await nextTick();
  if (reducedMotion.matches || !grid.value) return;
  tl?.kill();
  tl = gsap.timeline()
      .fromTo(count.value, { opacity: 0, y: -10 }, { opacity: 1, y: 0, duration: 0.4, ease: 'power2.out' })
      .fromTo(grid.value.children, { opacity: 0 }, { opacity: 1, duration: 0.4, stagger: 0.05 }, '-=.2');
}

const spotlightVisible = ref(false);

onMounted(() => {
  // Reveal the spotlight once 45% of it is visible, then stop watching
  observer = new IntersectionObserver(([entry]) => {
    if (!entry.isIntersecting) return;
    spotlightVisible.value = true;
    observer.disconnect();
  }, { threshold: .45 });
  observer.observe(spotlight.value);

  loadWatches();
});

onUnmounted(() => {
  observer.disconnect();
  tl?.kill(); // no orphan GSAP timeline left running
});

async function loadWatches() {
  loading.value = true;
  error.value = '';
  try {
    const response = await fetch('/api/watches');
    if (!response.ok) throw new Error(`Erreur serveur (${response.status})`);
    watches.value = await response.json();
  } catch (e) {
    // fetch throws a TypeError when the server can't be reached at all
    error.value = e instanceof TypeError ? 'Serveur injoignable' : e.message;
  } finally {
    loading.value = false;
  }
}

</script>

<template>
  <header class="nav">
    <span class="logo">AWA Watches</span>
    <a href="#collection">Catalogue</a>
  </header>

  <section class="hero">
    <div>
      <p class="eyebrow">Collection Tissot · Swiss Made</p>
      <h1>L'art du temps,<br>à votre poignet</h1>
      <p class="lead">Douze montres suisses choisies pour leur élégance et leur fiabilité.</p>
      <a class="btn" href="#collection">Découvrir la collection</a>
    </div>
    <a href="#collection" class="watch-link"><WatchIcon /></a>
  </section>

  <main id="collection">
    <h2 class="section-title">Notre collection</h2>
    <template v-if="watches.length">
      <p ref="count" class="muted">{{ filtered.length }} montres Swiss Made</p>
      <div class="filters">
        <button v-for="t in types" :key="t" :class="{ active: t === filter }"
                :aria-pressed="t === filter" @click="selectFilter(t)">{{ t }}</button>
      </div>
    </template>

    <div v-if="loading" class="state" role="status">
      <span class="loader" aria-hidden="true"></span>
      <p>Nous préparons la collection…</p>
    </div>
    <div v-else-if="error" class="state" role="alert">
      <p class="state-title">La collection est momentanément indisponible</p>
      <p class="muted">Nos montres reviennent dans un instant. ({{ error }})</p>
      <button class="btn" @click="loadWatches">Réessayer</button>
    </div>
    <div v-else-if="!filtered.length" class="state">
      <p class="state-title">Aucune montre pour le moment</p>
      <p class="muted">Notre sélection se renouvelle bientôt, revenez nous voir.</p>
    </div>
    <section v-else ref="grid" class="grid">
      <WatchCard v-for="w in filtered" :key="w.id" :item="w" @open="selected = w" />
    </section>
  </main>

  <section ref="spotlight" class="spotlight" :class="{ visible: spotlightVisible }">
    <img class="reveal" src="/images/jacob-astronomia.jpg" alt="Montre Jacob & Co Astronomia, vue de biais">
    <div class="reveal">
      <p class="eyebrow">L'exception horlogère</p>
      <h2>Jacob & Co</h2>
      <p class="lead">Astronomia</p>
      <p class="muted">Quand l'horlogerie devient un système solaire.</p>
      <a class="btn" href="https://www.jacobandco.com" target="_blank" rel="noopener">Découvrir la marque</a>
    </div>
  </section>

  <WatchModal v-if="selected" :item="selected" @close="selected = null" />

  <footer class="footer">AWA Watches · Projet AWA1 — CPNV</footer>
</template>