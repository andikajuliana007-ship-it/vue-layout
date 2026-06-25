<template>
  <aside class="bg-gray-100 w-full md:w-60 min-h-screen p-6 shadow-md flex-shrink-0">
    <p class="text-xs font-semibold text-gray-400 uppercase tracking-widest mb-4">Menu</p>
    <nav class="space-y-2">
      <RouterLink
        to="/"
        class="flex items-center gap-2 px-3 py-2 rounded-lg text-gray-700 hover:bg-blue-100 hover:text-blue-700 transition-colors font-medium"
        active-class="bg-blue-600 text-white hover:bg-blue-700 hover:text-white"
      >
        🏠 Home
      </RouterLink>
      <RouterLink
        to="/about"
        class="flex items-center gap-2 px-3 py-2 rounded-lg text-gray-700 hover:bg-blue-100 hover:text-blue-700 transition-colors font-medium"
        active-class="bg-blue-600 text-white hover:bg-blue-700 hover:text-white"
      >
        ℹ️ About
      </RouterLink>
      <RouterLink
        to="/contact"
        class="flex items-center gap-2 px-3 py-2 rounded-lg text-gray-700 hover:bg-blue-100 hover:text-blue-700 transition-colors font-medium"
        active-class="bg-blue-600 text-white hover:bg-blue-700 hover:text-white"
      >
        📬 Contact
      </RouterLink>
      <RouterLink
        to="/portfolio"
        class="flex items-center gap-2 px-3 py-2 rounded-lg text-gray-700 hover:bg-blue-100 hover:text-blue-700 transition-colors font-medium"
        active-class="bg-blue-600 text-white hover:bg-blue-700 hover:text-white"
      >
        💼 Portfolio
      </RouterLink>
      <RouterLink
        to="/blog"
        class="flex items-center gap-2 px-3 py-2 rounded-lg text-gray-700 hover:bg-blue-100 hover:text-blue-700 transition-colors font-medium"
        active-class="bg-blue-600 text-white hover:bg-blue-700 hover:text-white"
      >
        📝 Blog
      </RouterLink>
    </nav>

    <div class="mt-8 p-3 bg-blue-50 rounded-lg border border-blue-100">
      <p class="text-xs text-blue-600 font-medium">💡 Tip</p>
      <p class="text-xs text-gray-500 mt-1">Klik menu di atas untuk berpindah halaman tanpa reload!</p>
    </div>
  </aside>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>
