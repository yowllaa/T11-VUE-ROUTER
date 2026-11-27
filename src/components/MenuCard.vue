<script setup>
import { RouterLink } from 'vue-router'
const props = defineProps({ item: { type: Object, required: true } })
const formatPrice = (value) => new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 }).format(value)
</script>

<template>
  <article class="menu-card">
    <RouterLink :to="`/menu/${item.id}`" class="card-art" :class="`art-${item.color}`" :aria-label="`Lihat detail ${item.name}`">
      <span class="art-orbit orbit-one"></span><span class="art-orbit orbit-two"></span>
      <span class="food-emoji">{{ item.emoji }}</span>
      <span class="card-tag">{{ item.tag }}</span>
      <span class="art-number">{{ String(item.id).padStart(2, '0') }}</span>
    </RouterLink>
    <div class="card-info">
      <div class="card-title-row"><h3>{{ item.name }}</h3><span class="category-label">{{ item.category }}</span></div>
      <p>{{ item.description }}</p>
      <div class="card-bottom"><strong>{{ formatPrice(item.price) }}</strong><RouterLink :to="`/menu/${item.id}`" class="round-link" aria-label="Lihat detail">↗</RouterLink></div>
    </div>
  </article>
</template>
