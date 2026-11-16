<script setup>
import { ref, computed, onMounted, onUnmounted, watch, nextTick } from 'vue'

const props = defineProps({
  scrollContainerRef: {
    type: Object,
    default: null,
  },
  texts: {
    type: Array,
    default: () => ['React Bits', 'Scroll Down'],
  },
  velocity: {
    type: Number,
    default: 100,
  },
  color: {
    type: String,
    default: undefined,
  },
  fontSize: {
    type: [Number, String],
    default: undefined,
  },
  fontWeight: {
    type: [Number, String],
    default: undefined,
  },
  skewWithVelocity: {
    type: Number,
    default: 0,
  },
  scaleWithVelocity: {
    type: Number,
    default: 0,
  },
  draggable: {
    type: Boolean,
    default: false,
  },
  outlineAlternate: {
    type: Boolean,
    default: false,
  },
  gap: {
    type: Number,
    default: 0,
  },
  className: {
    type: String,
    default: '',
  },
  damping: {
    type: Number,
    default: 50,
  },
  stiffness: {
    type: Number,
    default: 400,
  },
  numCopies: {
    type: Number,
    default: 6,
  },
  separator: {
    type: String,
    default: '',
  },
  fadeEdges: {
    type: Boolean,
    default: false,
  },
  pauseOnHover: {
    type: Boolean,
    default: false,
  },
  velocityMapping: {
    type: Object,
    default: () => ({ input: [0, 1000], output: [0, 5] }),
  },
  parallaxClassName: {
    type: String,
    default: 'parallax',
  },
  scrollerClassName: {
    type: String,
    default: 'scroller',
  },
  parallaxStyle: {
    type: Object,
    default: () => ({}),
  },
  scrollerStyle: {
    type: Object,
    default: () => ({}),
  },
})

// Polynomial smootherstep for soft alpha fade mask
const smootherstep = (t) => t * t * t * (t * (t * 6 - 15) + 10)
const FADE_STEPS = Array.from({ length: 9 }, (_, i) => i / 8)
const FADE_MASK = `linear-gradient(to right, ${[
  ...FADE_STEPS.map((t) => `rgba(0, 0, 0, ${smootherstep(t).toFixed(3)}) ${(t * 12).toFixed(1)}%`),
  ...FADE_STEPS.map((t) => `rgba(0, 0, 0, ${smootherstep(1 - t).toFixed(3)}) ${(88 + t * 12).toFixed(1)}%`),
].join(', ')})`

const OUTLINE_STYLE = {
  WebkitTextFillColor: 'transparent',
  WebkitTextStroke: 'max(1.5px, 0.028em) currentColor',
}

function wrap(min, max, v) {
  const range = max - min
  if (range <= 0) return min
  const mod = (((v - min) % range) + range) % range
  return mod + min
}

const sectionRef = ref(null)
const isSectionHovered = ref(false)

// Row State Management
const rowStates = ref(
  props.texts.map((_, index) => ({
    baseX: 0,
    skewX: 0,
    scaleY: 1,
    copyWidth: 0,
    directionFactor: index % 2 !== 0 ? -1 : 1,
    pace: 1,
    fling: 0,
    drag: {
      active: false,
      pointerId: -1,
      lastX: 0,
      lastTime: 0,
      velocity: 0,
      travel: 0,
    },
  }))
)

// Refs for measuring copy spans
const copyRefs = ref([])
const setCopyRef = (el, index) => {
  if (el) {
    copyRefs.value[index] = el
    updateCopyWidth(index)
  }
}

const updateCopyWidth = (index) => {
  const el = copyRefs.value[index]
  if (el && rowStates.value[index]) {
    rowStates.value[index].copyWidth = el.offsetWidth || 0
  }
}

// Global Scroll Velocity Tracking
let lastScrollY = 0
let lastScrollTime = performance.now()
let rawScrollVelocity = 0
let smoothScrollVelocity = 0

const onScroll = () => {
  const container = props.scrollContainerRef
  const currentY = container ? container.scrollTop : window.scrollY
  const currentTime = performance.now()
  const dt = Math.max(currentTime - lastScrollTime, 1)

  const dy = currentY - lastScrollY
  rawScrollVelocity = (dy / dt) * 1000

  lastScrollY = currentY
  lastScrollTime = currentTime
}

let resizeObserver = null
let animationFrameId = null
let lastFrameTime = performance.now()

// Animation Frame Loop matching React Bits physics
const animate = (currentTime) => {
  const delta = Math.min(currentTime - lastFrameTime, 64)
  lastFrameTime = currentTime
  const dtSeconds = delta / 1000

  // Dampen scroll velocity to zero when not scrolling
  rawScrollVelocity *= Math.exp(-delta / 120)
  if (Math.abs(rawScrollVelocity) < 0.5) rawScrollVelocity = 0

  // Smooth scroll velocity spring ease
  smoothScrollVelocity += (rawScrollVelocity - smoothScrollVelocity) * (1 - Math.exp(-delta / 140))

  // Map smooth velocity to velocity factor
  const input = props.velocityMapping?.input || [0, 1000]
  const output = props.velocityMapping?.output || [0, 5]
  const clampedVel = Math.min(Math.max(Math.abs(smoothScrollVelocity), input[0]), input[1])
  const ratio = (clampedVel - input[0]) / (input[1] - input[0] || 1)
  const mappedFactor = ratio * (output[1] - output[0]) + output[0]

  rowStates.value.forEach((row, index) => {
    const grab = row.drag
    const baseVel = index % 2 !== 0 ? -props.velocity : props.velocity
    const targetPace = grab.active || (props.pauseOnHover && isSectionHovered.value) ? 0 : 1
    row.pace += (targetPace - row.pace) * (1 - Math.exp(-delta / 150))

    let moveBy = row.directionFactor * baseVel * dtSeconds

    if (smoothScrollVelocity < -5) {
      row.directionFactor = -1
    } else if (smoothScrollVelocity > 5) {
      row.directionFactor = 1
    }

    moveBy += row.directionFactor * moveBy * mappedFactor
    let travel = moveBy * row.pace

    if (!grab.active && row.fling !== 0) {
      travel += row.fling * dtSeconds
      row.fling *= Math.exp(-delta / 420)
      if (Math.abs(row.fling) < 4) row.fling = 0
    }

    row.baseX += travel

    // Skew and scale surges
    if (props.skewWithVelocity || props.scaleWithVelocity || row.skewX !== 0 || row.scaleY !== 1) {
      const thrown = grab.active ? grab.velocity : row.fling
      const scrollSurge = Math.tanh(Math.abs(smoothScrollVelocity) / 1600) * row.pace
      const throwSurge = Math.tanh(Math.abs(thrown) / 2000)
      const surge = Math.max(scrollSurge, throwSurge)
      const heading =
        throwSurge > scrollSurge
          ? Math.sign(thrown)
          : Math.sign(travel) || row.directionFactor * Math.sign(baseVel)

      const ease = 1 - Math.exp(-delta / 110)
      const nextSkew = row.skewX + (-heading * props.skewWithVelocity * surge - row.skewX) * ease
      const nextScale = row.scaleY + (1 + props.scaleWithVelocity * surge - row.scaleY) * ease

      row.skewX = Math.abs(nextSkew) < 0.01 && !props.skewWithVelocity ? 0 : nextSkew
      row.scaleY = Math.abs(nextScale - 1) < 0.0005 && !props.scaleWithVelocity ? 1 : nextScale
    }
  })

  animationFrameId = requestAnimationFrame(animate)
}

// Drag & Pointer interaction
const handlePointerDown = (event, index) => {
  if (!props.draggable || (event.pointerType === 'mouse' && event.button !== 0)) return
  const row = rowStates.value[index]
  if (!row) return
  const grab = row.drag
  grab.active = true
  grab.pointerId = event.pointerId
  grab.lastX = event.clientX
  grab.lastTime = event.timeStamp
  grab.velocity = 0
  grab.travel = 0
  row.fling = 0
  event.currentTarget.setPointerCapture?.(event.pointerId)
}

const handlePointerMove = (event, index) => {
  const row = rowStates.value[index]
  if (!row) return
  const grab = row.drag
  if (!grab.active || event.pointerId !== grab.pointerId) return
  const dx = event.clientX - grab.lastX
  const dt = Math.max(event.timeStamp - grab.lastTime, 1)
  grab.lastX = event.clientX
  grab.lastTime = event.timeStamp
  grab.travel += Math.abs(dx)
  row.baseX += dx
  grab.velocity += ((dx / dt) * 1000 - grab.velocity) * (1 - Math.exp(-dt / 50))
}

const handlePointerUp = (event, index) => {
  const row = rowStates.value[index]
  if (!row) return
  const grab = row.drag
  if (!grab.active || event.pointerId !== grab.pointerId) return
  grab.active = false
  const resting = event.timeStamp - grab.lastTime > 90
  row.fling = resting ? 0 : Math.max(-5000, Math.min(5000, grab.velocity))
  grab.velocity = 0
  if (event.currentTarget.hasPointerCapture?.(event.pointerId)) {
    event.currentTarget.releasePointerCapture(event.pointerId)
  }
}

const handleClickCapture = (event, index) => {
  const row = rowStates.value[index]
  if (row && row.drag.travel > 6) {
    event.preventDefault()
    event.stopPropagation()
  }
}

// Helper to compute wrap transform
const getScrollerTransform = (index) => {
  const row = rowStates.value[index]
  if (!row) return 'translate3d(0, 0, 0)'
  const w = row.copyWidth || 0
  const x = w === 0 ? 0 : wrap(-w, 0, row.baseX)
  return `translate3d(${x.toFixed(2)}px, 0, 0) skewX(${row.skewX.toFixed(2)}deg) scaleY(${row.scaleY.toFixed(3)})`
}

// Computed Styles
const computedSectionStyle = computed(() => ({
  width: '100%',
  ...(props.fadeEdges ? { WebkitMaskImage: FADE_MASK, maskImage: FADE_MASK } : {}),
}))

const getTypeStyle = (index) => {
  const isOutline = props.outlineAlternate && index % 2 !== 0
  return {
    ...(props.fontSize !== undefined
      ? { fontSize: typeof props.fontSize === 'number' ? `${props.fontSize}px` : props.fontSize, lineHeight: 1 }
      : {}),
    ...(props.fontWeight !== undefined ? { fontWeight: props.fontWeight } : {}),
    ...(props.color ? { color: props.color } : {}),
    ...(isOutline ? OUTLINE_STYLE : {}),
  }
}

onMounted(() => {
  nextTick(() => {
    // Measure initial widths
    copyRefs.value.forEach((_, i) => updateCopyWidth(i))

    // Observe size changes
    if (typeof ResizeObserver !== 'undefined') {
      resizeObserver = new ResizeObserver(() => {
        copyRefs.value.forEach((_, i) => updateCopyWidth(i))
      })
      copyRefs.value.forEach((el) => {
        if (el) resizeObserver.observe(el)
      })
    }

    // Scroll listener
    const target = props.scrollContainerRef || window
    target.addEventListener('scroll', onScroll, { passive: true })

    // Start animation loop
    animationFrameId = requestAnimationFrame(animate)
  })
})

onUnmounted(() => {
  if (resizeObserver) resizeObserver.disconnect()
  const target = props.scrollContainerRef || window
  target.removeEventListener('scroll', onScroll)
  if (animationFrameId) cancelAnimationFrame(animationFrameId)
})

watch(
  () => props.texts,
  (newTexts) => {
    rowStates.value = newTexts.map((_, index) => ({
      baseX: 0,
      skewX: 0,
      scaleY: 1,
      copyWidth: 0,
      directionFactor: index % 2 !== 0 ? -1 : 1,
      pace: 1,
      fling: 0,
      drag: {
        active: false,
        pointerId: -1,
        lastX: 0,
        lastTime: 0,
        velocity: 0,
        travel: 0,
      },
    }))
    nextTick(() => {
      copyRefs.value.forEach((_, i) => updateCopyWidth(i))
    })
  },
  { deep: true }
)
</script>

<template>
  <section
    ref="sectionRef"
    class="scroll-velocity-root select-none overflow-hidden"
    :style="computedSectionStyle"
    @pointerenter="isSectionHovered = true"
    @pointerleave="isSectionHovered = false"
  >
    <div
      v-for="(text, index) in texts"
      :key="index"
      :class="[parallaxClassName, draggable ? 'cursor-grab active:cursor-grabbing' : '']"
      :style="{
        ...(draggable ? { userSelect: 'none', WebkitUserSelect: 'none', touchAction: 'pan-y' } : {}),
        ...parallaxStyle,
      }"
      @pointerdown="handlePointerDown($event, index)"
      @pointermove="handlePointerMove($event, index)"
      @pointerup="handlePointerUp($event, index)"
      @pointercancel="handlePointerUp($event, index)"
      @click.capture="handleClickCapture($event, index)"
    >
      <div
        :class="scrollerClassName"
        :style="{
          transform: getScrollerTransform(index),
          willChange: 'transform',
          ...getTypeStyle(index),
          ...scrollerStyle,
        }"
      >
        <span
          v-for="copyIdx in numCopies"
          :key="copyIdx"
          :ref="(el) => copyIdx === 1 ? setCopyRef(el, index) : null"
          :class="className"
          :aria-hidden="copyIdx > 1 ? true : undefined"
          class="inline-flex items-center flex-shrink-0"
          :style="!separator && gap > 0 ? { paddingRight: gap + 'px' } : undefined"
        >
          <span>{{ text }}</span>
          <span
            v-if="separator"
            class="text-amber-300/90 inline-block text-[0.7em] select-none align-middle"
            :style="gap > 0 ? { margin: `0 ${gap / 2}px` } : { margin: '0 18px' }"
          >
            {{ separator }}
          </span>
          <span v-else-if="gap > 0" :style="{ width: gap + 'px' }"></span>
        </span>
      </div>
    </div>
  </section>
</template>

<style scoped>
.parallax {
  position: relative;
  overflow: hidden;
  padding: 0.75rem 0;
}

.scroller {
  display: flex;
  white-space: nowrap;
  text-align: center;
  font-family: inherit;
  font-size: 2.5rem;
  line-height: 1.1;
  font-weight: 900;
  letter-spacing: 0.02em;
  filter: drop-shadow(0 2px 6px rgba(10, 35, 75, 0.2));
}

.scroller span {
  flex-shrink: 0;
}

@media (min-width: 768px) {
  .scroller {
    font-size: 5.5rem;
    line-height: 1.1;
  }
}

@media (min-width: 1280px) {
  .scroller {
    font-size: 6.5rem;
    line-height: 1.1;
  }
}
</style>
