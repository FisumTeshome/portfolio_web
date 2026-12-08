<template>
  <div class="flex h-full min-h-[380px] flex-col justify-between bg-slate-950">
    <!-- Top mode switcher -->
    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-white/10 bg-slate-900/90 px-4 py-3">
      <div class="flex items-center gap-2">
        <span class="inline-block h-2 w-2 rounded-full bg-emerald-400"></span>
        <span class="text-[11px] font-semibold uppercase tracking-[0.18em] text-emerald-300">
          Web + Android APK Live
        </span>
      </div>
      <div class="flex flex-wrap gap-1.5" role="tablist" aria-label="Bazaar app screenshot views">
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

    <!-- Default Showcase: Live Web App + 1-Row Mobile App Mockups Directly Below -->
    <div v-if="activeTab === 'showcase'" class="flex flex-1 flex-col justify-center gap-4 bg-[#070B13] p-4">
      <!-- Web App Preview -->
      <div>
        <div class="mb-1.5 flex items-center justify-between text-[10px] font-semibold uppercase tracking-[0.18em] text-cyan-300">
          <span>Web App (Live)</span>
          <span class="text-slate-400">Vercel · Desktop 5-Column Feed</span>
        </div>
        <div class="overflow-hidden rounded-xl border border-white/15 bg-slate-950 shadow-xl shadow-cyan-950/40">
          <img
            :src="liveWebImg"
            alt="Bazaar Live Dark-Mode Desktop Web Feed"
            class="w-full bg-slate-950 object-contain"
          />
        </div>
      </div>

      <!-- Mobile App Previews (strictly 1 row) -->
      <div>
        <div class="mb-1.5 flex items-center justify-between text-[10px] font-semibold uppercase tracking-[0.18em] text-emerald-300">
          <span>Mobile App (Android APK)</span>
          <span class="text-slate-400">Near You · Feed · Sign In</span>
        </div>
        <div class="grid grid-cols-3 gap-2.5">
          <div
            v-for="shot in mobileShots"
            :key="shot.alt"
            class="overflow-hidden rounded-xl border border-white/10 bg-slate-950/80 p-1 shadow-lg"
          >
            <img
              :src="shot.image"
              :alt="shot.alt"
              class="mx-auto max-h-[230px] w-full object-contain"
            />
          </div>
        </div>
      </div>
    </div>

    <!-- Secondary Tabs (Post Wizard / Live Chat) -->
    <div v-else class="relative flex flex-1 flex-col items-center justify-center bg-[#070B13] p-4">
      <div
        :class="[
          'overflow-hidden rounded-2xl border border-white/15 bg-slate-950 shadow-2xl shadow-cyan-950/40',
          currentTab.isMobile ? 'max-w-[270px]' : 'w-full'
        ]"
      >
        <img
          :src="currentTab.image"
          :alt="currentTab.alt"
          class="max-h-[440px] w-full bg-slate-950 object-contain"
        />
      </div>
      <p class="mt-3 text-center text-xs text-slate-300">
        {{ currentTab.caption }}
      </p>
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
import { computed, ref } from 'vue'

import liveWebImg from '../assets/bazaar/bazaar_live_web.jpg'
import mobileShot1 from '../assets/bazaar/bazaar_mobile_1.png'
import mobileShot2 from '../assets/bazaar/bazaar_mobile_2.jpg'
import mobileShot3 from '../assets/bazaar/bazaar_mobile_3.png'
import postWizardImg from '../assets/bazaar/post_wizard.png'
import chatRoomImg from '../assets/bazaar/chat_room.png'

defineProps({
  tags: { type: Array, default: () => [] }
})

const mobileShots = [
  { image: mobileShot1, alt: 'Bazaar Mobile Home with Near You & Categories' },
  { image: mobileShot2, alt: 'Bazaar Mobile Fresh Listings Feed' },
  { image: mobileShot3, alt: 'Bazaar Mobile Sign In & Demo Quick-Fill' }
]

const tabs = [
  {
    id: 'showcase',
    label: 'Web + Mobile'
  },
  {
    id: 'wizard',
    label: 'Post Wizard',
    image: postWizardImg,
    isMobile: false,
    alt: 'Bazaar 5-Step Post Listing Wizard',
    caption: '5-step listing wizard with client image compression, presigned S3 upload, draft autosave & dynamic category fields.'
  },
  {
    id: 'chat',
    label: 'Live Chat',
    image: chatRoomImg,
    isMobile: true,
    alt: 'Bazaar Real-Time WebSocket Chat Room',
    caption: 'Real-time WebSocket chat with pinned listing card, offer messages, quick replies, read receipts & REST fallback.'
  }
]

const activeTab = ref('showcase')
const currentTab = computed(() => tabs.find((t) => t.id === activeTab.value) || tabs[0])
</script>
