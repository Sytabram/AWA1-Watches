<script setup>
import { ref } from 'vue';
defineProps({ item: { type: Object, required: true } });
defineEmits(['open']);
const imageFailed = ref(false);
</script>

<template>
  <article class="card" tabindex="0" role="button"
           @click="$emit('open')" @keydown.enter="$emit('open')" @keydown.space.prevent="$emit('open')">
    <img v-if="!imageFailed" :src="item.image" :alt="item.nom" @error="imageFailed = true">
    <div v-else class="img-fallback">Image indisponible</div>
    <div class="card-body">
      <p class="type">{{ item.type }}</p>
      <h3>{{ item.nom }}</h3>
      <p class="muted">{{ item.diametre_mm }} mm · {{ item.mouvement }}</p>
      <p class="price">CHF {{ item.prix_chf }}.–</p>
    </div>
  </article>
</template>