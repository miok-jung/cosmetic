<script setup lang="ts">
import { Icon } from '@iconify/vue'

const props = defineProps<{ rating: number }>()

// n번째 별이 채워질 비율 (0~100%)
const fillWidth = (n: number): string =>
  `${Math.min(Math.max(props.rating - (n - 1), 0), 1) * 100}%`
</script>

<template>
  <span class="stars" role="img" :aria-label="`별점 5점 만점에 ${rating.toFixed(1)}점`">
    <span v-for="n in 5" :key="n" class="star">
      <Icon icon="lucide:star" />
      <span class="fill" :style="{ width: fillWidth(n) }">
        <Icon icon="lucide:star" />
      </span>
    </span>
  </span>
</template>

<style scoped>
.stars {
  display: inline-flex;
  gap: 2px;
  color: #f59e0b;
}
.star {
  position: relative;
  display: inline-flex;
}
.fill {
  position: absolute;
  top: 0;
  left: 0;
  display: flex;
  overflow: hidden;
}
.fill svg {
  flex-shrink: 0;
}
.fill :deep(path) {
  fill: currentColor;
}
</style>
