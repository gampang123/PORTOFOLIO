<script setup>
import { ref } from 'vue'
import {
  Maximize2,
  ArrowUpRight,
  CheckCircle2,
} from 'lucide-vue-next'

const props = defineProps({
  project: {
    type: Object,
    required: true,
  },
  index: {
    type: Number,
    default: 0,
  },
})

const emit = defineEmits(['open-modal'])

const rootRef = ref(null)
const isOpen = ref(false)
const isHovered = ref(false)

// Geometry constants matching folder physics
const W = 360
const H = 280
const HEADROOM = 100
const FRONT_TOP = 76
const FRONT_H = H - FRONT_TOP

const BACK_PATH =
  "M0 56A22 22 0 0 1 22 34L146 34C170 34 172 0 198 0L338 0A22 22 0 0 1 360 22L360 258A22 22 0 0 1 338 280L22 280A22 22 0 0 1 0 258Z"

const FRONT_PATH =
  "M0 22A22 22 0 0 1 22 0L126 0C152 0 154 32 180 32L338 32A22 22 0 0 1 360 54L360 " +
  (FRONT_H - 22) +
  "A22 22 0 0 1 338 " +
  FRONT_H +
  "L22 " +
  FRONT_H +
  "A22 22 0 0 1 0 " +
  (FRONT_H - 22) +
  "Z"

// Interactive pointer tracking for realistic 3D specular glare & tilt
const handlePointerMove = (e) => {
  if (e.pointerType === 'touch') return
  const el = rootRef.value
  if (!el) return
  const rect = el.getBoundingClientRect()
  const px = ((e.clientX - rect.left) / rect.width) * 2 - 1
  const py = ((e.clientY - rect.top) / rect.height) * 2 - 1

  el.style.setProperty('--gfc-px', px.toFixed(3))
  el.style.setProperty('--gfc-py', py.toFixed(3))
}

const handlePointerLeave = () => {
  const el = rootRef.value
  if (!el) return
  el.style.setProperty('--gfc-px', '0')
  el.style.setProperty('--gfc-py', '0')
  isHovered.value = false
}

const handlePointerEnter = () => {
  isHovered.value = true
}

const toggleOpen = () => {
  isOpen.value = !isOpen.value
}

const triggerModal = (e) => {
  if (e) e.stopPropagation()
  emit('open-modal', props.project)
}
</script>

<template>
  <div
    ref="rootRef"
    class="gfc-root relative select-none"
    :class="[
      isOpen ? 'gfc-open' : '',
      isHovered ? 'gfc-hovered' : '',
    ]"
    :data-open="isOpen ? 'true' : undefined"
    @pointermove="handlePointerMove"
    @pointerenter="handlePointerEnter"
    @pointerleave="handlePointerLeave"
    :style="{ width: W + 'px', height: (H + HEADROOM) + 'px' }"
  >
    <!-- Stage with fixed perspective for clean 3D mechanical fold -->
    <div
      class="gfc-stage absolute inset-0"
      :style="{ paddingTop: HEADROOM + 'px' }"
    >
      <div class="gfc-tilt relative w-full h-[280px]">
        
        <!-- Ambient Ground Drop Shadow under folder -->
        <div class="gfc-shadow absolute left-4 right-4 -bottom-3 h-14 rounded-full bg-slate-900/25 blur-xl pointer-events-none transition-all duration-700"></div>

        <!-- 1. BACK PANEL: Solid Clean White/Light Folder Back with Header Tab -->
        <div
          class="gfc-back absolute inset-0 overflow-hidden rounded-[22px] bg-gradient-to-b from-[#ffffff] via-[#f8fafc] to-[#e2e8f0] shadow-xl transition-transform duration-700"
          :style="{
            clipPath: `path('${BACK_PATH}')`,
            WebkitClipPath: `path('${BACK_PATH}')`,
          }"
        >
          <!-- Subtle top gradient accent on tab -->
          <div class="absolute inset-x-0 top-0 h-10 bg-gradient-to-r from-sky-400/20 via-white/50 to-amber-400/20 pointer-events-none"></div>

          <!-- Top Tab Meta Header -->
          <div class="absolute top-2.5 left-6 right-6 flex items-center justify-between font-mono text-[10px] text-slate-600">
            <span class="font-bold tracking-widest text-slate-700 flex items-center gap-1.5">
              <span class="w-1.5 h-1.5 rounded-full bg-crimson-600"></span>
              DOSSIER // 0{{ index + 1 }}
            </span>
            <span class="px-2.5 py-0.5 rounded-full bg-white border border-slate-300 text-slate-700 text-[9px] uppercase font-bold shadow-sm">
              {{ project.category }}
            </span>
          </div>
        </div>

        <!-- Back Panel Perimeter Stroke SVG -->
        <svg
          class="absolute inset-0 w-[360px] h-[280px] pointer-events-none z-0"
          viewBox="0 0 360 280"
          fill="none"
        >
          <path
            :d="BACK_PATH"
            stroke="#cbd5e1"
            stroke-width="1.6"
          />
        </svg>

        <!-- 2. MIDDLE LAYER: Realistic Lined Paper Note with Red Paperclip & Curves (Matching User Reference) -->
        <div class="gfc-sheets-container absolute inset-0 z-10 pointer-events-none">
          <div
            class="gfc-sheet absolute left-5 top-3 w-[320px] h-[234px] rounded-[3px] p-3 flex flex-col justify-between cursor-pointer pointer-events-auto border transition-all duration-500 bg-[#fdfdfc] border-slate-300 text-stone-900 overflow-hidden"
            @click="isOpen ? triggerModal($event) : toggleOpen()"
            :style="{
              boxShadow: '0 1px 3px rgba(0,0,0,0.06), 0 8px 24px -4px rgba(15,23,42,0.12), 0 16px 32px -8px rgba(15,23,42,0.15)',
            }"
          >
            <!-- Lekukan Kertas 1: Stacked underlying loose paper tilted slightly for organic tactile depth -->
            <div class="absolute inset-0 bg-[#f8f7f2] rounded-[3px] border border-slate-300/80 transform rotate-[1.5deg] translate-x-1 translate-y-1.5 -z-10 shadow-sm pointer-events-none"></div>

            <!-- Lekukan Kertas 2: Lifted paper corner shadows (curled paper bottom corners) -->
            <div class="absolute -bottom-2 right-1 w-28 h-5 bg-slate-900/18 blur-[3px] transform rotate-3 pointer-events-none -z-20"></div>
            <div class="absolute -bottom-2 left-1 w-28 h-5 bg-slate-900/12 blur-[3px] transform -rotate-2 pointer-events-none -z-20"></div>

            <!-- Lekukan Kertas 3: Soft paper wave & crease lighting sheen overlay across paper surface -->
            <div class="absolute inset-0 pointer-events-none bg-gradient-to-tr from-slate-900/[0.03] via-transparent via-50% to-white/50"></div>
            <div
              class="absolute inset-0 pointer-events-none opacity-40"
              style="background: linear-gradient(118deg, transparent 0%, rgba(255,255,255,0.85) 30%, rgba(0,0,0,0.05) 48%, rgba(255,255,255,0.9) 52%, transparent 72%);"
            ></div>

            <!-- Red Paperclip SVG on Top-Left (Exact match to User Reference Photo!) -->
            <div class="absolute -top-3.5 left-5 w-6 h-13 pointer-events-none z-30 transform -rotate-[16deg] drop-shadow-[0_2px_4px_rgba(0,0,0,0.28)]">
              <svg viewBox="0 0 28 56" fill="none" class="w-full h-full">
                <!-- Red coated wire loop -->
                <path
                  d="M7 16V42C7 46.4 10.6 50 15 50C19.4 50 23 46.4 23 42V10C23 5.6 19.4 2 15 2C10.6 2 7 5.6 7 10V38C7 40.2 8.8 42 11 42C13.2 42 15 40.2 15 38V14"
                  stroke="#dc2626"
                  stroke-width="3.2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
                <!-- Specular wire highlight -->
                <path
                  d="M8.5 16V42C8.5 45.5 11.5 48.5 15 48.5C18.5 48.5 21.5 45.5 21.5 42V10C21.5 6.5 18.5 3.5 15 3.5C11.5 3.5 8.5 6.5 8.5 10V38"
                  stroke="rgba(255,255,255,0.55)"
                  stroke-width="0.9"
                  stroke-linecap="round"
                />
              </svg>
            </div>

            <!-- Garis-garis Kertas: Faint vertical red margin line on the left -->
            <div class="absolute left-8 top-1.5 bottom-1.5 w-[1px] bg-red-400/35 pointer-events-none"></div>

            <!-- Garis-garis Kertas: Ruled horizontal notebook stationery lines behind content -->
            <div
              class="absolute inset-x-0 top-14 bottom-9 pointer-events-none"
              style="background-image: repeating-linear-gradient(to bottom, transparent, transparent 19px, rgba(203, 213, 225, 0.45) 20px);"
            ></div>

            <!-- Document Header -->
            <div class="flex items-center justify-between pb-1 border-b border-slate-300/80 pl-8 pr-1 font-mono text-[9px] text-slate-500 relative z-10">
              <div class="flex items-center gap-1.5 font-bold uppercase tracking-wider text-slate-600">
                <span class="w-1.5 h-1.5 rounded-full bg-red-600"></span>
                <span>MEMO // WORK ORDER</span>
              </div>
              <span class="font-bold text-slate-700">REF: {{ project.docRef || ('DOC-#0' + (index + 1)) }}</span>
            </div>

            <!-- Company & Role Subheader -->
            <div class="py-0.5 text-left pl-8 pr-1 relative z-10">
              <div class="flex items-baseline justify-between gap-1">
                <h4 class="font-serif font-bold text-xs sm:text-[13px] text-slate-900 tracking-tight truncate leading-tight">
                  {{ project.company || project.title }}
                </h4>
                <span class="text-[8.5px] font-mono font-bold text-slate-600 bg-slate-100 px-1.5 py-0.2 rounded border border-slate-200 uppercase flex-shrink-0">
                  {{ project.period || '2025 – Present' }}
                </span>
              </div>
              <p class="font-mono text-[9px] text-slate-600">
                Role: <span class="text-slate-900 font-semibold">{{ project.role || 'Full Stack Web Developer' }}</span>
              </p>
            </div>

            <!-- Assigned Duties (Printed Clean Lined Checklist, NO ICON CLUTTER) -->
            <div class="space-y-0.5 py-0.5 text-left pl-8 pr-1 relative z-10">
              <div class="flex items-center justify-between font-mono text-[8px] text-slate-500 font-bold uppercase tracking-wider mb-0.5">
                <span>ASSIGNED DELIVERABLES & RESPONSIBILITIES:</span>
                <span class="text-slate-500 font-semibold">{{ (project.jobDuties || project.highlights || []).length }} TASKS</span>
              </div>

              <!-- Each line aligns precisely with ruled notebook lines -->
              <div class="space-y-[3px]">
                <div
                  v-for="(duty, dIdx) in (project.jobDuties || project.highlights || []).slice(0, 4)"
                  :key="dIdx"
                  class="flex items-start gap-1.5 text-left h-[20px] overflow-hidden"
                >
                  <span class="font-mono text-[9px] text-slate-400 font-bold select-none pt-0.5 flex-shrink-0">
                    0{{ dIdx + 1 }}.
                  </span>
                  <p class="text-[9.5px] leading-tight text-slate-800 font-serif line-clamp-1">
                    {{ duty }}
                  </p>
                </div>
              </div>
            </div>

            <!-- Bottom Bar: Verified Stamp & Call to action -->
            <div class="pt-1 border-t border-slate-300/80 flex items-center justify-between font-mono text-[9px] pl-8 pr-1 relative z-10">
              <!-- Official Rubber Stamp Look -->
              <div class="inline-flex items-center gap-1 px-1.5 py-0.5 border border-red-700/60 text-red-800 font-bold text-[8px] tracking-wider uppercase bg-red-50/50 transform -rotate-1 select-none">
                <span>★ VERIFIED IN PRODUCTION</span>
              </div>

              <div class="flex items-center gap-1 text-slate-700 hover:text-slate-950 font-bold underline underline-offset-2">
                <span>Inspect Dossier →</span>
              </div>
            </div>

          </div>
        </div>

        <!-- 3. FRONT PANEL: SOLID PURE WHITE POCKET (100% Opaque - No transparency bleed!) -->
        <div
          class="gfc-front absolute left-0 z-20 overflow-hidden cursor-pointer shadow-[0_15px_35px_rgba(15,23,42,0.14)]"
          :style="{
            top: FRONT_TOP + 'px',
            width: W + 'px',
            height: FRONT_H + 'px',
            clipPath: `path('${FRONT_PATH}')`,
            WebkitClipPath: `path('${FRONT_PATH}')`,
          }"
          @click="toggleOpen"
        >
          <!-- 100% OPAQUE SOLID WHITE BACKGROUND -->
          <div class="absolute inset-0 bg-white"></div>
          <!-- Subtle clean paper gradient sheen -->
          <div class="absolute inset-0 bg-gradient-to-b from-[#ffffff] via-[#ffffff] to-[#f8fafc] pointer-events-none"></div>

          <!-- Front Pocket Perimeter Stroke SVG -->
          <svg
            class="absolute inset-0 w-[360px] pointer-events-none z-10"
            :style="{ height: FRONT_H + 'px' }"
            viewBox="0 0 360 204"
            fill="none"
          >
            <path
              :d="FRONT_PATH"
              stroke="#e2e8f0"
              stroke-width="1.8"
            />
          </svg>

          <!-- Front Pocket Clean Dark Typography (High Contrast & 100% Readable) -->
          <div class="relative z-20 p-6 flex flex-col justify-between h-full text-left text-slate-800">
            
            <!-- Top Status Row -->
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
                <span class="text-[10px] font-mono tracking-wider uppercase font-bold text-emerald-700">
                  {{ project.systemStatus || 'Production Active' }}
                </span>
              </div>
            </div>

            <!-- Center: Project Title & Serial Number -->
            <div class="space-y-1.5 pt-2">
              <div class="flex items-center gap-2">
                <span class="font-poster text-3xl text-crimson-600 tracking-wider leading-none">
                  0{{ index + 1 }}
                </span>
                <span class="text-[11px] font-mono tracking-wider text-slate-400 font-semibold uppercase">
                  // {{ project.category }}
                </span>
              </div>

              <h3 class="font-display font-bold text-lg sm:text-xl text-slate-900 tracking-tight leading-snug">
                {{ project.title }}
              </h3>
            </div>

            <!-- Bottom: Tech Stack Chips & Action Trigger -->
            <div class="pt-3 border-t border-slate-100 flex items-center justify-between">
              <div class="flex flex-wrap gap-1.5 max-w-[210px]">
                <span
                  v-for="(tag, tIdx) in project.tags.slice(0, 3)"
                  :key="tIdx"
                  class="px-2 py-0.5 rounded-lg text-[10px] font-mono bg-slate-100 border border-slate-200 text-slate-700 font-medium"
                >
                  {{ tag }}
                </span>
                <span
                  v-if="project.tags.length > 3"
                  class="px-1.5 py-0.5 rounded-lg text-[10px] font-mono bg-amber-50 border border-amber-200 text-amber-700 font-bold"
                >
                  +{{ project.tags.length - 3 }}
                </span>
              </div>

              <!-- Interactive Key Trigger Button -->
              <button
                type="button"
                class="w-10 h-10 rounded-xl bg-crimson-600 hover:bg-crimson-500 text-white flex items-center justify-center shadow-[0_4px_12px_rgba(220,38,38,0.35)] transition-all hover:scale-110 active:scale-95 cursor-pointer z-30"
                title="Open Dossier / Modal"
                @click.stop="triggerModal"
              >
                <Maximize2 class="w-4 h-4" />
              </button>
            </div>

          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<style scoped>
.gfc-root {
  --gfc-px: 0;
  --gfc-py: 0;
  --gfc-ease: cubic-bezier(0.2, 0.8, 0.2, 1);
  --gfc-spring: cubic-bezier(0.34, 1.36, 0.5, 1);
  --gfc-hinge: 0deg;
  --gfc-lift: 24px;
  perspective: 1200px;
}

/* 3D Mechanical Tilt */
.gfc-tilt {
  transform: perspective(1400px) rotateX(calc(var(--gfc-py) * -3deg)) rotateY(calc(var(--gfc-px) * 4deg));
  transition: transform 0.6s var(--gfc-ease);
}

/* Front White Folder Panel Hinged at Bottom Edge */
.gfc-front {
  transform-origin: 50% 100%;
  transform: perspective(800px) rotateX(var(--gfc-hinge));
  transition: transform 0.7s var(--gfc-spring), box-shadow 0.6s var(--gfc-ease);
}

/* Hover State: Front pocket tilts open slightly, sheet peeks out */
.gfc-hovered {
  --gfc-hinge: -12deg;
  --gfc-lift: -34px;
}

.gfc-hovered .gfc-shadow {
  transform: translateY(6px) scale(1.05);
  opacity: 0.8;
}

/* Open State: Front pocket swings forward, paper sheet rises high and fully reveals job deliverables! */
.gfc-open {
  --gfc-hinge: -24deg;
  --gfc-lift: -110px;
}

.gfc-open .gfc-front {
  box-shadow: 0 25px 45px -10px rgba(15, 23, 42, 0.22);
}

.gfc-open .gfc-shadow {
  transform: translateY(12px) scale(1.12);
  opacity: 0.9;
}

/* Realistic Paper Document Sheet Physics */
.gfc-sheet {
  transform-origin: 50% 100%;
  transform: translate(0px, var(--gfc-lift));
  transition:
    transform 0.65s var(--gfc-spring),
    box-shadow 0.35s var(--gfc-ease);
}

/* Sheet interaction when open or hovered */
.gfc-sheet:hover {
  box-shadow: 0 20px 40px -8px rgba(15, 23, 42, 0.22) !important;
}

.gfc-open .gfc-sheet:hover {
  transform: translate(0px, calc(var(--gfc-lift) - 8px)) scale(1.02) !important;
}

@media (max-width: 380px) {
  .gfc-stage {
    transform: scale(0.9);
    transform-origin: top center;
  }
}

@media (prefers-reduced-motion: reduce) {
  .gfc-root *, .gfc-tilt, .gfc-front, .gfc-sheet {
    transition: none !important;
    animation: none !important;
    transform: none !important;
  }
}
</style>
