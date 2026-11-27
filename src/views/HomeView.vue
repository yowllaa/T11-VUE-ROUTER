<script setup>
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import MenuCard from '../components/MenuCard.vue'
import { menuItems } from '../data/menu.js'
const featured = computed(() => menuItems.slice(0, 3))
</script>

<template>
  <section class="hero-section">
    <div class="hero-copy">
      <span class="eyebrow"><span class="eyebrow-dot"></span> YOUR EVERYDAY COFFEE SPOT</span>
      <h1>Good coffee.<br /><em>Better</em> days.</h1>
      <p>Small moments deserve something special. Find your favorite sip, a little bite, and a cozy corner to stay awhile.</p>
      <div class="hero-actions"><RouterLink to="/menu" class="button-primary">Discover our menu <span>↗</span></RouterLink><a href="#story" class="text-link">Our little story <span>↓</span></a></div>
      <div class="hero-meta"><span>☕ Crafted with care</span><span>✳ Fresh every day</span></div>
    </div>
    <div class="hero-visual">
      <div class="hero-photo-art">
        <div class="sun-disc"></div><div class="coffee-cup"><div class="cup-coffee"><span>bb</span></div><div class="cup-handle"></div></div>
        <div class="hero-leaf leaf-a">✦</div><div class="hero-leaf leaf-b">✳</div>
        <div class="hero-stamp">SLOW<br />DOWN<br /><span>•</span> SIP <span>•</span></div>
      </div>
      <div class="hero-caption"><span>01 / 08</span><span>Find your daily ritual</span></div>
    </div>
    <div class="hero-side-note">COFFEE · PASTRY · GOOD MOOD</div>
  </section>

  <section class="featured-section section-wrap">
    <div class="section-heading"><div><span class="eyebrow">A FEW FAVORITES</span><h2>Made to make<br />you <em>stay.</em></h2></div><RouterLink to="/menu" class="text-link">See everything <span>↗</span></RouterLink></div>
    <div class="menu-grid featured-grid"><MenuCard v-for="item in featured" :key="item.id" :item="item" /></div>
  </section>

  <section id="story" class="story-strip">
    <div class="story-symbol">✳</div><div><span class="eyebrow">A PLACE FOR THE PAUSE</span><h2>Not just coffee.<br /><em>A little reset.</em></h2></div><p>We believe the best things happen between the first sip and the last bite. Come as you are, take your time, and make today a little softer.</p><RouterLink to="/tentang" class="button-outline">Get to know us ↗</RouterLink>
  </section>
</template>
