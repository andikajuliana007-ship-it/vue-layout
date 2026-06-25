<template>
  <Layout>
    <div class="mb-8">
      <h2 class="text-3xl font-bold text-gray-800 mb-2">💼 Portfolio</h2>
      <p class="text-gray-500 text-sm">Koleksi project yang telah dikerjakan</p>
    </div>

    <!-- Filter Tabs -->
    <div class="flex gap-2 mb-6 flex-wrap">
      <button
        v-for="tab in tabs"
        :key="tab"
        @click="activeTab = tab"
        :class="[
          'px-4 py-2 rounded-full text-sm font-medium transition-colors',
          activeTab === tab
            ? 'bg-blue-600 text-white'
            : 'bg-white text-gray-600 border border-gray-200 hover:border-blue-300'
        ]"
      >
        {{ tab }}
      </button>
    </div>

    <!-- Project Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-5">
      <div
        v-for="project in filteredProjects"
        :key="project.id"
        class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden hover:shadow-md transition-shadow group"
      >
        <div :class="`h-36 flex items-center justify-center text-5xl ${project.bg}`">
          {{ project.emoji }}
        </div>
        <div class="p-5">
          <div class="flex items-start justify-between mb-2">
            <h4 class="font-semibold text-gray-800">{{ project.name }}</h4>
            <span :class="`text-xs px-2 py-0.5 rounded-full font-medium ${project.tagColor}`">{{ project.tag }}</span>
          </div>
          <p class="text-sm text-gray-500 mb-3">{{ project.desc }}</p>
          <div class="flex gap-1 flex-wrap">
            <span v-for="tech in project.techs" :key="tech"
              class="text-xs bg-gray-100 text-gray-600 px-2 py-0.5 rounded">{{ tech }}</span>
          </div>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, computed } from 'vue'
import Layout from '../components/Layout.vue'

const activeTab = ref('Semua')
const tabs = ['Semua', 'Web', 'AI/ML', 'Design']

const projects = [
  {
    id: 1, emoji: '🏪', name: 'TechStore', tag: 'Web', tagColor: 'bg-blue-100 text-blue-700',
    desc: 'Katalog produk dengan Vue.js dan Vuex state management.', bg: 'bg-blue-50',
    techs: ['Vue.js', 'Vuex', 'Bootstrap'], category: 'Web'
  },
  {
    id: 2, emoji: '👗', name: 'Lumière Store', tag: 'Web', tagColor: 'bg-purple-100 text-purple-700',
    desc: 'Fashion store frontend dengan vanilla JS dan animasi CSS.', bg: 'bg-purple-50',
    techs: ['HTML', 'CSS', 'JavaScript'], category: 'Web'
  },
  {
    id: 3, emoji: '🏭', name: 'WMS Frontend', tag: 'Web', tagColor: 'bg-green-100 text-green-700',
    desc: 'Production & Warehouse Management System frontend.', bg: 'bg-green-50',
    techs: ['Next.js 14', 'TypeScript', 'Tailwind'], category: 'Web'
  },
  {
    id: 4, emoji: '🧠', name: 'Hoax Detector', tag: 'AI/ML', tagColor: 'bg-red-100 text-red-700',
    desc: 'Deteksi berita hoax menggunakan IndoBERT dan OCR.', bg: 'bg-red-50',
    techs: ['Python', 'IndoBERT', 'OCR'], category: 'AI/ML'
  },
  {
    id: 5, emoji: '🌿', name: 'Floraku App', tag: 'Design', tagColor: 'bg-emerald-100 text-emerald-700',
    desc: 'UI/UX design untuk aplikasi perawatan tanaman di Figma.', bg: 'bg-emerald-50',
    techs: ['Figma', 'User Research', 'Wireframe'], category: 'Design'
  },
  {
    id: 6, emoji: '✂️', name: "Gentlemen's Heritage", tag: 'Design', tagColor: 'bg-amber-100 text-amber-700',
    desc: 'Brand identity untuk barbershop dengan HTML brand guide.', bg: 'bg-amber-50',
    techs: ['HTML', 'CSS', 'Inkscape', 'Branding'], category: 'Design'
  },
]

const filteredProjects = computed(() =>
  activeTab.value === 'Semua' ? projects : projects.filter(p => p.category === activeTab.value)
)
</script>
