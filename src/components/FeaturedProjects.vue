<template>
  <section id="projects" class="mx-auto max-w-7xl px-4 py-24 sm:px-6 lg:px-8">
    <div class="mb-14 flex items-end justify-between gap-6">
      <div>
        <p class="text-sm font-medium uppercase tracking-[0.32em] text-cyan-300">Featured Projects</p>
        <h2 class="mt-4 text-3xl font-black text-white sm:text-4xl">Products that solve real problems.</h2>
      </div>
      <div class="hidden h-px flex-1 bg-gradient-to-r from-cyan-500/30 to-transparent md:block"></div>
    </div>

    <div class="grid gap-8">
      <article v-for="project in projects" :key="project.title" data-aos="fade-up" class="group overflow-hidden rounded-[2rem] border border-white/10 bg-slate-900/70 shadow-2xl shadow-slate-950/40">
        <div class="grid gap-0 lg:grid-cols-[1.15fr_0.85fr]">
          <BazaarPreview
            v-if="project.bazaarPreview"
            :tags="project.tags"
          />
          <MusicPreview
            v-else-if="project.musicPreview"
            :tags="project.tags"
          />
          <GuideSightPreview
            v-else-if="project.interactivePreview"
            :image="project.image"
            :title="project.title"
            :tags="project.tags"
          />
          <div v-else class="relative min-h-[260px] overflow-hidden">
            <img :src="project.image" :alt="project.title" class="h-full w-full object-cover transition duration-700 group-hover:scale-105" />
            <div class="absolute inset-0 bg-gradient-to-r from-slate-950/75 via-slate-900/30 to-transparent"></div>
            <div class="absolute bottom-5 left-5 flex flex-wrap gap-2">
              <span v-for="tag in project.tags" :key="tag" class="rounded-full border border-white/20 bg-slate-900/75 px-2.5 py-1 text-[10px] uppercase tracking-[0.18em] text-slate-200">{{ tag }}</span>
            </div>
          </div>

          <div class="p-6 sm:p-8">
            <div class="flex items-center justify-between gap-3">
              <h3 class="text-2xl font-bold text-white">{{ project.title }}</h3>
              <span class="rounded-full border border-cyan-400/30 bg-cyan-500/10 px-2 py-1 text-[10px] uppercase tracking-[0.18em] text-cyan-300">{{ project.type }}</span>
            </div>

            <p class="mt-4 text-base leading-7 text-slate-300">{{ project.description }}</p>

            <div class="mt-6 space-y-3">
              <div v-for="item in project.highlights" :key="item" class="flex gap-3 text-sm text-slate-200">
                <span class="mt-1.5 h-2 w-2 shrink-0 rounded-full bg-cyan-400"></span>
                <span>{{ item }}</span>
              </div>
            </div>

            <div v-if="project.contributions && project.contributions.length" class="mt-6 rounded-2xl border border-white/10 bg-slate-950/50 p-4">
              <div class="mb-3 text-xs uppercase tracking-[0.22em] text-cyan-300">My Contributions</div>
              <ul class="space-y-2 text-sm text-slate-300">
                <li v-for="contribution in project.contributions" :key="contribution" class="flex gap-3">
                  <span class="mt-1.5 h-2 w-2 shrink-0 rounded-full bg-violet-400"></span>
                  <span>{{ contribution }}</span>
                </li>
              </ul>
            </div>

            <div class="mt-6 flex flex-wrap gap-3">
              <a :href="project.github" target="_blank" rel="noopener noreferrer" class="rounded-full border border-slate-700 px-4 py-2 text-sm font-medium text-slate-100 transition hover:border-cyan-400 hover:text-cyan-300">GitHub</a>
              <a :href="project.demo" target="_blank" rel="noopener noreferrer" class="rounded-full bg-gradient-to-r from-cyan-500 to-blue-600 px-4 py-2 text-sm font-medium text-white shadow-lg shadow-cyan-500/20 transition hover:translate-y-[-1px]">{{ project.demoLabel || 'Live Demo' }}</a>
              <a
                v-for="link in project.extraLinks || []"
                :key="link.label"
                :href="link.href"
                target="_blank"
                rel="noopener noreferrer"
                class="rounded-full border border-amber-400/40 bg-amber-500/10 px-4 py-2 text-sm font-medium text-amber-200 transition hover:border-amber-300 hover:bg-amber-500/20"
              >
                {{ link.label }}
              </a>
              <a
                v-if="project.apkDownload"
                :href="project.apkDownload"
                :download="project.apkFilename || 'app.apk'"
                class="inline-flex items-center gap-2 rounded-full border border-emerald-400/40 bg-emerald-500/10 px-4 py-2 text-sm font-medium text-emerald-200 shadow-lg shadow-emerald-500/10 transition hover:translate-y-[-1px] hover:border-emerald-300 hover:bg-emerald-500/20"
              >
                <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
                  <polyline points="7 10 12 15 17 10" />
                  <line x1="12" y1="15" x2="12" y2="3" />
                </svg>
                <span>{{ project.apkButtonLabel || 'Download Android APK' }}</span>
              </a>
              <a
                v-for="apk in project.apkVariants || []"
                :key="apk.filename"
                :href="apk.href"
                :download="apk.filename"
                class="inline-flex items-center gap-1.5 rounded-full border border-emerald-400/25 bg-slate-950/70 px-3.5 py-2 text-xs font-medium text-emerald-200 transition hover:border-emerald-300 hover:bg-emerald-500/15"
              >
                <span>↓ {{ apk.label }}</span>
                <span class="text-emerald-300/70">({{ apk.size }})</span>
              </a>
            </div>
            <p v-if="project.apkNote" class="mt-3 text-xs leading-5 text-slate-400">
              {{ project.apkNote }}
            </p>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import BazaarPreview from './BazaarPreview.vue'
import MusicPreview from './MusicPreview.vue'
import GuideSightPreview from './GuideSightPreview.vue'
import recipejoyImage from '../assets/recipejoy.png'
import assistiveImage from '../assets/AsistiveMob.png'
import erpImage from '../assets/StockErp.png'
import studentImage from '../assets/school_management.png'
import bazaarApk from '../assets/Bazaar.apk'
import musicAppApk from '../assets/MYmusic.apk'
import guideSightArm64Apk from '../assets/GuideSight-arm64-v8a.apk'
import guideSightArmv7Apk from '../assets/GuideSight-armeabi-v7a.apk'
import guideSightX86Apk from '../assets/GuideSight-x86_64.apk'

const projects = [
  {
    title: 'Bazaar — Cross-Platform Classifieds Marketplace (Web & Android)',
    type: 'Flutter + FastAPI / Full-Stack',
    bazaarPreview: true,
    tags: ['Flutter (Web & Android)', 'Riverpod', 'go_router', 'Python 3.12', 'FastAPI', 'PostgreSQL (Neon)', 'WebSockets', 'Supabase Storage', 'Render', 'Vercel'],
    description: 'A commercial-grade C2C classifieds marketplace built from a single Flutter codebase (serving Web on Vercel and an installable Android APK) backed by one Python 3.12 FastAPI + Neon PostgreSQL API on Render and Supabase object storage. Users browse & filter listings, post items via a 5-step dynamic wizard, reveal seller phone/WhatsApp contacts securely, and negotiate in real time.',
    highlights: [
      'Single Flutter Codebase (Web + Android): Adaptive Material 3 UI (mobile bottom NavigationBar vs. 1200 px desktop web navbar), Riverpod state, go_router deep links, Dio auto-refresh + Render cold-start banner, and English + Arabic RTL localization.',
      'Real-Time Chat (WebSocket + REST Fallback): Persistent Postgres chat threads per (listing, buyer, seller) with typing indicators, read receipts, image & offer messages, exponential backoff reconnect, and block/report moderation.',
      'Presigned Direct-to-Storage Media Pipeline: Client compresses photos before requesting signed PUT URLs directly to Supabase Storage; backend validates image magic bytes via Pillow and generates 480 px WebP thumbnails.',
      'Full-Text, Fuzzy & Geospatial Search: PostgreSQL weighted TSVECTOR + pg_trgm trigram search, category-driven JSONB dynamic attributes, SQL Haversine nearest-distance sorting, and keyset cursor pagination.',
      'Security & App-Store Compliance: Argon2id passwords, rotating refresh tokens with replay revocation, rate-limited anti-scraping contact reveal, in-app account deletion, Open Graph share links, and role-gated Admin console.'
    ],
    github: 'https://github.com/FisumTeshome/product_catalog',
    demo: 'https://product-catalog-82ik.vercel.app/',
    demoLabel: 'Live Web App',
    extraLinks: [
      { label: 'Live API Docs', href: 'https://bazaar-api1.onrender.com/docs' }
    ],
    apkDownload: bazaarApk,
    apkFilename: 'Bazaar.apk',
    apkButtonLabel: 'Download Android APK (64 MB)',
    apkNote: 'Android 7.0+ (API 24+) · Connected live to Render + Neon + Supabase. Use built-in Demo quick-fill buttons on Sign In (maya.buyer@bazaar.demo / alex.seller@bazaar.demo / admin@bazaar.demo). Render free tier may take ~30–50s on cold start.',
    contributions: []
  },
  {
    title: 'RecipeJoy — Full-Stack Food Recipe & Community Platform',
    type: 'Nuxt 3 + Go / Full-Stack',
    image: recipejoyImage,
    tags: ['Nuxt 3', 'Vue 3', 'Go (Golang)', 'PostgreSQL', 'Hasura', 'Docker', 'TailwindCSS'],
    description: 'A modern, high-performance food recipe sharing platform enabling users to discover global recipes, publish custom dishes with dynamic ingredient lists, save favorites, rate recipes, and join community discussions.',
    highlights: [
      'Frontend: Nuxt 3, Vue 3, TypeScript, TailwindCSS, Dark Mode support.',
      'Backend: REST API built with Go (Golang) and GORM ORM.',
      'Data & GraphQL: PostgreSQL database integrated with Hasura GraphQL engine.',
      'Security & UX: Persistent JWT authentication, client startup session validation, global route guards, and sanitized error handling.',
      'DevOps: Fully containerized development environment using Docker & Docker Compose.'
    ],
    github: 'https://github.com/FisumTeshome/Reciep_project',
    demo: 'https://reciep-project.vercel.app/',
    contributions: []
  },
  {
    title: 'GuideSight — Voice-First Assistive Mobile App (Thesis)',
    type: 'Flutter + YOLOv8 / Render + HF',
    image: assistiveImage,
    interactivePreview: true,
    tags: ['Flutter', 'Riverpod', 'YOLOv8 (84-Class)', 'ONNX Runtime', 'Hugging Face', 'Flask', 'Render', 'Docker', 'Offline A*', 'Accessibility'],
    description: 'A hands-free assistive navigation & real-time obstacle-awareness Flutter app for visually impaired users, powered by a fine-tuned 84-class YOLOv8 INT8 ONNX model hosted on Hugging Face and a containerized Flask inference server deployed live on Render.',
    highlights: [
      'Fine-Tuned Model on Hugging Face: Quantized 84-class YOLOv8 (80 COCO + wall, stairs, street pole, door) to dynamic INT8 ONNX (43 MiB, ~206 MB peak RSS) hosted at fitstesh/yolo-finetuned.',
      'Live Inference Server on Render: Containerized Flask + ONNX Runtime REST API (GET /health, POST /detect) computing monocular pinhole distances and bearings at assistivemobileappforvisulyimpaired.onrender.com.',
      '100% Eyes-Free Voice & Offline Navigation: Fuzzy Levenshtein + Soundex POI matching, hardware volume-key confirmation, offline A* pedestrian routing (OpenStreetMap), and 2D Kalman GPS + compass fusion.',
      '4-Tier Hazard Engine & Priority Speech: 1 m corridor scoring, near-object step/gyro dead-reckoning memory, clear-path angular gap guidance, stereo earcons, haptics, SOS, and built-in Demo Replay mode.',
      'Safety & Accessibility Design: WCAG AAA high contrast & TalkBack semantics; engineered as a supplemental aid (never replaces a white cane or guide dog).'
    ],
    github: 'https://github.com/FisumTeshome/AssistiveMobileAppForVisulyImpaired',
    demo: 'https://assistivemobileappforvisulyimpaired.onrender.com/health',
    demoLabel: 'Live Render API',
    extraLinks: [
      { label: 'HF Model', href: 'https://huggingface.co/fitstesh/yolo-finetuned' }
    ],
    apkDownload: guideSightArm64Apk,
    apkFilename: 'GuideSight-arm64-v8a.apk',
    apkButtonLabel: 'Download Android APK (ARM64 · 33.6 MB)',
    apkVariants: [
      { label: 'ARMv7 (32-bit)', href: guideSightArmv7Apk, filename: 'GuideSight-armeabi-v7a.apk', size: '29.0 MB' },
      { label: 'x86_64 (Emulator)', href: guideSightX86Apk, filename: 'GuideSight-x86_64.apk', size: '37.0 MB' }
    ],
    apkNote: 'Android 7.0+ · Use ARM64 for modern Android phones. First request to the Render free backend may take ~30s to wake; built-in Demo Replay mode works offline immediately.',
    contributions: []
  },
  {
    title: 'ERP Inventory Management Mobile Application',
    type: 'React Native / Enterprise',
    image: erpImage,
    tags: ['React Native', 'SQLite', 'REST API', 'Offline Sync'],
    description: 'A production enterprise mobile application developed at Dexel Software Development PLC for inventory and pharmacy management, designed to support business operations efficiently and reliably.',
    highlights: [
      'Pharmacy inventory management, product management, and stock tracking.',
      'Barcode scanning, purchase management, sales workflows, and dashboard analytics.',
      'Offline-first functionality with local SQLite storage and synchronization.',
      'Role-based access, employee management, branch management, and reporting tools.'
    ],
    github: 'https://github.com/FisumTeshome',
    demo: 'https://github.com/FisumTeshome',
    contributions: [
      'Developed new mobile application features for real business operations.',
      'Improved UI/UX for responsive and user-friendly mobile interfaces.',
      'Integrated REST APIs and maintained backend connectivity for production workflows.',
      'Enhanced offline-first behavior and SQLite-based local data handling.',
      'Fixed production issues and optimized application performance.',
      'Maintained production releases and collaborated with backend developers to deliver reliable updates.'
    ]
  },
  {
    title: 'Music App',
    type: 'React + React Native / Full-Stack',
    musicPreview: true,
    tags: ['React', 'React Native', 'Expo', 'TypeScript', 'Node.js', 'Express', 'PostgreSQL', 'Neon', 'Render', 'Vercel', 'Docker'],
    description: 'A modern, Spotify-style cross-platform music streaming platform featuring a React web app and a React Native (Expo) mobile app synced through a unified TypeScript Express backend deployed on Render and a managed PostgreSQL database on Neon.',
    highlights: [
      'Web App (React + Vite + TypeScript): Dark-first Spotify-inspired UI with Tailwind CSS, TanStack Query, Framer Motion, Web Audio visualizer, drag-to-reorder playlists, flavor filtering, and responsive playback — deployed on Vercel.',
      'Mobile App (React Native + Expo): Cross-platform mobile companion synced with the same user accounts, queues, and playback state, supporting background playback, lock-screen controls, native gestures, and secure token storage (Android APK available below).',
      'Backend API (Express + TypeScript on Render): Containerized Docker REST API with Swagger/OpenAPI docs, JWT + rotating refresh tokens, presigned direct uploads, ID3 metadata & cover extraction, and HTTP 206 Range audio streaming.',
      'Database & Architecture (PostgreSQL on Neon): Managed Neon PostgreSQL with Prisma ORM, pg_trgm search indexing, repository-pattern dual-database support (Postgres & MongoDB), and a 100% unit-tested shared player-core engine across web and mobile.'
    ],
    github: 'https://github.com/FisumTeshome/MusicManager',
    demo: 'https://web-ivory-kappa-tgejtrivxx.vercel.app/',
    apkDownload: musicAppApk,
    apkFilename: 'MusicApp.apk',
    contributions: []
  },
  {
    title: 'School Management App',
    type: 'Full Stack / Deployed',
    image: studentImage,
    tags: ['React', 'Node.js', 'Express', 'PostgreSQL', 'Docker', 'JWT Auth', 'Vercel', 'Render'],
    description: 'A fully deployed, production-ready school management platform with role-based access control for admins, teachers, and viewers. Supports student records, course enrollment, grades, attendance tracking, announcements, and real-time dashboard analytics.',
    highlights: [
      'Role-based authentication with JWT (HttpOnly cookies, SameSite=None for cross-domain deployment).',
      'Modules: Students, Courses, Enrollments, Grades, Attendance, Teachers, Announcements & Analytics dashboard.',
      'PostgreSQL database with a custom MySQL-to-Postgres query compatibility layer for zero-rewrite migration.',
      'Frontend deployed on Vercel, backend on Render with a managed PostgreSQL database.',
      'Fully containerized local development using Docker Compose with Postgres and Node.js services.'
    ],
    github: 'https://github.com/FisumTeshome/StudentInfo',
    demo: 'https://student-info-two.vercel.app/',
    contributions: []
  }
]
</script>
