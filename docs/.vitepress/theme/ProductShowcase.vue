<template>
  <section class="product-showcase" :style="containerVars">
    <h2 class="ps-title">热门硬件产品</h2>
    <p class="ps-subtitle">左右箭头 · 触摸滑动切换卡片</p>

    <div ref="trackWrap" class="ps-track-wrap">
      <ul class="ps-track" :style="trackStyle">
        <li
          v-for="(item, i) in items"
          :key="i"
          class="ps-card"
          :class="{ 'is-active': i === activeIndex }"
          :style="cardStyle(i)"
          @click="activeIndex = i"
        >
          <div class="ps-card__img">
            <img :src="item.image" :alt="item.title" loading="lazy" decoding="async" />
          </div>
          <div class="ps-card__body">
            <h3 class="ps-card__title">{{ item.title }}</h3>
            <p class="ps-card__desc">{{ item.description }}</p>
            <a
              v-if="item.link"
              class="ps-card__link"
              :href="item.link"
              target="_blank"
              rel="noopener"
            >
              了解详情 →
            </a>
          </div>
        </li>
      </ul>

      <!-- 左右箭头 -->
      <button
        class="ps-arrow ps-arrow--prev"
        :disabled="activeIndex <= 0"
        @click="step(-1)"
        aria-label="上一个"
      >‹</button>
      <button
        class="ps-arrow ps-arrow--next"
        :disabled="activeIndex >= items.length - 1"
        @click="step(1)"
        aria-label="下一个"
      >›</button>
    </div>

    <!-- 底部圆点 -->
    <div class="ps-dots">
      <span
        v-for="(_, i) in items"
        :key="i"
        class="ps-dot"
        :class="{ 'is-active': i === activeIndex }"
        @click="activeIndex = i"
      ></span>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { withBase } from 'vitepress'

/* ========== 商品数据：改这里换图片和描述 ==========
 * 所有路径以 / 开头（public 目录为根），组件内部自动 withBase(base) 适配部署子路径。
 */
const rawItems = [
  {
    title: 'Clone-RVG2-Board 开发板',
    description: '开源 RV1106 开发板, 全套软硬件资料, 二次开发无障碍.',
    image: '/product/Clone-RVG2-Board.png',
    link: '/docs/Clone-RVG2-Board/main.md',
  },
  {
    title: 'Clone-RVG2-Board 开发板',
    description: '开源 RV1106 开发板, 全套软硬件资料, 二次开发无障碍.',
    image: '/product/Clone-RVG2-Board1.png',
    link: '/docs/Clone-RVG2-Board/main.md',
  },
  {
    title: 'Clone-RVG2-Board 开发板',
    description: '开源 RV1106 开发板, 全套软硬件资料, 二次开发无障碍.',
    image: '/product/Clone-RVG2-Board2.png',
    link: '/docs/Clone-RVG2-Board/main.md',
  },
]

// 路径处理: .md → VitePress SPA 可路由的无扩展名; /开头 → withBase 适配部署子路径(站点 base: '/Clone-OpenSoure-HardWare/')
function toViteLink(p) {
  if (!p) return p
  // 先剥 .md 扩展名（VitePress SPA 路由不识别 .md）
  let url = p.replace(/\.md$/i, '')
  // 相对路径 /xxx → withBase 加部署前缀
  if (url.startsWith('/')) url = withBase(url)
  return url
}
const items = rawItems.map((it) => ({
  ...it,
  image: withBase(it.image),
  link: toViteLink(it.link),
}))

/* ========== 可调尺寸变量 ==========
 * 想改卡片大小？调下面 4 个数值：
 *   CARD_W   — 卡片宽度（图片跟着 1:1 自动等高）
 *   CARD_GAP — 卡片之间的水平间距
 *   RADIUS   — 卡片圆角
 *   PERSPECTIVE — 3D 透视强度（跟着 CARD_W 缩放一般不用改）
 * 移动端尺寸写在 CSS @media 里。
 */
const CARD_W = 300
const CARD_GAP = 28
const RADIUS = 18
const PERSPECTIVE = CARD_W * 1.5

/* 容器 CSS 变量（让卡片样式读这几个变量，改值自动联动） */
const containerVars = computed(() => ({
  '--ps-card-w': CARD_W + 'px',
  '--ps-card-gap': CARD_GAP + 'px',
  '--ps-radius': RADIUS + 'px',
}))

/* ========== 状态 ========== */
const activeIndex = ref(Math.floor((items.length - 1) / 2))
const trackWrap = ref(null)
const dragX = ref(0)
let startX = 0
let startDrag = 0
let dragging = false

/* ========== 轨道 transform ==========
 * 水平居中改由 CSS calc 计算（轨道 left:50% 相对 wrap，再按 activeIndex 回移），
 * 只依赖 CSS 变量里的卡片宽高与间距，不依赖 JS 测量的容器宽度：
 * 首屏 SSR / 刷新当帧即为居中，无需等挂载测量后跳回，消除"先偏左下再居中"的闪烁。
 */
const trackStyle = computed(() => ({
  '--ps-active': activeIndex.value,
  '--ps-drag': dragX.value + 'px',
}))

function cardStyle(i) {
  const dist = i - activeIndex.value
  const abs = Math.abs(dist)
  const scale = abs === 0 ? 1 : abs === 1 ? 0.88 : abs === 2 ? 0.76 : 0.64
  const opacity = abs <= 2 ? 1 : Math.max(0.2, 0.8 - abs * 0.15)
  const rotateY = dist === 0 ? 0 : dist > 0 ? -14 : 14
  const z = 100 - abs * 10
  return {
    transform: `translate3d(0, 0, 0) scale(${scale}) perspective(${PERSPECTIVE}px) rotateY(${rotateY}deg)`,
    opacity,
    zIndex: z,
  }
}

/* ========== 交互 ========== */
function step(delta) {
  const next = Math.max(0, Math.min(items.length - 1, activeIndex.value + delta))
  if (next !== activeIndex.value) activeIndex.value = next
}
function onTouchStart(e) {
  dragging = true
  startX = e.touches[0].clientX
  startDrag = dragX.value
}
function onTouchMove(e) {
  if (!dragging) return
  dragX.value = startDrag + (e.touches[0].clientX - startX)
}
function readStride() {
  const card = trackWrap.value?.querySelector('.ps-card')
  const cs = card ? getComputedStyle(card) : null
  const w = (cs && parseFloat(cs.width)) || CARD_W
  const gap = (cs && parseFloat(cs.marginRight)) || CARD_GAP
  return w + gap
}
function onTouchEnd() {
  dragging = false
  const threshold = readStride() * 0.4
  if (dragX.value > threshold) step(-1)
  else if (dragX.value < -threshold) step(1)
  dragX.value = 0
}

onMounted(() => {
  trackWrap.value?.addEventListener('touchstart', onTouchStart, { passive: true })
  trackWrap.value?.addEventListener('touchmove', onTouchMove, { passive: true })
  trackWrap.value?.addEventListener('touchend', onTouchEnd)
})
onBeforeUnmount(() => {
  trackWrap.value?.removeEventListener('touchstart', onTouchStart)
  trackWrap.value?.removeEventListener('touchmove', onTouchMove)
  trackWrap.value?.removeEventListener('touchend', onTouchEnd)
})
</script>

<style scoped>
.product-showcase {
  /* ====== 可调尺寸（从 CSS 变量读，JS containerVars 也会注入一份） ====== */
  --ps-card-w: 320px;
  --ps-card-gap: 28px;
  --ps-radius: 18px;

  /* 配色 */
  --ps-bg: var(--vp-c-bg, #fff);
  --ps-border: var(--vp-c-divider, rgba(127, 127, 127, 0.2));
  --ps-text: var(--vp-c-text-1, #222);
  --ps-text-2: var(--vp-c-text-2, #555);
  --ps-accent: var(--vp-c-brand-1, #3b82f6);
  --ps-card-bg: var(--vp-c-bg-soft, rgba(127, 127, 127, 0.04));

  padding: 64px 16px 80px;
  text-align: center;
  background: var(--ps-bg);
}
.ps-title {
  font-size: 28px;
  font-weight: 700;
  margin: 0 0 6px;
  color: var(--ps-text);
}
.ps-subtitle {
  font-size: 14px;
  color: var(--ps-text-2);
  margin: 0 0 40px;
}

/* 轨道容器 */
.ps-track-wrap {
  position: relative;
  max-width: 1400px;
  margin: 0 auto;
  overflow: hidden;
  /* padding 给卡片上下留白——比卡片高度大时卡片垂直居中在中间 */
  padding: 28px 0 48px;
  cursor: grab;
}
.ps-track-wrap:active { cursor: grabbing; }

/* 轨道 */
.ps-track {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  gap: 0;
  will-change: transform;
  /* 以 wrap 中点为基准：left:50% 让轨道起点落在容器中线，
     translateX 再回退 activeIndex 卡片中心到中线的距离，首屏即居中 */
  position: relative;
  left: 50%;
  transform: translate3d(
    calc(
      var(--ps-drag, 0px)
      - var(--ps-active, 0) * (var(--ps-card-w) + var(--ps-card-gap))
      - var(--ps-card-w) / 2
    ),
    0,
    0
  );
  transition: transform 0.45s cubic-bezier(0.22, 0.61, 0.36, 1);
}

/* ========== 卡片 ========== */
.ps-card {
  position: relative;
  width: var(--ps-card-w);
  flex-shrink: 0;
  margin-right: var(--ps-card-gap);
  background: var(--ps-card-bg);
  border-radius: var(--ps-radius);
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.12), 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: transform 0.45s cubic-bezier(0.22, 0.61, 0.36, 1),
              opacity 0.45s ease,
              box-shadow 0.3s ease;
  transform-origin: center center;
  cursor: pointer;
}
.ps-card.is-active {
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.22), 0 4px 16px rgba(0, 0, 0, 0.12);
  outline: 2px solid var(--ps-accent);
  outline-offset: 3px;
}
.ps-card:hover {
  box-shadow: 0 18px 42px rgba(0, 0, 0, 0.18);
}

/* ====== 图片 1:1（跟卡片宽度自动等高） ====== */
.ps-card__img {
  width: 100%;
  aspect-ratio: 1 / 1;
  background: linear-gradient(135deg, #f0f4ff, #e8ecf8);
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}
.ps-card__img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}
.ps-card.is-active .ps-card__img img {
  transform: scale(1.04);
}

.ps-card__body {
  padding: 16px 18px 20px;
}
.ps-card__title {
  font-size: 16px;
  font-weight: 600;
  color: var(--ps-text);
  margin: 0 0 8px;
  line-height: 1.35;
  /* 标题超长截两行 */
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.ps-card__desc {
  font-size: 13px;
  color: var(--ps-text-2);
  margin: 0 0 12px;
  line-height: 1.55;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.ps-card__link {
  display: inline-block;
  font-size: 12.5px;
  color: var(--ps-accent);
  text-decoration: none;
  font-weight: 500;
}
.ps-card__link:hover {
  text-decoration: underline;
}

/* 箭头 */
.ps-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 44px;
  height: 44px;
  border-radius: 50%;
  border: 1px solid var(--ps-border);
  background: var(--ps-card-bg);
  color: var(--ps-text);
  font-size: 24px;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 200;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.1);
  transition: background 0.2s, transform 0.2s;
}
.ps-arrow:hover:not(:disabled) {
  background: var(--ps-accent);
  color: #fff;
  transform: translateY(-50%) scale(1.08);
}
.ps-arrow:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}
.ps-arrow--prev { left: 16px; }
.ps-arrow--next { right: 16px; }

/* 圆点 */
.ps-dots {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-top: 12px;
}
.ps-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--ps-border);
  cursor: pointer;
  transition: background 0.2s, transform 0.2s;
}
.ps-dot.is-active {
  background: var(--ps-accent);
  transform: scale(1.4);
}

/* 暗色微调 */
html.dark .ps-card__img {
  background: linear-gradient(135deg, #1a1d2e, #141726);
}

/* ====== 移动端适配（可覆盖 CARD_W 等变量） ====== */
@media (max-width: 640px) {
  .product-showcase {
    padding: 40px 8px 56px;
    --ps-card-w: 220px;
    --ps-card-gap: 20px;
    --ps-radius: 14px;
  }
  .ps-title { font-size: 22px; }
  .ps-subtitle { font-size: 12.5px; margin-bottom: 28px; }
  .ps-card__title { font-size: 14px; }
  .ps-card__desc { font-size: 12px; }
  .ps-arrow { width: 36px; height: 36px; font-size: 20px; }
  .ps-arrow--prev { left: 4px; }
  .ps-arrow--next { right: 4px; }
}
</style>
