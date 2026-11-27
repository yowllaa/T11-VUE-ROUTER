<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { RouterLink } from 'vue-router'
import { menuItems } from '../data/menu.js'
const route = useRoute()
const item = computed(() => menuItems.find(menu => menu.id === Number(route.params.id)))
const formatPrice = (value) => new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 }).format(value)
</script>

<template>
  <section v-if="item" class="detail-page section-wrap">
    <RouterLink to="/menu" class="back-link">← Back to menu</RouterLink>
    <div class="detail-layout">
      <div class="detail-art" :class="`art-${item.color}`"><span class="art-orbit orbit-one"></span><span class="art-orbit orbit-two"></span><span class="detail-emoji">{{ item.emoji }}</span><span class="detail-art-caption">BREW & BITE<br />MENU COLLECTION</span><span class="detail-id">{{ String(item.id).padStart(2, '0') }}</span></div>
      <div class="detail-copy"><span class="eyebrow">{{ item.category.toUpperCase() }} · {{ item.tag.toUpperCase() }}</span><h1>{{ item.name }}<em>.</em></h1><div class="detail-price">{{ formatPrice(item.price) }}</div><p class="detail-description">{{ item.description }}</p><div class="detail-divider"></div><h3>What's inside</h3><ul class="ingredient-list"><li v-for="ingredient in item.ingredients" :key="ingredient"><span>✳</span>{{ ingredient }}</li></ul><div class="availability"><span class="status-dot"></span> Available today</div><RouterLink to="/menu" class="button-primary">Explore other menu <span>↗</span></RouterLink></div>
    </div>
  </section>
  <section v-else class="not-found-content"><span class="error-code">404</span><h1>Menu not found.</h1><p>Hmm, menu yang kamu cari belum ada di daftar kami.</p><RouterLink to="/menu" class="button-primary">Back to menu ↗</RouterLink></section>
</template>
