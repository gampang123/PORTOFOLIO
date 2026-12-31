<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import { ExternalLink, Github } from 'lucide-vue-next'
import ProjectPreviewDisplay from './ProjectPreviewDisplay.vue'

const props = defineProps({
  project: {
    type: Object,
    default: null,
  },
  isOpen: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['close'])
const showExhibit = ref(false)

const handleKeyDown = (e) => {
  if (e.key === 'Escape') {
    emit('close')
  }
}

watch(
  () => props.isOpen,
  (val) => {
    if (val) {
      document.body.style.overflow = 'hidden'
      showExhibit.value = false
    } else {
      document.body.style.overflow = ''
    }
  }
)

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
  document.body.style.overflow = ''
})
</script>

<template>
  <Teleport to="body">
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 scale-95"
      enter-to-class="opacity-100 scale-100"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 scale-100"
      leave-to-class="opacity-0 scale-95"
    >
      <div
        v-if="isOpen && project"
        class="fixed inset-0 z-[999] flex items-center justify-center p-3 sm:p-6 overflow-y-auto bg-slate-950/65 backdrop-blur-xs"
        @click.self="emit('close')"
      >
        <!-- Single Authentic Lined Paper Sheet (NO HEADER BAR, NO FOOTER BAR) -->
        <div
          class="relative w-full max-w-3xl max-h-[90vh] overflow-y-auto rounded-[3px] border border-slate-300 bg-[#fdfdfc] text-stone-900 text-left my-auto p-6 sm:p-10 pl-8 sm:pl-16"
          :style="{
            boxShadow: '0 2px 8px rgba(0,0,0,0.08), 0 16px 36px -6px rgba(15,23,42,0.28), 0 32px 64px -12px rgba(15,23,42,0.22)',
            backgroundImage: 'repeating-linear-gradient(to bottom, transparent, transparent 23px, rgba(203, 213, 225, 0.45) 24px)',
          }"
        >
          <!-- Lekukan Kertas 1: Underlying second paper sheet tilted for organic stack depth -->
          <div class="absolute inset-0 bg-[#f8f7f2] rounded-[3px] border border-slate-300/80 transform rotate-[1.2deg] translate-x-1.5 translate-y-2 -z-10 shadow-sm pointer-events-none"></div>

          <!-- Lekukan Kertas 2: Lifted corner shadows (curled bottom corners) -->
          <div class="absolute -bottom-3 right-6 w-64 h-6 bg-slate-900/20 blur-md transform rotate-2 pointer-events-none -z-20"></div>
          <div class="absolute -bottom-3 left-6 w-64 h-6 bg-slate-900/15 blur-md transform -rotate-2 pointer-events-none -z-20"></div>

          <!-- Lekukan Kertas 3: Soft paper wave & crease lighting overlay -->
          <div class="absolute inset-0 pointer-events-none bg-gradient-to-tr from-slate-900/[0.025] via-transparent via-50% to-white/50 z-20"></div>
          <div
            class="absolute inset-0 pointer-events-none opacity-40 z-20"
            style="background: linear-gradient(118deg, transparent 0%, rgba(255,255,255,0.85) 30%, rgba(0,0,0,0.04) 48%, rgba(255,255,255,0.9) 52%, transparent 72%);"
          ></div>

          <!-- Red Paperclip on Top-Left (Exact match to User Reference Photo!) -->
          <div class="absolute -top-4 left-6 sm:left-9 w-7 h-15 pointer-events-none z-30 transform -rotate-[16deg] drop-shadow-[0_3px_5px_rgba(0,0,0,0.28)]">
            <svg viewBox="0 0 28 56" fill="none" class="w-full h-full">
              <path
                d="M7 16V42C7 46.4 10.6 50 15 50C19.4 50 23 46.4 23 42V10C23 5.6 19.4 2 15 2C10.6 2 7 5.6 7 10V38C7 40.2 8.8 42 11 42C13.2 42 15 40.2 15 38V14"
                stroke="#dc2626"
                stroke-width="3.2"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <path
                d="M8.5 16V42C8.5 45.5 11.5 48.5 15 48.5C18.5 48.5 21.5 45.5 21.5 42V10C21.5 6.5 18.5 3.5 15 3.5C11.5 3.5 8.5 6.5 8.5 10V38"
                stroke="rgba(255,255,255,0.55)"
                stroke-width="0.9"
                stroke-linecap="round"
              />
            </svg>
          </div>

          <!-- Subtle binder punch holes & faint vertical red margin line -->
          <div class="hidden sm:block absolute left-3.5 top-12 w-3.5 h-3.5 rounded-full bg-[#dfd7ca] border border-[#cfc4b4] shadow-inner pointer-events-none z-20"></div>
          <div class="hidden sm:block absolute left-3.5 top-1/2 -translate-y-1/2 w-3.5 h-3.5 rounded-full bg-[#dfd7ca] border border-[#cfc4b4] shadow-inner pointer-events-none z-20"></div>
          <div class="hidden sm:block absolute left-3.5 bottom-12 w-3.5 h-3.5 rounded-full bg-[#dfd7ca] border border-[#cfc4b4] shadow-inner pointer-events-none z-20"></div>
          <div class="hidden sm:block absolute left-11 top-0 bottom-0 w-[1px] bg-red-400/35 pointer-events-none z-20"></div>

          <!-- Simple Clean Close ✕ Button on Top-Right -->
          <button
            @click="emit('close')"
            class="absolute top-4 right-5 p-1 rounded-full text-slate-400 hover:text-slate-800 hover:bg-slate-100 transition-colors z-30 cursor-pointer font-mono text-sm leading-none"
            title="Close Note"
            aria-label="Close"
          >
            ✕
          </button>

          <!-- CONTENT PRINTED DIRECTLY ON THE LINED PAPER (NO HEADER / NO FOOTER) -->
          <div class="relative z-20 space-y-5">
            
            <!-- Page Title & Meta (Written on Paper) -->
            <div class="space-y-1 pr-6">
              <div class="flex items-center gap-2 font-mono text-[9px] uppercase tracking-wider text-slate-500 font-bold">
                <span class="w-1.5 h-1.5 rounded-full bg-red-600"></span>
                <span>PROJECT DOSSIER NOTE</span>
                <span class="text-slate-300">|</span>
                <span class="text-slate-700 font-bold">REF: {{ project.docRef || project.id }}</span>
              </div>

              <h2 class="font-serif font-bold text-xl sm:text-2xl text-slate-900 tracking-tight leading-tight">
                {{ project.title }}
              </h2>

              <div class="flex flex-wrap items-center gap-x-3 gap-y-1 font-mono text-[11px] text-slate-600 pt-0.5">
                <span>Org: <strong class="text-slate-900 font-semibold">{{ project.company || 'Enterprise' }}</strong></span>
                <span class="text-slate-300">•</span>
                <span>Role: <strong class="text-slate-900 font-semibold">{{ project.role || 'Full Stack Web Developer' }}</strong></span>
                <span class="text-slate-300">•</span>
                <span>Period: <strong class="text-slate-900 font-semibold">{{ project.period || '2025 – Present' }}</strong></span>
              </div>
            </div>

            <!-- Faint divider line -->
            <div class="border-b border-slate-300/80"></div>

            <!-- Project Description Paragraph -->
            <div class="space-y-1">
              <h3 class="font-mono text-[10px] font-bold uppercase tracking-wider text-slate-500">
                OVERVIEW:
              </h3>
              <p class="font-serif text-slate-800 text-xs sm:text-sm leading-relaxed">
                {{ project.longDescription || project.shortDescription }}
              </p>
            </div>

            <!-- Assigned Duties & Deliverables (Clean Typed List, NO ICON CLUTTER) -->
            <div class="space-y-2">
              <div class="flex items-center justify-between font-mono text-[10px] font-bold uppercase tracking-wider text-slate-500 pb-0.5 border-b border-slate-200">
                <span>ASSIGNED DUTIES & DELIVERABLES:</span>
                <span class="text-slate-500 font-semibold">{{ (project.jobDuties || project.highlights || []).length }} TASKS</span>
              </div>

              <div class="space-y-1.5">
                <div
                  v-for="(duty, dIdx) in (project.jobDuties || project.highlights)"
                  :key="dIdx"
                  class="flex items-start gap-2.5 text-left font-serif text-slate-800 text-xs sm:text-sm leading-snug"
                >
                  <span class="font-mono text-xs text-slate-400 font-bold select-none pt-0.5 flex-shrink-0">
                    0{{ dIdx + 1 }}.
                  </span>
                  <p class="font-normal">
                    {{ duty }}
                  </p>
                </div>
              </div>
            </div>

            <!-- Key Metrics (Neat Ledger Table on Paper) -->
            <div v-if="project.metrics && project.metrics.length" class="space-y-1.5">
              <h3 class="font-mono text-[10px] font-bold uppercase tracking-wider text-slate-500">
                KEY PERFORMANCE METRICS:
              </h3>
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 font-mono text-xs">
                <div
                  v-for="(metric, mIdx) in project.metrics"
                  :key="mIdx"
                  class="p-2 bg-white/80 border border-slate-200/90 rounded-xs shadow-2xs"
                >
                  <span class="text-[9px] text-slate-500 uppercase block font-semibold">{{ metric.label }}</span>
                  <span class="text-xs sm:text-sm font-bold text-slate-900 block mt-0.5">{{ metric.value }}</span>
                </div>
              </div>
            </div>

            <!-- Technical Architecture Specs -->
            <div v-if="project.architectureDetails" class="space-y-1.5">
              <h3 class="font-mono text-[10px] font-bold uppercase tracking-wider text-slate-500">
                ARCHITECTURE SPECIFICATIONS:
              </h3>
              <div class="border border-slate-200/90 bg-white/80 rounded-xs divide-y divide-slate-200/80 font-mono text-xs shadow-2xs">
                <div class="p-2 flex flex-col sm:flex-row sm:items-center justify-between gap-1">
                  <span class="text-slate-500 uppercase font-semibold text-[10px]">FRAMEWORK</span>
                  <span class="text-slate-900 font-bold text-[11px]">{{ project.architectureDetails.framework }}</span>
                </div>
                <div class="p-2 flex flex-col sm:flex-row sm:items-center justify-between gap-1">
                  <span class="text-slate-500 uppercase font-semibold text-[10px]">DATABASE</span>
                  <span class="text-slate-900 font-bold text-[11px]">{{ project.architectureDetails.database }}</span>
                </div>
                <div class="p-2 flex flex-col sm:flex-row sm:items-center justify-between gap-1">
                  <span class="text-slate-500 uppercase font-semibold text-[10px]">SECURITY</span>
                  <span class="text-slate-900 font-bold text-[11px]">{{ project.architectureDetails.security }}</span>
                </div>
                <div class="p-2 flex flex-col sm:flex-row sm:items-center justify-between gap-1">
                  <span class="text-slate-500 uppercase font-semibold text-[10px]">INTEGRATION</span>
                  <span class="text-slate-900 font-bold text-[11px]">{{ project.architectureDetails.integration }}</span>
                </div>
              </div>
            </div>

            <!-- Optional Collapsible Exhibit Frame (Clean Paper Photo Mount) -->
            <div class="space-y-1.5">
              <button
                type="button"
                @click="showExhibit = !showExhibit"
                class="font-mono text-[10px] font-bold uppercase tracking-wider text-slate-600 hover:text-slate-900 flex items-center gap-1.5 underline underline-offset-2 cursor-pointer"
              >
                <span>{{ showExhibit ? '[-] HIDE INTERFACE SCREENSHOT' : '[+] VIEW INTERFACE SCREENSHOT' }}</span>
              </button>
              
              <div
                v-if="showExhibit"
                class="p-2 bg-[#f4f2ea] border border-slate-300 rounded-xs shadow-xs space-y-1"
              >
                <div class="rounded-xs border border-slate-300 overflow-hidden h-60 w-full bg-white">
                  <ProjectPreviewDisplay :project="project" :is-modal="true" />
                </div>
              </div>
            </div>

            <!-- Tags & Action Links directly on Paper (NO FOOTER BAR!) -->
            <div class="pt-3 border-t border-slate-300/80 flex flex-wrap items-center justify-between gap-3 font-mono text-xs">
              <div class="flex flex-wrap gap-1.5">
                <span
                  v-for="(tag, tIdx) in project.tags"
                  :key="tIdx"
                  class="px-2 py-0.5 rounded-xs border border-slate-300/80 bg-slate-100/70 text-slate-700 text-[10px]"
                >
                  #{{ tag }}
                </span>
              </div>

              <!-- Inline Paper Links -->
              <div class="flex items-center gap-3 ml-auto">
                <a
                  v-if="project.githubUrl"
                  :href="project.githubUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-1 text-slate-700 hover:text-slate-950 font-semibold underline underline-offset-2 text-xs"
                >
                  <Github class="w-3.5 h-3.5 text-slate-600" />
                  <span>Source Code</span>
                  <span class="text-slate-400">↗</span>
                </a>

                <a
                  v-if="project.demoUrl && project.demoUrl !== '#'"
                  :href="project.demoUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-1 px-3 py-1 bg-red-600 hover:bg-red-700 text-white rounded-xs font-bold text-xs shadow-xs transition-colors"
                >
                  <span>Live System</span>
                  <ExternalLink class="w-3.5 h-3.5 text-white/90" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </div>
    </transition>
  </Teleport>
</template>
