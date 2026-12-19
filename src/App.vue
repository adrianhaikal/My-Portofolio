<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue';
import EducationExperience from './components/EducationExperience.vue';

// ─── DATA PROFIL ──────────────────────────────────────────────
const profil = {
  logo:            "Adrian",
  namaPanggilan:   "Adrian",
  namaLengkap:     "Adrian Haikal",
  peran:           "Full-stack Developer, IoT Engineer",
  deskripsiPendek: "",
  email:           ["ikoladrian@gmail.com", "adrianhaikal@proton.me"],
  foto:            "/assets/profile.jpeg",
  statusTersedia:  true,
};

const mailUrl = computed(
  () => `https://mail.google.com/mail/?view=cm&fs=1&to=${profil.email[0]}`
);

const menu = [
  { id: 1, nama: "Beranda", href: "#beranda" },
  { id: 2, nama: "Tentang", href: "#tentang" },
  { id: 3, nama: "Pendidikan & Pengalaman", href: "#pendidikan-pengalaman" },
  { id: 4, nama: "Proyek",  href: "#proyek"  },
  { id: 5, nama: "Kontak",  href: "#kontak"  },
];
const sectionIds = menu.map(m => m.href.slice(1));

const keahlian = [
  { nama: "Vue.js",            ikon: "fa-brands fa-vuejs",          warna: "clr-vue"    },
  { nama: "React",             ikon: "fa-brands fa-react",          warna: "clr-react"  },
  { nama: "JavaScript (ES6+)", ikon: "fa-brands fa-js",             warna: "clr-js"     },
  { nama: "HTML & CSS",        ikon: "fa-brands fa-html5",          warna: "clr-html"   },
  { nama: "Tailwind CSS",      ikon: "fa-solid fa-wind",            warna: "clr-tw"     },
  { nama: "Git & GitHub",      ikon: "fa-brands fa-github",         warna: "clr-git"    },
  { nama: "Gin Framework",     ikon: "fa-brands fa-golang",         warna: "clr-go"     },
  { nama: "MySQL",             ikon: "fa-solid fa-database",        warna: "clr-mysql"  },
  { nama: "PHP",               ikon: "fa-brands fa-php",            warna: "clr-php"    },
  { nama: "Python & OpenCV",   ikon: "fa-brands fa-python",         warna: "clr-python" },
];

// github / link diisi null jika belum ada → tombolnya otomatis disembunyikan
const proyek = [
  {
    id: 1,
    judul: "Activity Monitoring System",
    deskripsi: "Aplikasi pemantauan aktivitas pada komputer Windows dengan integrasi webcam dan perekaman layar.",
    teknologi: [
      { nama: "Python",  ikon: "fa-brands fa-python" },
      { nama: "OpenCV",  img: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/opencv/opencv-original.svg" },
      { nama: "MSS",     ikon: "fa-solid fa-desktop" },
      { nama: "Pywin32", ikon: "fa-brands fa-windows" },
      { nama: "Numpy",   img: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" },
    ],
    github: "https://github.com/Theikol/WhatIsHeDoing-.git",
    link: null,
  },
  {
    id: 2,
    judul: "Katalog Film & Film Populer",
    deskripsi: "Situs katalog film berbasis TMDB API dengan fitur pencarian, trailer, dan daftar tontonan.",
    teknologi: [
      { nama: "React",      ikon: "fa-brands fa-react" },
      { nama: "Gin",        ikon: "fa-brands fa-golang" },
      { nama: "MySQL",      ikon: "fa-solid fa-database" },
      { nama: "Cloudflare", ikon: "fa-solid fa-cloud" },
      { nama: "API",        ikon: "fa-solid fa-plug" },
    ],
    github: null,
    link: "https://ikolcineverse.online",
  },
  {
    id: 3,
    judul: "Dashboard Keuangan",
    deskripsi: "Sistem pencatatan pemasukan dan pengeluaran serta ringkasan keuangan dengan PHP dan MySQL.",
    teknologi: [
      { nama: "PHP",    ikon: "fa-brands fa-php" },
      { nama: "MySQL",  ikon: "fa-solid fa-database" },
      { nama: "Apache", ikon: "fa-solid fa-server" },
      { nama: "HTML",   ikon: "fa-brands fa-html5" },
      { nama: "CSS",    ikon: "fa-brands fa-css3-alt" },
    ],
    github: "https://github.com/Theikol/FinancialManagement.git",
    link: null,
  },
  {
    id: 4, // sebelumnya duplikat id 3 → bikin :key bentrok
    judul: "Deteksi Getaran dan Peringatan Gempa Bumi",
    deskripsi: "Rekayasa IoT untuk deteksi getaran dan peringatan dini gempa bumi yang terintegrasi dengan perangkat lunak dan server terkait.",
    teknologi: [
      { nama: "C++",        ikon: "fa-solid fa-microchip" },
      { nama: "MySQL",      ikon: "fa-solid fa-database" },
      { nama: "React",      ikon: "fa-brands fa-react" },
      { nama: "JavaScript", ikon: "fa-brands fa-js" },
      { nama: "HTML",       ikon: "fa-brands fa-html5" },
      { nama: "CSS",        ikon: "fa-brands fa-css3-alt" },
    ],
    github: "https://github.com/Theikol/Earthquake-Warning.git",
    link: null,
  },
  {
    id: 5, // sebelumnya duplikat id 3 → bikin :key bentrok
    judul: "Bakery Ecommerce",
    deskripsi: "Platform e-commerce untuk toko bakery dengan fitur penjualan online dan manajemen inventaris.",
    teknologi: [
      { nama: "Laravel",           ikon: "fa-brands fa-laravel" },
      { nama: "PHP",               ikon: "fa-brands fa-php" },
      { nama: "MySQL",             ikon: "fa-solid fa-database" },
      { nama: "Blade",             ikon: "fa-solid fa-code" },
      { nama: "Tailwind CSS",      ikon: "fa-solid fa-wind" },
      { nama: "JavaScript",        ikon: "fa-brands fa-js" },
      { nama: "Scikit-learn",      ikon: "fa-solid fa-brain" },
      { nama: "Numpy",             img: "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" },
      { nama: "Colorama",          ikon: "fa-solid fa-palette" },
      { nama: "Python-Levenshtein", ikon: "fa-solid fa-spell-check" },
      { nama: "Tabulate",          ikon: "fa-solid fa-table-list" },
    ],
    github: "https://github.com/adrianhaikal/BakeryRefactor.git",
    link: null,
  },
];

const sosial = computed(() => [
  { nama: "GitHub",    url: "https://github.com/Theikol",                       ikon: "fa-brands fa-github"      },
  { nama: "LinkedIn",  url: "https://www.linkedin.com/in/adrian-haikal-akbar-60aa03320",  ikon: "fa-brands fa-linkedin-in" },
  { nama: "Instagram", url: "https://instagram.com/adrianhaikall_",             ikon: "fa-brands fa-instagram"   },
  {nama: "Monnet", url: "https://share.monnett.social/u/nathanln_?lang=en", ikon: "fa-solid fa-circle-nodes" },
  { nama: "Email",     url: mailUrl.value,                                      ikon: "fa-regular fa-envelope"   },
]);

// ─── TEMA (tersimpan + ikut preferensi sistem) ────────────────
const isDark = ref(true);

const applyTheme = () => {
  document.documentElement.setAttribute('data-theme', isDark.value ? 'dark' : 'light');
};
const toggleTheme = () => {
  isDark.value = !isDark.value;
  applyTheme();
  try { localStorage.setItem('theme', isDark.value ? 'dark' : 'light'); } catch { /* abaikan */ }
};
const initTheme = () => {
  let saved = null;
  try { saved = localStorage.getItem('theme'); } catch { /* abaikan */ }
  isDark.value = saved
    ? saved === 'dark'
    : window.matchMedia('(prefers-color-scheme: dark)').matches;
  applyTheme();
};

// ─── UI STATE ─────────────────────────────────────────────────
const menuTerbuka   = ref(false);
const isScrolled    = ref(false);
const activeSection = ref('beranda');
const fotoError     = ref(false);

// ─── SCROLL HANDLER (dibatasi 1x per frame) ───────────────────
let ticking = false;
const updateScroll = () => {
  isScrolled.value = window.scrollY > 20;

  const nearBottom =
    window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 4;

  if (nearBottom) {
    activeSection.value = sectionIds[sectionIds.length - 1];
  } else {
    for (const id of sectionIds) {
      const el = document.getElementById(id);
      if (el && el.getBoundingClientRect().top <= 100) activeSection.value = id;
    }
  }
  ticking = false;
};
const handleScroll = () => {
  if (ticking) return;
  ticking = true;
  requestAnimationFrame(updateScroll);
};

const handleKey = (e) => {
  if (e.key === 'Escape') menuTerbuka.value = false;
};
const handleResize = () => {
  if (window.innerWidth >= 768) menuTerbuka.value = false;
};

// ─── SCROLL REVEAL ────────────────────────────────────────────
let observer = null;
const initReveal = () => {
  const items = document.querySelectorAll('.reveal');
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  if (reduce || !('IntersectionObserver' in window)) {
    items.forEach(el => el.classList.add('revealed'));
    return;
  }
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          e.target.classList.add('revealed');
          observer.unobserve(e.target);
        }
      });
    },
    { threshold: 0.12, rootMargin: '0px 0px -40px 0px' }
  );
  items.forEach(el => observer.observe(el));
};

// ─── LIFECYCLE (satu onMounted saja) ──────────────────────────
onMounted(async () => {
  initTheme();
  window.addEventListener('scroll', handleScroll, { passive: true });
  window.addEventListener('keydown', handleKey);
  window.addEventListener('resize', handleResize);
  updateScroll();
  await nextTick();
  initReveal();
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
  window.removeEventListener('keydown', handleKey);
  window.removeEventListener('resize', handleResize);
  observer?.disconnect();
});
</script>

<template>
  <div class="site-wrapper">
    <a href="#konten-utama" class="skip-link">Lewati ke konten</a>

    <div class="bg-grid" aria-hidden="true"></div>

    <!-- ═══════════════ NAVIGASI ═══════════════ -->
    <nav class="navbar" :class="{ scrolled: isScrolled }" aria-label="Navigasi utama">
      <div class="container nav-inner">
        <a href="#beranda" class="logo">{{ profil.logo }}<span class="accent">.</span></a>

        <ul class="nav-links" role="list">
          <li v-for="item in menu" :key="item.id">
            <a
              :href="item.href"
              class="nav-link"
              :class="{ active: activeSection === item.href.slice(1) }"
              :aria-current="activeSection === item.href.slice(1) ? 'true' : undefined"
            >{{ item.nama }}</a>
          </li>
        </ul>

        <div class="nav-right">
          <button
            class="theme-btn"
            type="button"
            @click="toggleTheme"
            :aria-label="isDark ? 'Ganti ke mode terang' : 'Ganti ke mode gelap'"
            :title="isDark ? 'Mode terang' : 'Mode gelap'"
          >
            <i :class="isDark ? 'fa-solid fa-sun' : 'fa-solid fa-moon'" aria-hidden="true"></i>
          </button>

          <button
            class="menu-btn"
            type="button"
            :class="{ open: menuTerbuka }"
            @click="menuTerbuka = !menuTerbuka"
            :aria-expanded="menuTerbuka"
            aria-controls="mobile-menu"
            aria-label="Buka/tutup menu"
          >
            <span></span><span></span><span></span>
          </button>
        </div>
      </div>

      <Transition name="slide-down">
        <div v-show="menuTerbuka" id="mobile-menu" class="mobile-menu">
          <a
            v-for="item in menu"
            :key="item.id"
            :href="item.href"
            class="mobile-link"
            @click="menuTerbuka = false"
          >{{ item.nama }}</a>
        </div>
      </Transition>
    </nav>

    <main id="konten-utama" tabindex="-1">
      <!-- ═══════════════ HERO ═══════════════ -->
      <section id="beranda" class="hero">
        <div class="container hero-inner">
          <div class="hero-text">
            <p class="hero-greeting reveal" style="--delay:.1s">
              <span class="dot" aria-hidden="true"></span> Halo, saya
            </p>
            <h1 class="hero-name reveal" style="--delay:.25s">
              {{ profil.namaLengkap }}<span class="accent">.</span>
            </h1>
            <p class="hero-sub reveal" style="--delay:.4s">
              <em>{{ profil.peran }}</em>
            </p>
            <p class="hero-desc reveal" style="--delay:.55s">
              {{ profil.deskripsiPendek }}
            </p>

            <div v-if="profil.statusTersedia" class="badge reveal" style="--delay:.65s">
              <span class="badge-dot" aria-hidden="true"></span>
              Terbuka untuk peluang baru
            </div>

            <div class="hero-cta reveal" style="--delay:.7s">
              <a href="#proyek" class="btn-primary">Lihat proyek</a>
              <a href="#kontak" class="btn-outline">Hubungi saya</a>
            </div>
          </div>

          <div class="hero-photo reveal" style="--delay:.3s">
            <div class="photo-frame">
              <img
                v-if="profil.foto && !fotoError"
                :src="profil.foto"
                :alt="`Foto ${profil.namaLengkap}`"
                class="photo-img"
                width="360"
                height="410"
                @error="fotoError = true"
              />
              <div v-else class="photo-placeholder">
                <i class="fa-regular fa-user photo-icon" aria-hidden="true"></i>
                <p class="photo-hint">Foto belum tersedia</p>
                <code class="photo-code">profil.foto = '/assets/profile.jpeg'</code>
              </div>
              <div class="photo-border" aria-hidden="true"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- ═══════════════ TENTANG ═══════════════ -->
      <section id="tentang" class="section bg-alt" aria-labelledby="judul-tentang">
        <div class="container">
          <div class="section-heading reveal">
            <span class="section-num">01.</span>
            <h2 id="judul-tentang" class="section-title">Tentang Saya</h2>
            <div class="section-line"></div>
          </div>

          <div class="about-grid">
            <div class="about-text">
              <p class="reveal" style="--delay:.1s">
                Halo, saya <strong>{{ profil.namaPanggilan }}</strong>. Mahasiswa Informatika Universitas Paramadina yang sedang mengembangkan kemampuan di bidang pengembangan web, rekayasa Internet of Things (IoT), dan infrastruktur teknologi. Memiliki pengalaman mengembangkan aplikasi berbasis web menggunakan PHP, Laravel, MySQL, JavaScript, React, serta Go, sekaligus membangun dan mengelola lingkungan server berbasis Linux dan Docker. Terbiasa mengerjakan proyek mulai dari perancangan, implementasi, hingga pemecahan masalah teknis. Memiliki semangat belajar tinggi, kemampuan berpikir sistematis, dan antusiasme untuk mengembangkan solusi teknologi yang inovatif, efisien, serta memberikan manfaat nyata.
              </p>
              <p class="reveal" style="--delay:.2s">
                Saya berfokus pada antarmuka yang jelas dan solusi yang fungsional,
                menggunakan <span class="accent-text">Vue.js, React</span> serta teknologi web lainnya.
              </p>
            </div>

            <div class="skill-card reveal" style="--delay:.15s">
              <h3 class="skill-title">
                <i class="fa-solid fa-code accent-text" aria-hidden="true"></i>
                Teknologi yang saya kuasai
              </h3>
              <ul class="skill-grid" role="list">
                <li
                  v-for="(skill, i) in keahlian"
                  :key="skill.nama"
                  class="skill-item reveal"
                  :style="`--delay:${0.1 + i * 0.05}s`"
                >
                  <i :class="[skill.ikon, skill.warna]" aria-hidden="true"></i>
                  <span>{{ skill.nama }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- ═══════════════ PENDIDIKAN & PENGALAMAN ═══════════════ -->
      <EducationExperience />

      <!-- ═══════════════ PROYEK ═══════════════ -->
      <section id="proyek" class="section" aria-labelledby="judul-proyek">
        <div class="container">
          <div class="section-heading reveal">
            <span class="section-num">03.</span>
            <h2 id="judul-proyek" class="section-title">Project Yang Telah Saya Kerjakan</h2>
            <div class="section-line"></div>
          </div>

          <div class="projects-grid">
            <article
              v-for="(p, i) in proyek"
              :key="p.id"
              class="project-card reveal"
              :style="`--delay:${i * 0.1}s`"
            >
              <div class="project-top">
                <i class="fa-regular fa-folder project-folder" aria-hidden="true"></i>
                <div class="project-links">
                  <a v-if="p.github" :href="p.github" target="_blank" rel="noopener noreferrer"
                     :aria-label="`Kode sumber ${p.judul} di GitHub`">
                    <i class="fa-brands fa-github" aria-hidden="true"></i>
                  </a>
                  <a v-if="p.link" :href="p.link" target="_blank" rel="noopener noreferrer"
                     :aria-label="`Buka demo ${p.judul}`">
                    <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i>
                  </a>
                </div>
              </div>
              <h3 class="project-title">{{ p.judul }}</h3>
              <p class="project-desc">{{ p.deskripsi }}</p>
              <ul class="project-tech" role="list">
                <li v-for="tech in p.teknologi" :key="tech.nama" class="tech-item">
                  <i v-if="tech.ikon" :class="tech.ikon" aria-hidden="true"></i>
                  <img v-else-if="tech.img" :src="tech.img" alt="" class="tech-img" loading="lazy" />
                  <span>{{ tech.nama }}</span>
                </li>
              </ul>
            </article>
          </div>
        </div>
      </section>

      <!-- ═══════════════ KONTAK ═══════════════ -->
      <section id="kontak" class="section bg-alt" aria-labelledby="judul-kontak">
        <div class="container">
          <div class="contact-wrap reveal">
            <p class="contact-eyebrow">
              <span class="section-num">04.</span> Apa Selanjutnya?
            </p>
            <h2 id="judul-kontak" class="contact-title">Mari Terhubung</h2>
            <p class="contact-desc">
              Saya terbuka untuk peluang kerja, kolaborasi, atau obrolan seputar teknologi.
              Silakan kirim pesan melalui email.
            </p>
            <a :href="mailUrl" target="_blank" rel="noopener noreferrer" class="btn-outline btn-lg">
              Kirim email <i class="fa-regular fa-paper-plane" aria-hidden="true"></i>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- ═══════════════ FOOTER ═══════════════ -->
    <footer class="footer">
      <div class="footer-social lg-hide">
        <a v-for="s in sosial" :key="s.nama" :href="s.url" target="_blank" rel="noopener noreferrer" :aria-label="s.nama">
          <i :class="s.ikon" aria-hidden="true"></i>
        </a>
      </div>
      <p>© {{ new Date().getFullYear() }} <span class="accent-text">{{ profil.namaPanggilan }}</span>. Hak cipta dilindungi.</p>
      <p class="footer-sub">Dibuat dengan Vue 3</p>
    </footer>

    <!-- Sidebar (desktop lebar) -->
    <aside class="sidebar-social" aria-label="Tautan sosial">
      <ul role="list">
        <li v-for="s in sosial" :key="s.nama">
          <a :href="s.url" target="_blank" rel="noopener noreferrer" :aria-label="s.nama">
            <i :class="s.ikon" aria-hidden="true"></i>
          </a>
        </li>
      </ul>
    </aside>

    <aside class="sidebar-email" aria-label="Email">
      <a :href="mailUrl" target="_blank" rel="noopener noreferrer" class="email-link">{{ profil.email }}</a>
    </aside>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,400&family=DM+Mono:wght@400;500&display=swap');

/* ─── TEMA GELAP (default) ─────────────────────────────────── */
:root,
[data-theme="dark"] {
  color-scheme: dark;
  --bg:         #111715;
  --bg-alt:     #151d1a;
  --surface:    #1b2420;
  --border:     rgba(255,255,255,.08);
  --accent:     #91b6a3;
  --accent-2:   #91b6a3;
  --accent-dim: rgba(145,182,163,.12);
  --text:       #c5cec8;
  --text-dim:   #9aa8a0;
  --heading:    #f0f3f0;
  --grid-line:  rgba(145,182,163,.018);
  --glow:       rgba(145,182,163,.045);
  --nav-bg:     rgba(17,23,21,.9);
  --menu-bg:    rgba(17,23,21,.98);
  --scrollbar:  #43574c;
}

/* ─── TEMA TERANG ──────────────────────────────────────────── */
[data-theme="light"] {
  color-scheme: light;
  --bg:         #f6f7f4;
  --bg-alt:     #eef1ed;
  --surface:    #ffffff;
  --border:     rgba(31,55,43,.12);
  --accent:     #356c52;
  --accent-2:   #356c52;
  --accent-dim: rgba(53,108,82,.09);
  --text:       #39463e;
  --text-dim:   #59675e;
  --heading:    #17251c;
  --grid-line:  rgba(53,108,82,.025);
  --glow:       rgba(53,108,82,.045);
  --nav-bg:     rgba(246,247,244,.9);
  --menu-bg:    rgba(246,247,244,.98);
  --scrollbar:  #b8c6bc;
}

/* ─── TOKEN BERSAMA ────────────────────────────────────────── */
:root {
  --font-head: 'Syne', system-ui, sans-serif;
  --font-body: 'DM Sans', system-ui, sans-serif;
  --font-mono: 'DM Mono', ui-monospace, monospace;
  --radius: 12px;
  --trans: .25s ease;

  --clr-vue:    #42d392;
  --clr-react:  #61dafb;
  --clr-js:     #f7df1e;
  --clr-html:   #e44d26;
  --clr-tw:     #38bdf8;
  --clr-git:    #a0a0b8;
  --clr-go:     #00ADD8;
  --clr-mysql:  #00758F;
  --clr-php:    #9b7fd4;
  --clr-python: #8ca9c4;
}

/* ─── RESET & BASE ─────────────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; font-size: 16px; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--font-body);
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
  transition: background .3s ease, color .3s ease;
}
img { max-width: 100%; }
section[id] { scroll-margin-top: 4.5rem; }   /* judul tidak tertutup navbar saat klik menu */
::selection { background: var(--accent); color: #fff; }
::-webkit-scrollbar       { width: 6px; }
::-webkit-scrollbar-track { background: var(--bg); }
::-webkit-scrollbar-thumb { background: var(--scrollbar); border-radius: 3px; }
::-webkit-scrollbar-thumb:hover { background: var(--accent); }

/* Fokus keyboard yang jelas */
:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; border-radius: 4px; }

.skip-link {
  position: fixed; top: .5rem; left: .5rem; z-index: 200;
  background: var(--accent); color: #fff; padding: .5rem 1rem; border-radius: 8px;
  text-decoration: none; transform: translateY(-200%);
  transition: transform var(--trans);
}
.skip-link:focus { transform: none; }

/* ─── LAYOUT ───────────────────────────────────────────────── */
.site-wrapper { position: relative; min-height: 100vh; overflow-x: clip; }
.container    { max-width: 1100px; margin-inline: auto; padding-inline: clamp(1.25rem, 5vw, 2rem); }

.bg-grid {
  position: fixed; inset: 0; z-index: 0; pointer-events: none;
  background-image:
    linear-gradient(var(--grid-line) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid-line) 1px, transparent 1px);
  background-size: 60px 60px;
  mask-image: radial-gradient(ellipse 80% 80% at 50% 20%, black, transparent);
}

/* ─── SCROLL REVEAL ────────────────────────────────────────── */
.reveal {
  opacity: 0;
  transform: translateY(28px);
  transition: opacity .6s cubic-bezier(.25,.8,.25,1) var(--delay, 0s),
              transform .6s cubic-bezier(.25,.8,.25,1) var(--delay, 0s);
}
.reveal.revealed { opacity: 1; transform: none; }

/* ─── NAVBAR ───────────────────────────────────────────────── */
.navbar {
  position: fixed; top: 0; width: 100%; z-index: 100;
  padding: .875rem 0;
  transition: background var(--trans), box-shadow var(--trans), backdrop-filter var(--trans);
}
.navbar.scrolled {
  background: var(--nav-bg);
  backdrop-filter: blur(16px);
  box-shadow: 0 1px 0 var(--border);
}
.nav-inner { display: flex; align-items: center; justify-content: space-between; }

.logo {
  font-family: var(--font-head); font-weight: 800; font-size: 1.5rem;
  color: var(--heading); text-decoration: none; letter-spacing: -.02em;
  transition: color var(--trans);
}
.logo:hover { color: var(--accent); }

.nav-links { list-style: none; display: flex; gap: 2rem; }
.nav-link {
  font-size: .875rem; font-weight: 500; color: var(--text);
  text-decoration: none; letter-spacing: .02em;
  position: relative; padding-bottom: 2px;
  transition: color var(--trans);
}
.nav-link::after {
  content: ''; position: absolute; bottom: 0; left: 0;
  width: 0; height: 1.5px;
  background: linear-gradient(90deg, var(--accent), var(--accent-2));
  transition: width var(--trans);
}
.nav-link:hover, .nav-link.active { color: var(--accent); }
.nav-link:hover::after, .nav-link.active::after { width: 100%; }

.nav-right { display: flex; align-items: center; gap: .75rem; }

.theme-btn {
  background: var(--surface); border: 1px solid var(--border);
  color: var(--text); font-size: 1rem;
  width: 36px; height: 36px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer;
  transition: color var(--trans), background var(--trans), border-color var(--trans), transform var(--trans);
}
.theme-btn:hover { color: var(--accent); border-color: var(--accent); transform: rotate(20deg); }

.menu-btn {
  display: none; flex-direction: column; gap: 5px;
  background: none; border: none; cursor: pointer; padding: 8px;
}
.menu-btn span {
  display: block; width: 22px; height: 2px;
  background: var(--text); border-radius: 2px;
  transform-origin: center;
  transition: transform .3s ease, opacity .3s ease;
}
.menu-btn.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
.menu-btn.open span:nth-child(2) { opacity: 0; }
.menu-btn.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

.mobile-menu {
  display: flex; flex-direction: column;
  background: var(--menu-bg);
  backdrop-filter: blur(20px);
  border-top: 1px solid var(--border);
  padding: 1rem 0;
}
.mobile-link {
  padding: .75rem 1.5rem; color: var(--text);
  text-decoration: none; font-weight: 500;
  transition: color var(--trans), padding-left var(--trans);
}
.mobile-link:hover { color: var(--accent); padding-left: 2rem; }

.slide-down-enter-active, .slide-down-leave-active { transition: transform .3s ease, opacity .3s ease; }
.slide-down-enter-from, .slide-down-leave-to { transform: translateY(-12px); opacity: 0; }

/* ─── HERO ─────────────────────────────────────────────────── */
.hero {
  min-height: 100vh;
  min-height: 100svh;
  display: flex; align-items: center;
  padding-top: 5rem; padding-bottom: 3rem;
  position: relative;
}
.hero::before {
  content: ''; position: absolute;
  top: -10%; left: 50%; transform: translateX(-50%);
  width: min(700px, 100%); height: 500px;
  background: radial-gradient(ellipse, var(--glow) 0%, transparent 70%);
  pointer-events: none;
}
.hero-inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem; align-items: center;
}

.hero-greeting {
  display: flex; align-items: center; gap: .6rem;
  font-family: var(--font-mono); font-size: .875rem;
  color: var(--accent); margin-bottom: 1rem;
}
.dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: var(--accent); flex-shrink: 0;
  animation: pulse 2s infinite;
}
@keyframes pulse {
  0%,100% { box-shadow: 0 0 0 0 color-mix(in srgb, var(--accent) 50%, transparent); }
  50%      { box-shadow: 0 0 0 6px transparent; }
}

.hero-name {
  font-family: var(--font-head);
  font-size: clamp(2.8rem, 6vw, 4.5rem);
  font-weight: 800; line-height: 1.05;
  color: var(--heading); letter-spacing: -.03em; margin-bottom: .5rem;
}
.accent { color: var(--accent); }

.hero-sub {
  font-family: var(--font-head);
  font-size: clamp(1.6rem, 3.5vw, 2.6rem);
  font-weight: 700; color: var(--text-dim);
  margin-bottom: 1.25rem; letter-spacing: -.02em; line-height: 1.2;
}
.hero-sub em { color: var(--accent); font-style: normal; }

.hero-desc {
  font-size: 1.0625rem; color: var(--text);
  max-width: 500px; margin-bottom: 1.5rem; line-height: 1.8;
}

.badge {
  display: inline-flex; align-items: center; gap: .5rem;
  background: var(--accent-dim); border: 1px solid color-mix(in srgb, var(--accent) 30%, transparent);
  color: var(--accent); font-size: .8rem; font-family: var(--font-mono);
  padding: .35rem .9rem; border-radius: 999px; margin-bottom: 2rem;
}
.badge-dot {
  width: 7px; height: 7px; border-radius: 50%;
  background: var(--accent); animation: pulse 2s infinite;
}

.hero-cta { display: flex; gap: 1rem; flex-wrap: wrap; }

/* Foto profil */
.hero-photo { display: flex; justify-content: center; }
.photo-frame {
  position: relative; isolation: isolate;
  width: min(360px, 100%); aspect-ratio: 360 / 410;
}
.photo-img {
  width: 100%; height: 100%;
  object-fit: cover; object-position: center;
  border-radius: var(--radius); display: block;
  filter: grayscale(8%);
  transition: filter var(--trans);
}
[data-theme="light"] .photo-img { filter: grayscale(5%); }
.photo-frame:hover .photo-img { filter: none; transform: translateY(-4px); }

.photo-placeholder {
  width: 100%; height: 100%; border-radius: var(--radius);
  background: var(--surface); border: 1.5px dashed color-mix(in srgb, var(--accent) 40%, transparent);
  display: flex; flex-direction: column;
  align-items: center; justify-content: center; gap: .75rem;
  text-align: center; padding: 1.5rem;
}
.photo-icon { font-size: 3rem; color: var(--text-dim); }
.photo-hint { font-size: .875rem; color: var(--text-dim); }
.photo-code {
  font-family: var(--font-mono); font-size: .7rem;
  color: var(--accent); background: var(--accent-dim);
  padding: .3rem .6rem; border-radius: 6px; word-break: break-all;
}
.photo-border {
  display: none;
}
.photo-frame:hover .photo-border { transform: translate(4px, -4px); }

/* ─── SECTIONS ─────────────────────────────────────────────── */
.section { padding: 6rem 0; position: relative; }
.bg-alt  { background: var(--bg-alt); transition: background .3s ease; }

.section-heading { display: flex; align-items: center; gap: 1rem; margin-bottom: 3.5rem; }
.section-num   { font-family: var(--font-mono); color: var(--accent); font-size: .875rem; }
.section-title {
  font-family: var(--font-head); font-weight: 700;
  font-size: clamp(1.5rem, 3vw, 2rem); color: var(--heading);
}
.section-line { flex-grow: 1; height: 1px; background: var(--border); max-width: 280px; }

/* Tentang */
.about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 3.5rem; align-items: start; }
.about-text p { color: var(--text); line-height: 1.85; margin-bottom: 1.25rem; font-size: 1.0625rem; }
.accent-text  { color: var(--accent); font-weight: 600; }

.skill-card {
  background: var(--surface); border: 1px solid var(--border);
  border-radius: var(--radius); padding: 2rem;
  transition: background .3s ease, border-color .3s ease;
}
.skill-title {
  font-family: var(--font-head); font-weight: 700;
  color: var(--heading); font-size: 1rem; margin-bottom: 1.5rem;
  display: flex; align-items: center; gap: .6rem;
}
.skill-grid { display: grid; grid-template-columns: 1fr 1fr; gap: .875rem; list-style: none; }
.skill-item {
  display: flex; align-items: center; gap: .625rem;
  color: var(--text); font-size: .9375rem; font-weight: 500;
}
.skill-item i { font-size: 1.125rem; width: 1.25rem; text-align: center; }

.clr-vue    { color: var(--clr-vue); }
.clr-react  { color: var(--clr-react); }
.clr-js     { color: var(--clr-js); }
.clr-html   { color: var(--clr-html); }
.clr-tw     { color: var(--clr-tw); }
.clr-git    { color: var(--clr-git); }
.clr-go     { color: var(--clr-go); }
.clr-mysql  { color: var(--clr-mysql); }
.clr-php    { color: var(--clr-php); }
.clr-python { color: var(--clr-python); }

/* Proyek */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(280px, 100%), 1fr));
  gap: 1.5rem;
}
.project-card {
  background: var(--surface); border: 1px solid var(--border);
  border-radius: var(--radius); padding: 2rem;
  display: flex; flex-direction: column; gap: .875rem;
  transition: border-color var(--trans), transform var(--trans), box-shadow var(--trans), background .3s ease;
}
.project-card:hover {
  border-color: color-mix(in srgb, var(--accent) 40%, transparent);
  transform: translateY(-6px);
  box-shadow: 0 20px 40px rgba(0,0,0,.18);
}
.project-top { display: flex; justify-content: space-between; align-items: center; }
.project-folder { font-size: 2.25rem; color: var(--accent); }
.project-links { display: flex; gap: 1rem; }
.project-links a {
  color: var(--text-dim); font-size: 1.125rem;
  transition: color var(--trans); text-decoration: none;
}
.project-links a:hover { color: var(--accent); }
.project-title {
  font-family: var(--font-head); font-weight: 700;
  font-size: 1.1875rem; color: var(--heading); line-height: 1.3;
  transition: color var(--trans);
}
.project-card:hover .project-title { color: var(--accent); }
.project-desc { color: var(--text-dim); font-size: .9375rem; line-height: 1.7; flex-grow: 1; }
.project-tech { display: flex; flex-wrap: wrap; gap: .5rem .875rem; list-style: none; }

.tech-item {
  display: flex; align-items: center; gap: 6px;
  font-family: var(--font-mono); font-size: .75rem; color: var(--text-dim);
}
.tech-item i { font-size: .9rem; }
.tech-img { width: 14px; height: 14px; object-fit: contain; }

/* Kontak */
.contact-wrap    { text-align: center; max-width: 580px; margin-inline: auto; }
.contact-eyebrow { font-family: var(--font-mono); font-size: .875rem; color: var(--accent); margin-bottom: .75rem; }
.contact-title   {
  font-family: var(--font-head); font-weight: 800;
  font-size: clamp(2rem, 5vw, 3.25rem); color: var(--heading);
  letter-spacing: -.03em; margin-bottom: 1.25rem;
}
.contact-desc { color: var(--text); line-height: 1.8; margin-bottom: 2.5rem; }

/* Tombol */
.btn-primary, .btn-outline {
  display: inline-flex; align-items: center; gap: .5rem;
  font-family: var(--font-head); font-weight: 700; font-size: .9375rem;
  border-radius: 8px; padding: .75rem 1.75rem;
  cursor: pointer; text-decoration: none;
  transition: all var(--trans);
}
.btn-primary {
  background: var(--accent);
  color: var(--bg); border: 2px solid var(--accent);
}
.btn-primary:hover { opacity: .9; box-shadow: 0 0 24px var(--accent-dim); transform: translateY(-2px); }
.btn-outline { background: transparent; color: var(--accent); border: 2px solid var(--accent); }
.btn-outline:hover { background: var(--accent-dim); transform: translateY(-2px); }
.btn-lg { padding: .9rem 2.25rem; font-size: 1rem; }

/* Footer */
.footer {
  padding: 2.5rem 1rem; text-align: center;
  border-top: 1px solid var(--border);
  font-size: .85rem; color: var(--text-dim);
}
.footer-social { display: flex; justify-content: center; gap: 1.5rem; margin-bottom: 1rem; }
.footer-social a { color: var(--text-dim); font-size: 1.125rem; text-decoration: none; transition: color var(--trans); }
.footer-social a:hover { color: var(--accent); }
.footer-sub { margin-top: .35rem; font-size: .75rem; }

/* Sidebar (hanya di layar lebar agar tidak menimpa konten) */
.sidebar-social, .sidebar-email {
  display: none; position: fixed; bottom: 0; z-index: 50;
  flex-direction: column; align-items: center;
}
.sidebar-social { left: clamp(1rem, 2vw, 2.5rem); gap: 1.5rem; }
.sidebar-social::after, .sidebar-email::after {
  content: ''; display: block; width: 1px; height: 6rem;
  background: var(--text-dim); margin-top: 1.5rem;
}
.sidebar-social ul { list-style: none; display: flex; flex-direction: column; gap: 1.25rem; }
.sidebar-social a { color: var(--text-dim); font-size: 1.0625rem; text-decoration: none; transition: color var(--trans), transform var(--trans); }
.sidebar-social a:hover { color: var(--accent); transform: translateY(-3px); }
.sidebar-email { right: clamp(1rem, 2vw, 2.5rem); }
.email-link {
  writing-mode: vertical-rl; font-family: var(--font-mono);
  font-size: .75rem; letter-spacing: .12em; color: var(--text-dim);
  text-decoration: none; margin-bottom: 1.5rem;
  transition: color var(--trans);
}
.email-link:hover { color: var(--accent); }

/* ─── RESPONSIVE ───────────────────────────────────────────── */
@media (min-width: 1200px) {
  .sidebar-social, .sidebar-email { display: flex; }
  .lg-hide { display: none; }
}
@media (max-width: 767px) {
  .nav-links { display: none; }
  .menu-btn  { display: flex; }
  .hero-inner { grid-template-columns: 1fr; text-align: center; gap: 2.5rem; }
  .hero-photo { order: -1; }
  .photo-frame { width: min(300px, 80%); }
  .hero-cta { justify-content: center; }
  .hero-desc { margin-inline: auto; }
  .hero-greeting { justify-content: center; }
  .about-grid { grid-template-columns: 1fr; }
  .section-line { display: none; }
  .section { padding: 4.5rem 0; }
}
@media (max-width: 480px) {
  .hero-name { font-size: 2.4rem; }
  .skill-grid { grid-template-columns: 1fr; }
}

/* Hormati preferensi "kurangi gerakan" */
@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  *, *::before, *::after { animation: none !important; transition-duration: .01ms !important; }
  .reveal { opacity: 1; transform: none; }
}
</style>