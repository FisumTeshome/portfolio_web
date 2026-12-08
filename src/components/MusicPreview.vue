<template>
  <div class="flex h-full min-h-[380px] flex-col justify-between bg-slate-950">
    <!-- Header bar -->
    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-white/10 bg-slate-900/90 px-4 py-3">
      <div class="flex items-center gap-2">
        <span class="inline-block h-2 w-2 rounded-full bg-emerald-400"></span>
        <span class="text-[11px] font-semibold uppercase tracking-[0.18em] text-emerald-300">
          Web + Mobile App Live
        </span>
      </div>
      <span class="text-[11px] font-medium text-slate-400">
        React Web · React Native APK
      </span>
    </div>

    <!-- Showcase: Web App on Top + 2 Mobile App Screenshots in One Row Below -->
    <div class="flex flex-1 flex-col justify-center gap-4 bg-[#070B13] p-4">
      <div>
        <div class="mb-1.5 flex items-center justify-between text-[10px] font-semibold uppercase tracking-[0.18em] text-cyan-300">
          <span>Web App</span>
          <span class="text-slate-400">Vercel · Desktop Player &amp; Library</span>
        </div>
        <div class="overflow-hidden rounded-xl border border-white/15 bg-slate-950 shadow-xl shadow-cyan-950/40">
          <img
            :src="musicWebImg"
            alt="MusicManager Web App Dashboard"
            class="w-full bg-slate-950 object-contain"
          />
        </div>
      </div>

      <div>
        <div class="mb-1.5 flex items-center justify-between text-[10px] font-semibold uppercase tracking-[0.18em] text-emerald-300">
          <span>Mobile App</span>
          <span class="text-slate-400">Sign In · Explore by Flavour</span>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div
            v-for="shot in mobileShots"
            :key="shot.alt"
            class="overflow-hidden rounded-xl border border-white/10 bg-slate-950/80 p-1.5 shadow-lg"
          >
            <img
              :src="shot.image"
              :alt="shot.alt"
              class="mx-auto max-h-[250px] w-full object-contain"
            />
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom tags strip -->
    <div class="flex flex-wrap gap-1.5 border-t border-white/10 bg-slate-950/90 px-4 py-3">
      <span
        v-for="tag in tags"
        :key="tag"
        class="rounded-full border border-white/15 bg-slate-900/80 px-2.5 py-1 text-[10px] uppercase tracking-[0.16em] text-slate-200"
      >
        {{ tag }}
      </span>
    </div>
  </div>
</template>

<script setup>
import musicWebImg from '../assets/music/music_web.jpg'
import musicMobile1 from '../assets/music/music_mobile_1.png'
import musicMobile2 from '../assets/music/music_mobile_2.png'

defineProps({
  tags: { type: Array, default: () => [] }
})

const mobileShots = [
  { image: musicMobile1, alt: 'MusicManager Mobile Sign In Screen' },
  { image: musicMobile2, alt: 'MusicManager Mobile Home & Explore by Flavour' }
]
</script>
