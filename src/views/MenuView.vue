<script setup>
import { computed, ref } from 'vue'
import MenuCard from '../components/MenuCard.vue'
import { menuItems } from '../data/menu.js'
const categories = ['All menu', 'Coffee', 'Non-coffee', 'Pastry', 'Dessert', 'Food']
const selected = ref('All menu')
const filteredItems = computed(() => selected.value === 'All menu' ? menuItems : menuItems.filter(item => item.category === selected.value))
</script>

<template>
  <section class="page-intro menu-intro"><span class="eyebrow">THE GOOD STUFF</span><h1>Something for<br /><em>every mood.</em></h1><p>From your first coffee to that afternoon treat. Browse our little collection of things made with love.</p><span class="menu-count">{{ menuItems.length }} GOOD THINGS, MADE FRESH</span></section>
  <section class="menu-list-section section-wrap">
    <div class="filter-bar"><span class="filter-label">FILTER BY</span><div class="filter-pills"><button v-for="category in categories" :key="category" @click="selected = category" :class="{ selected: selected === category }">{{ category }}</button></div><span class="results-count">{{ filteredItems.length }} items</span></div>
    <div class="menu-grid"><MenuCard v-for="item in filteredItems" :key="item.id" :item="item" /></div>
    <div v-if="filteredItems.length === 0" class="empty-state">No menu found for this category.</div>
  </section>
</template>
