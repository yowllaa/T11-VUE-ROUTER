<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="app-shell">
    <header class="site-header">
      <RouterLink to="/" class="brand" aria-label="Brew and Bite home">
        <span class="brand-mark">b<span>.</span></span>
        <span class="brand-name">brew<span>&</span>bite</span>
      </RouterLink>
      <nav class="main-nav" aria-label="Navigasi utama">
        <RouterLink to="/" exact-active-class="active">Home</RouterLink>
        <RouterLink to="/menu" active-class="active">Our Menu</RouterLink>
        <RouterLink to="/tentang" active-class="active">About</RouterLink>
      </nav>
      <RouterLink to="/menu" class="header-cta">Explore menu <span>↗</span></RouterLink>
    </header>

    <main>
      <RouterView />
    </main>

    <footer class="site-footer">
      <div class="footer-brand"><span class="brand-mark">b<span>.</span></span><span>brew&bite</span></div>
      <p>Made for slow mornings & good conversations.</p>
      <span class="footer-note">A little café menu project · Vue Router</span>
    </footer>
  </div>
</template>
