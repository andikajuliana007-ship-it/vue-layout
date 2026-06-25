<template>
  <Layout>
    <div class="mb-8">
      <h2 class="text-3xl font-bold text-gray-800 mb-2">ℹ️ About</h2>
      <p class="text-gray-500 text-sm">Tentang project dan developer</p>
    </div>

    <!-- Profile Card -->
    <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-6 mb-6 flex flex-col md:flex-row gap-6 items-center">
      <div class="w-24 h-24 bg-blue-600 rounded-full flex items-center justify-center text-4xl flex-shrink-0">
        👨‍💻
      </div>
      <div>
        <h3 class="text-xl font-bold text-gray-800">Andika Juliana</h3>
        <p class="text-blue-600 font-medium text-sm mb-1">NIM: D112421076</p>
        <p class="text-gray-500 text-sm">Mahasiswa D4 Teknik Informatika · Semester 4</p>
        <p class="text-gray-500 text-sm">Politeknik TEDC Bandung</p>
        <div class="flex gap-2 mt-3 flex-wrap">
          <span class="bg-blue-100 text-blue-700 text-xs px-2 py-1 rounded-full font-medium">Vue 3</span>
          <span class="bg-green-100 text-green-700 text-xs px-2 py-1 rounded-full font-medium">Tailwind CSS</span>
          <span class="bg-purple-100 text-purple-700 text-xs px-2 py-1 rounded-full font-medium">Fullstack Dev</span>
        </div>
      </div>
    </div>

    <!-- About This Project -->
    <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-6 mb-6">
      <h3 class="font-semibold text-gray-800 mb-3">📌 Tentang Project Ini</h3>
      <ul class="space-y-2 text-sm text-gray-600">
        <li class="flex items-start gap-2"><span class="text-green-500 mt-0.5">✔</span> Implementasi Layout Vue 3 dengan komponen Header, Sidebar, dan Main Content</li>
        <li class="flex items-start gap-2"><span class="text-green-500 mt-0.5">✔</span> Routing antar halaman menggunakan Vue Router (SPA)</li>
        <li class="flex items-start gap-2"><span class="text-green-500 mt-0.5">✔</span> Responsive design menggunakan Tailwind CSS breakpoints</li>
        <li class="flex items-start gap-2"><span class="text-green-500 mt-0.5">✔</span> Penggunaan <code class="bg-gray-100 px-1 rounded">&lt;slot /&gt;</code> untuk konten dinamis per halaman</li>
        <li class="flex items-start gap-2"><span class="text-green-500 mt-0.5">✔</span> Halaman tambahan: Portfolio & Blog (pengembangan tugas)</li>
      </ul>
    </div>

    <!-- Tech Stack -->
    <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
      <div class="bg-green-50 border border-green-100 rounded-xl p-4 text-center">
        <div class="text-2xl mb-2">💚</div>
        <p class="text-xs font-semibold text-green-800">Vue 3</p>
        <p class="text-xs text-green-600">v3.4+</p>
      </div>
      <div class="bg-cyan-50 border border-cyan-100 rounded-xl p-4 text-center">
        <div class="text-2xl mb-2">💨</div>
        <p class="text-xs font-semibold text-cyan-800">Tailwind CSS</p>
        <p class="text-xs text-cyan-600">v3.4+</p>
      </div>
      <div class="bg-purple-50 border border-purple-100 rounded-xl p-4 text-center">
        <div class="text-2xl mb-2">🔀</div>
        <p class="text-xs font-semibold text-purple-800">Vue Router</p>
        <p class="text-xs text-purple-600">v4.3+</p>
      </div>
      <div class="bg-yellow-50 border border-yellow-100 rounded-xl p-4 text-center">
        <div class="text-2xl mb-2">⚡</div>
        <p class="text-xs font-semibold text-yellow-800">Vite</p>
        <p class="text-xs text-yellow-600">v5.2+</p>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '../components/Layout.vue'
</script>
