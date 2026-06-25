# Vue Layout App — Praktikum Pertemuan 14

Proyek ini dibuat sebagai tugas **Praktikum Pertemuan 14: Layouting Vue 3**  
**Politeknik TEDC Bandung** · D4 Teknik Informatika · Semester 4

## 👤 Identitas
- **Nama**: Andika Juliana  
- **NIM**: D112421076

## 🛠️ Tech Stack
- **Vue 3** — Frontend framework
- **Vue Router 4** — SPA routing
- **Tailwind CSS v3** — Utility-first styling
- **Vite** — Build tool

## 📁 Struktur File
```
src/
├── assets/
│   └── main.css          ← Tailwind directives
├── components/
│   ├── Header.vue         ← Komponen header tetap
│   ├── Sidebar.vue        ← Komponen sidebar navigasi
│   └── Layout.vue         ← Wrapper layout dengan <slot />
├── views/
│   ├── Home.vue           ← Halaman utama
│   ├── About.vue          ← Halaman about
│   ├── Contact.vue        ← Halaman contact (+ form interaktif)
│   ├── Portfolio.vue      ← Halaman portfolio (pengembangan)
│   └── Blog.vue           ← Halaman blog (pengembangan)
├── router/
│   └── index.js           ← Konfigurasi Vue Router
├── App.vue
└── main.js
```

## 🚀 Cara Menjalankan

```bash
# 1. Clone repository
git clone https://github.com/USERNAME/vue-layout-app.git
cd vue-layout-app

# 2. Install dependencies
npm install

# 3. Jalankan development server
npm run dev

# 4. Buka di browser
# http://localhost:5173
```

## 📦 Build Production

```bash
npm run build
npm run preview
```

## 📌 Fitur
- ✅ Layout modular: Header, Sidebar, Main Content
- ✅ Navigasi SPA tanpa reload via Vue Router
- ✅ Responsive design (mobile & desktop)
- ✅ Active state pada menu sidebar
- ✅ 5 halaman: Home, About, Contact, Portfolio, Blog
- ✅ Form interaktif di halaman Contact
- ✅ Filter kategori di halaman Portfolio
