<template>
  <div class="flex h-full min-h-[340px] flex-col justify-between bg-slate-950">
    <!-- Top mode switcher -->
    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-white/10 bg-slate-900/90 px-4 py-3">
      <div class="flex items-center gap-2">
        <span class="inline-block h-2 w-2 rounded-full bg-emerald-400"></span>
        <span class="text-[11px] font-semibold uppercase tracking-[0.18em] text-emerald-300">
          Render API + HF Model Live
        </span>
      </div>
      <div class="flex flex-wrap gap-1.5" role="tablist" aria-label="GuideSight visual preview modes">
        <button
          v-for="tab in tabs"
          :key="tab.id"
          type="button"
          role="tab"
          :aria-selected="activeTab === tab.id"
          @click="activeTab = tab.id"
          :class="[
            'rounded-full px-2.5 py-1 text-[11px] font-semibold transition',
            activeTab === tab.id
              ? 'bg-cyan-500 text-slate-950 shadow-sm shadow-cyan-500/40'
              : 'border border-white/15 bg-slate-800/80 text-slate-300 hover:border-cyan-400/50 hover:text-white'
          ]"
        >
          {{ tab.label }}
        </button>
      </div>
    </div>

    <!-- Tab 1: Concept Photo -->
    <div v-if="activeTab === 'photo'" class="relative flex-1 overflow-hidden">
      <img
        :src="image"
        :alt="title"
        class="h-full min-h-[280px] w-full object-cover transition duration-700 group-hover:scale-105"
      />
      <div class="pointer-events-none absolute inset-0 bg-gradient-to-t from-slate-950/85 via-slate-950/20 to-transparent"></div>
    </div>

    <!-- Tab 2: Voice Flow UI (mirrors GuideSight HomeScreen) -->
    <div v-else-if="activeTab === 'voice'" class="flex flex-1 items-center justify-center bg-[#06090F] p-5">
      <div class="w-full max-w-[300px] overflow-hidden rounded-[2rem] border-2 border-slate-700 bg-[#0A0D12] shadow-2xl shadow-cyan-950/40">
        <div class="flex items-center justify-between border-b border-slate-800 bg-[#151C26] px-4 py-2.5">
          <span class="text-sm font-black text-[#FFD600]">GuideSight</span>
          <div class="flex items-center gap-2 text-[10px] font-bold text-slate-300">
            <span class="rounded bg-slate-800 px-1.5 py-0.5 text-[#FFD600]">DEMO</span>
            <span>⚙</span>
          </div>
        </div>
        <div class="space-y-3 p-3.5 text-left">
          <div class="rounded-xl border-2 border-[#00E676] bg-[#151C26] p-3">
            <div class="flex items-center gap-2 text-xs font-black text-white">
              <span class="text-[#00E676]">🎙</span>
              <span>Confirm Destination</span>
            </div>
            <p class="mt-1.5 text-[11px] font-bold text-[#40E0FF]">Heard: "Main Library"</p>
            <p class="mt-1 text-[11px] text-[#D6E0EC]">
              "Did you say Main Library? Say yes or press Volume Up."
            </p>
          </div>

          <div class="rounded-xl border border-[#4B5E78] bg-[#1E2938] p-3">
            <div class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Matched POI (Fuzzy)</div>
            <div class="mt-0.5 text-sm font-black text-white">Main Library</div>
            <div class="text-[11px] font-semibold text-[#40E0FF]">145 m • Offline A* Ready</div>
          </div>

          <div class="grid grid-cols-2 gap-2">
            <div class="rounded-xl bg-[#00E676] py-2.5 text-center text-xs font-black text-black">
              YES (VOL +)
            </div>
            <div class="rounded-xl border border-slate-500 bg-[#151C26] py-2.5 text-center text-xs font-black text-white">
              NO (VOL -)
            </div>
          </div>

          <div class="rounded-xl bg-[#FFD600] py-2.5 text-center text-xs font-black text-black">
            TAP TO SPEAK DESTINATION
          </div>
        </div>
      </div>
    </div>

    <!-- Tab 3: Live Nav + Hazard HUD (mirrors GuideSight NavigationScreen) -->
    <div v-else-if="activeTab === 'nav'" class="flex flex-1 items-center justify-center bg-[#06090F] p-5">
      <div class="w-full max-w-[320px] overflow-hidden rounded-[2rem] border-2 border-slate-700 bg-[#0A0D12] shadow-2xl shadow-cyan-950/40">
        <div class="flex items-center justify-between border-b border-slate-800 bg-[#151C26] px-3.5 py-2">
          <div>
            <div class="text-xs font-black text-white">Main Library</div>
            <div class="text-[10px] font-bold text-[#40E0FF]">84 m left • Render ONNX • INT8</div>
          </div>
          <span class="rounded bg-[#FFD600] px-1.5 py-0.5 text-[9px] font-black text-black">LIVE</span>
        </div>

        <div class="space-y-2.5 p-3">
          <!-- Hazard Banner -->
          <div class="rounded-xl border-2 border-[#FF2E4C] bg-[#360912] p-2.5">
            <div class="flex items-center justify-between text-[10px] font-black uppercase text-[#FF2E4C]">
              <span>CRITICAL HAZARD</span>
              <span>CORRIDOR</span>
            </div>
            <div class="mt-0.5 text-xs font-black text-white">Chair ahead, 0.9 m • Step left</div>
            <div class="mt-0.5 text-[10px] font-semibold text-[#00E676]">
              Clear gap: 1.4 m open to left (-22 deg)
            </div>
          </div>

          <!-- Split Vision + Offline A* Map -->
          <div class="grid grid-cols-2 gap-2">
            <div class="relative h-28 overflow-hidden rounded-lg border border-slate-600 bg-slate-900 p-2">
              <div class="text-[9px] font-bold uppercase text-slate-400">YOLOv8 Vision</div>
              <div class="mt-2 rounded border-2 border-[#FF2E4C] bg-[#FF2E4C]/15 px-1.5 py-1">
                <div class="text-[9px] font-black text-[#FF2E4C]">chair 93%</div>
                <div class="text-[9px] font-bold text-white">0.9 m · center</div>
              </div>
              <div class="mt-1.5 rounded border border-[#FFD600] bg-[#FFD600]/10 px-1.5 py-0.5">
                <div class="text-[8px] font-bold text-[#FFD600]">street pole · 2.1 m</div>
              </div>
            </div>

            <div class="relative h-28 overflow-hidden rounded-lg border border-slate-600 bg-[#121A24] p-2">
              <div class="text-[9px] font-bold uppercase text-[#40E0FF]">Offline A* Map</div>
              <svg viewBox="0 0 120 75" class="mt-1 h-16 w-full" aria-hidden="true">
                <path d="M 15 62 L 45 48 L 62 28 L 104 14" stroke="#40E0FF" stroke-width="3" fill="none" stroke-linecap="round" />
                <circle cx="15" cy="62" r="5" fill="#00E676" />
                <circle cx="104" cy="14" r="5" fill="#FFD600" />
              </svg>
              <div class="text-[9px] font-semibold text-slate-300">Turn left in 10 m</div>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-1.5 text-center text-[10px] font-black">
            <div class="rounded-lg bg-[#1E2938] py-2 text-white">PAUSE</div>
            <div class="rounded-lg bg-[#40E0FF] py-2 text-black">REPEAT</div>
            <div class="rounded-lg bg-[#FF2E4C] py-2 text-white">SOS</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Tab 4: Cloud Architecture (Hugging Face + Render + Mobile) -->
    <div v-else class="flex flex-1 flex-col justify-center gap-3 bg-[#070B13] p-5 text-left">
      <div class="text-[11px] font-semibold uppercase tracking-[0.2em] text-cyan-300">
        Deployed Production Architecture
      </div>

      <div class="rounded-xl border border-cyan-400/30 bg-slate-900/90 p-3">
        <div class="flex items-center justify-between text-xs font-bold text-white">
          <span>1. Flutter Android Client (ARM64 / v7a / x86_64)</span>
          <span class="rounded bg-cyan-500/20 px-2 py-0.5 text-[10px] text-cyan-300">Riverpod</span>
        </div>
        <p class="mt-1 text-xs text-slate-300">
          Voice state machine, offline A* routing, Kalman GPS fusion, near-object step memory, 4-tier hazards, stereo earcons & offline fallback.
        </p>
      </div>

      <div class="rounded-xl border border-emerald-400/30 bg-slate-900/90 p-3">
        <div class="flex items-center justify-between text-xs font-bold text-white">
          <span>2. Render Cloud Inference API (Docker + Flask)</span>
          <span class="rounded bg-emerald-500/20 px-2 py-0.5 text-[10px] text-emerald-300">Live HTTPS</span>
        </div>
        <p class="mt-1 text-xs text-slate-300">
          ONNX Runtime + Gunicorn serving <code class="text-cyan-300">/health</code> & <code class="text-cyan-300">/detect</code> with monocular pinhole distance & bearing estimation.
        </p>
      </div>

      <div class="rounded-xl border border-amber-400/30 bg-slate-900/90 p-3">
        <div class="flex items-center justify-between text-xs font-bold text-white">
          <span>3. Hugging Face Model Hub (fitstesh/yolo-finetuned)</span>
          <span class="rounded bg-amber-500/20 px-2 py-0.5 text-[10px] text-amber-300">84 Classes</span>
        </div>
        <p class="mt-1 text-xs text-slate-300">
          Fine-tuned YOLOv8 INT8 quantized ONNX (<code class="text-amber-300">yolov8l_int8.onnx</code>, 43 MiB, ~206 MB RAM) downloaded & warmed automatically on boot.
        </p>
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
import { ref } from 'vue'

defineProps({
  image: { type: String, required: true },
  title: { type: String, required: true },
  tags: { type: Array, default: () => [] }
})

const activeTab = ref('photo')

const tabs = [
  { id: 'photo', label: 'Preview' },
  { id: 'voice', label: 'Voice UI' },
  { id: 'nav', label: 'Nav HUD' },
  { id: 'arch', label: 'HF + Render' }
]
</script>
