<template>
  <Layout>
    <!-- Hero Section -->
    <div class="mb-8">
      <h2 class="text-3xl font-bold text-gray-800 mb-2">🏠 Selamat Datang di Home</h2>
      <p class="text-gray-500 text-sm">Praktikum Pertemuan 14 · Layouting Vue 3</p>
    </div>

    <!-- Info Banner -->
    <div class="bg-blue-600 text-white rounded-xl p-6 mb-8 shadow-md">
      <h3 class="text-lg font-semibold mb-1">Apa itu Layout di Vue 3?</h3>
      <p class="text-blue-100 text-sm leading-relaxed">
        Layout adalah kerangka antarmuka pengguna yang memiliki bagian tetap (Header & Sidebar)
        dan bagian konten utama yang berubah sesuai halaman. Dengan layout, kode lebih modular dan tidak duplikatif.
      </p>
    </div>

    <!-- Cards Grid -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 mb-8">
      <div class="bg-white rounded-xl p-5 shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
        <div class="text-3xl mb-3">⚡</div>
        <h4 class="font-semibold text-gray-800 mb-1">Vue 3 + Vite</h4>
        <p class="text-sm text-gray-500">Setup cepat dengan Vite sebagai bundler modern.</p>
      </div>
      <div class="bg-white rounded-xl p-5 shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
        <div class="text-3xl mb-3">🎨</div>
        <h4 class="font-semibold text-gray-800 mb-1">Tailwind CSS</h4>
        <p class="text-sm text-gray-500">Utility-first CSS framework untuk styling cepat dan konsisten.</p>
      </div>
      <div class="bg-white rounded-xl p-5 shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
        <div class="text-3xl mb-3">🔀</div>
        <h4 class="font-semibold text-gray-800 mb-1">Vue Router</h4>
        <p class="text-sm text-gray-500">Navigasi antar halaman tanpa reload (SPA).</p>
      </div>
    </div>

    <!-- Konsep Slot -->
    <div class="bg-yellow-50 border border-yellow-200 rounded-xl p-5">
      <h3 class="font-semibold text-yellow-800 mb-2">💡 Konsep &lt;slot /&gt;</h3>
      <p class="text-sm text-yellow-700 leading-relaxed">
        Konten yang kamu lihat di area ini (kanan) dirender melalui <code class="bg-yellow-100 px-1 rounded">&lt;slot /&gt;</code> di dalam
        <code class="bg-yellow-100 px-1 rounded">Layout.vue</code>. Setiap halaman punya konten berbeda,
        tapi Header & Sidebar tetap sama. Klik menu di sidebar untuk membuktikannya!
      </p>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '../components/Layout.vue'
</script>
