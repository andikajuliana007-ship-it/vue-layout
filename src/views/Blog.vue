<template>
  <Layout>
    <div class="mb-8">
      <h2 class="text-3xl font-bold text-gray-800 mb-2">📝 Blog</h2>
      <p class="text-gray-500 text-sm">Catatan belajar dan artikel seputar web development</p>
    </div>

    <!-- Featured Post -->
    <div class="bg-gradient-to-r from-blue-600 to-blue-800 text-white rounded-xl p-6 mb-6 shadow-md">
      <span class="text-xs bg-white/20 px-2 py-1 rounded-full font-medium mb-3 inline-block">📌 Featured</span>
      <h3 class="text-xl font-bold mb-2">Belajar Vue 3 dari Nol: Layout & Routing</h3>
      <p class="text-blue-100 text-sm leading-relaxed mb-3">
        Di artikel ini kita bahas cara bikin layout modular di Vue 3 menggunakan komponen Header, Sidebar,
        dan slot. Plus integrasi Tailwind CSS untuk responsive design.
      </p>
      <div class="flex items-center gap-3 text-xs text-blue-200">
        <span>👤 Andika Juliana</span>
        <span>·</span>
        <span>📅 Juni 2025</span>
        <span>·</span>
        <span>⏱ 5 menit baca</span>
      </div>
    </div>

    <!-- Blog List -->
    <div class="space-y-4">
      <div
        v-for="post in posts"
        :key="post.id"
        class="bg-white rounded-xl shadow-sm border border-gray-100 p-5 hover:shadow-md transition-shadow flex gap-4"
      >
        <div :class="`w-14 h-14 rounded-xl flex items-center justify-center text-2xl flex-shrink-0 ${post.bg}`">
          {{ post.emoji }}
        </div>
        <div class="flex-1 min-w-0">
          <div class="flex items-start justify-between gap-2 mb-1">
            <h4 class="font-semibold text-gray-800 text-sm leading-snug">{{ post.title }}</h4>
            <span :class="`text-xs px-2 py-0.5 rounded-full font-medium flex-shrink-0 ${post.tagColor}`">{{ post.tag }}</span>
          </div>
          <p class="text-xs text-gray-500 mb-2">{{ post.excerpt }}</p>
          <div class="flex items-center gap-2 text-xs text-gray-400">
            <span>📅 {{ post.date }}</span>
            <span>·</span>
            <span>⏱ {{ post.readTime }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- CTA -->
    <div class="mt-6 text-center p-6 bg-gray-100 rounded-xl">
      <p class="text-gray-600 text-sm mb-3">Mau baca artikel lengkapnya?</p>
      <a
        href="https://calmcornerr.blogspot.com"
        target="_blank"
        class="inline-block bg-blue-600 text-white text-sm font-medium px-5 py-2 rounded-lg hover:bg-blue-700 transition-colors"
      >
        Kunjungi Blog Lengkap ✍️
      </a>
    </div>
  </Layout>
</template>

<script setup>
import Layout from '../components/Layout.vue'

const posts = [
  {
    id: 1, emoji: '🧩', title: 'Memahami Konsep Slot di Vue 3', tag: 'Vue',
    tagColor: 'bg-green-100 text-green-700', bg: 'bg-green-50',
    excerpt: 'Slot adalah cara Vue untuk membuat komponen yang fleksibel dan bisa diisi konten dari luar.',
    date: 'Mei 2025', readTime: '4 menit'
  },
  {
    id: 2, emoji: '🎨', title: 'Tailwind CSS Breakpoints: Responsive Design Mudah', tag: 'CSS',
    tagColor: 'bg-cyan-100 text-cyan-700', bg: 'bg-cyan-50',
    excerpt: 'Cara pakai sm:, md:, lg:, xl: prefix di Tailwind untuk bikin tampilan responsif.',
    date: 'Mei 2025', readTime: '3 menit'
  },
  {
    id: 3, emoji: '🔀', title: 'Vue Router: SPA Tanpa Reload', tag: 'Router',
    tagColor: 'bg-purple-100 text-purple-700', bg: 'bg-purple-50',
    excerpt: 'Implementasi Vue Router untuk navigasi antar halaman tanpa full page reload.',
    date: 'April 2025', readTime: '5 menit'
  },
  {
    id: 4, emoji: '⚡', title: 'Kenapa Vite Lebih Cepat dari Webpack?', tag: 'Tooling',
    tagColor: 'bg-yellow-100 text-yellow-700', bg: 'bg-yellow-50',
    excerpt: 'Vite memanfaatkan ES modules native dan HMR yang super cepat untuk DX yang lebih baik.',
    date: 'April 2025', readTime: '6 menit'
  },
]
</script>
