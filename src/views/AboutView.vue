<script setup>
import { menuItems } from "../data/menu.js";
// Ganti identitas di bawah ini dengan nama dan NIM kamu sebelum screenshot dan submit.
const studentName = "Baiq Erwina Yolanda";
const studentNim = "F1D02410039";
</script>

<template>
  <section class="about-page section-wrap">
    <div class="about-hero">
      <span class="eyebrow">A LITTLE ABOUT THIS PROJECT</span>
      <h1>Built for a class.<br /><em>Designed with love.</em></h1>
      <p>
        Brew & Bite is a small menu catalog made as a Vue 3 and Vue Router
        learning project. The idea is simple: make browsing a café menu feel as
        warm as walking into one.
      </p>
    </div>
    <div class="about-content-grid">
      <div class="about-card identity-card">
        <span class="eyebrow">STUDENT DETAILS</span>
        <div class="identity-mark">b<span>.</span></div>
        <dl>
          <div>
            <dt>Name</dt>
            <dd>{{ studentName }}</dd>
          </div>
          <div>
            <dt>NIM</dt>
            <dd>{{ studentNim }}</dd>
          </div>
          <div>
            <dt>Course</dt>
            <dd>Pemrograman Web Lanjut</dd>
          </div>
        </dl>
      </div>
      <div class="about-card project-card">
        <span class="eyebrow">PROJECT SNAPSHOT</span>
        <div class="snapshot-number">
          {{ menuItems.length }}<span>menu items</span>
        </div>
        <p>
          Data menu disimpan dalam array lokal di folder <code>src/data/</code>.
          Detail menu diakses melalui parameter ID pada Vue Router.
        </p>
        <div class="tech-tags">
          <span>Vue 3</span><span>Vue Router</span><span>Vite</span
          ><span>JavaScript</span>
        </div>
        <div class="route-list">
          <div><span>/</span><b>Home</b></div>
          <div><span>/menu</span><b>Menu Catalog</b></div>
          <div><span>/menu/:id</span><b>Menu Detail</b></div>
          <div><span>/tentang</span><b>About</b></div>
        </div>
      </div>
    </div>
    <div class="about-quote">
      <span>“</span>
      <p>Good things take time.<br />So does a good cup of coffee.</p>
      <small>BREW & BITE</small>
    </div>
  </section>
</template>
