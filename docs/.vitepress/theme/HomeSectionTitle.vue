<template>
  <section class="home-section-title">
    <h2 class="hs-title">{{ title }}</h2>
    <p v-if="subtitle" class="hs-subtitle">{{ subtitle }}</p>
  </section>
</template>

<script setup>
// 在这里改首页 features 区块标题/副标题
const title = '开源项目合集'
const subtitle = '开源硬件 · 开源软件 · 配套 SDK'
</script>

<style scoped> /* 和 ProductShowcase 的 .ps-title / .ps-subtitle 样式对齐 */
.home-section-title {
  text-align: center;
  padding: 10px 16px 32px;
}
.hs-title {
  font-size: 28px;
  font-weight: 700;
  margin: 0 0 6px;
  color: var(--vp-c-text-1);
}
.hs-subtitle {
  font-size: 14px;
  color: var(--vp-c-text-2);
  margin: 0;
}
@media (max-width: 640px) {
  .home-section-title { padding-top: 32px; }
  .hs-title { font-size: 22px; }
  .hs-subtitle { font-size: 12.5px; }
}
</style>
