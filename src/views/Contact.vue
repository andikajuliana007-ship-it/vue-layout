<template>
  <Layout>
    <div class="mb-8">
      <h2 class="text-3xl font-bold text-gray-800 mb-2">📬 Contact</h2>
      <p class="text-gray-500 text-sm">Hubungi kami atau kirim pesan</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <!-- Contact Form -->
      <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-6">
        <h3 class="font-semibold text-gray-800 mb-4">💌 Kirim Pesan</h3>
        <div class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Nama Lengkap</label>
            <input
              v-model="form.name"
              type="text"
              placeholder="Contoh: Andika Juliana"
              class="w-full border border-gray-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
            <input
              v-model="form.email"
              type="email"
              placeholder="contoh@email.com"
              class="w-full border border-gray-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Pesan</label>
            <textarea
              v-model="form.message"
              rows="4"
              placeholder="Tulis pesan kamu di sini..."
              class="w-full border border-gray-200 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent resize-none"
            ></textarea>
          </div>
          <button
            @click="handleSubmit"
            class="w-full bg-blue-600 text-white py-2 rounded-lg text-sm font-medium hover:bg-blue-700 transition-colors"
          >
            Kirim Pesan 🚀
          </button>
          <div v-if="submitted" class="bg-green-50 border border-green-200 rounded-lg p-3 text-sm text-green-700">
            ✅ Pesan berhasil dikirim! Terima kasih, {{ form.name }}.
          </div>
        </div>
      </div>

      <!-- Contact Info -->
      <div class="space-y-4">
        <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-5">
          <h3 class="font-semibold text-gray-800 mb-3">📍 Informasi Kontak</h3>
          <div class="space-y-3">
            <div class="flex items-center gap-3 text-sm text-gray-600">
              <span class="text-lg">🏫</span>
              <div>
                <p class="font-medium text-gray-700">Institusi</p>
                <p>Politeknik TEDC Bandung</p>
              </div>
            </div>
            <div class="flex items-center gap-3 text-sm text-gray-600">
              <span class="text-lg">📍</span>
              <div>
                <p class="font-medium text-gray-700">Lokasi</p>
                <p>Bandung, Jawa Barat</p>
              </div>
            </div>
            <div class="flex items-center gap-3 text-sm text-gray-600">
              <span class="text-lg">📚</span>
              <div>
                <p class="font-medium text-gray-700">Mata Kuliah</p>
                <p>Pemrograman Web 2 · Semester 4</p>
              </div>
            </div>
          </div>
        </div>

        <div class="bg-blue-50 border border-blue-100 rounded-xl p-5">
          <h3 class="font-semibold text-blue-800 mb-2">🔗 Social & Portfolio</h3>
          <div class="space-y-2 text-sm">
            <a href="https://github.com/andikajuliana007" target="_blank"
               class="flex items-center gap-2 text-blue-600 hover:text-blue-800 font-medium">
              🐙 GitHub Profile
            </a>
            <a href="https://calmcornerr.blogspot.com" target="_blank"
               class="flex items-center gap-2 text-blue-600 hover:text-blue-800 font-medium">
              ✍️ Blog · calmcornerr.blogspot.com
            </a>
          </div>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, reactive } from 'vue'
import Layout from '../components/Layout.vue'

const submitted = ref(false)
const form = reactive({ name: '', email: '', message: '' })

function handleSubmit() {
  if (form.name && form.email && form.message) {
    submitted.value = true
    setTimeout(() => { submitted.value = false }, 4000)
  }
}
</script>
