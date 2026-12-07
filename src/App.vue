<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue';
import { gsap } from 'gsap';
import WatchIcon from './components/WatchIcon.vue';
import WatchModal from './components/WatchModal.vue';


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
  if (reducedMotion.matches) return;
  tl?.kill();
  tl = gsap.timeline()
      .fromTo(count.value, { opacity: 0, y: -10 }, { opacity: 1, y: 0, duration: 0.4, ease: 'power2.out' })
      .fromTo(grid.value.children, { opacity: 0 }, { opacity: 1, duration: 0.4, stagger: 0.05 }, '-=.2');
}

onMounted(async () => {
  observer = new IntersectionObserver(([entry]) => {
    if (!entry.isIntersecting) return;
    entry.target.classList.add('visible');
    observer.unobserve(entry.target);
  }, { threshold: .45 });
  observer.observe(spotlight.value);

  try {
    const response = await fetch('/api/watches');
    if (!response.ok) throw new Error('API indisponible');
    watches.value = await response.json();
  } catch (e) { error.value = e.message; }
  finally { loading.value = false; }
});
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
    <p ref="count" class="muted">{{ filtered.length }} montres Swiss Made</p>
    <div class="filters">
      <button v-for="t in types" :key="t" :class="{ active: t === filter }"
              :aria-pressed="t === filter" @click="selectFilter(t)">{{ t }}</button>
    </div>

    <p v-if="loading">Chargement…</p>
    <p v-if="error" role="alert">{{ error }}</p>
    <section ref="grid" class="grid">
      <article v-for="w in filtered" :key="w.id" class="card" tabindex="0" role="button"
               @click="selected = w" @keydown.enter="selected = w">
        <img :src="w.image" :alt="w.nom">
        <div class="card-body">
          <p class="type">{{ w.type }}</p>
          <h3>{{ w.nom }}</h3>
          <p class="muted">{{ w.diametre_mm }} mm · {{ w.mouvement }}</p>
          <p class="price">CHF {{ w.prix_chf }}.–</p>
        </div>
      </article>
    </section>
  </main>

  <section ref="spotlight" class="spotlight">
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