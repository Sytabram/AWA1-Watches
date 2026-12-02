<script setup>
import { onMounted, ref } from 'vue';
import { gsap } from 'gsap';

defineProps({ item: { type: Object, required: true } });
const emit = defineEmits(['close']);
const dialog = ref(null), image = ref(null), details = ref(null);
const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
let tl;

onMounted(() => {
  dialog.value.showModal();
  if (reducedMotion.matches) return;
  tl = gsap.timeline()
      .fromTo(dialog.value, { opacity: 0, y: 30 }, { opacity: 1, y: 0, duration: 0.4, ease: 'power2.out' })
      .fromTo(image.value, { opacity: 0, scale: 0.8 }, { opacity: 1, scale: 1, duration: 0.5, ease: 'back.out(1.7)' }, '-=.2')
      .fromTo(details.value.children, { opacity: 0, x: 20 }, { opacity: 1, x: 0, duration: 0.3, stagger: 0.08 }, '-=.3');
});

function close() {
  if (!tl) return finish();
  tl.eventCallback('onReverseComplete', finish).timeScale(2).reverse();
}

function finish() {
  dialog.value.close();
  emit('close');
}
</script>

<template>
  <dialog ref="dialog" class="modal" aria-labelledby="modal-title"
          @cancel.prevent="close" @click.self="close">
    <div class="modal-content">
      <button class="modal-close" aria-label="Fermer" @click="close">×</button>
      <img ref="image" :src="item.image" :alt="item.nom">
      <div ref="details" class="modal-details">
        <p class="type">{{ item.type }}</p>
        <h3 id="modal-title">{{ item.nom }}</h3>
        <p class="muted">{{ item.diametre_mm }} mm · {{ item.mouvement }}</p>
        <p class="price">CHF {{ item.prix_chf }}.–</p>
        <a v-if="item.url" class="btn" :href="item.url" target="_blank" rel="noopener">Voir chez Tissot</a>
      </div>
    </div>
  </dialog>
</template>