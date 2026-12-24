<script setup lang="ts">
import { ref } from 'vue'
import { Icon } from '@iconify/vue'
import heroImage from '@/assets/images/main/hero.jpg'

interface Slide {
  title: string
  description: string
  image: string
}

// 2, 3번 슬라이드는 임시 내용입니다
const slides: Slide[] = [
  {
    title: 'Glow Your True Beauty',
    description: '지금, 가장 빛나는 당신을 위한 루모라의 새로운 컬렉션',
    image: heroImage,
  },
  { title: 'Second Slide', description: '두 번째 슬라이드 설명', image: heroImage },
  { title: 'Third Slide', description: '세 번째 슬라이드 설명', image: heroImage },
]
const current = ref(0)
</script>

<template>
  <section class="hero" :style="{ backgroundImage: `url(${slides[current]?.image})` }">
    <div class="content">
      <p>NEW ARRIVAL</p>
      <h1>{{ slides[current]?.title }}</h1>
      <p>{{ slides[current]?.description }}</p>
      <a href="#" class="button">
        SHOP NOW
        <Icon icon="lucide:arrow-right" class="arrow" aria-hidden="true" />
      </a>
      <div class="pages">
        <button
          v-for="(slide, i) in slides"
          :key="slide.title"
          type="button"
          :class="{ active: i === current }"
          :aria-label="`${i + 1}번 슬라이드`"
          @click="current = i"
        >
          0{{ i + 1 }}
        </button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  min-height: 746px;
  display: flex;
  align-items: center;
  padding: 40px 75px;
  background: #e3ced1 center / cover no-repeat;
}
.content {
  max-width: 300px;
}
h1 {
  margin: 48px 0;
  font-size: 60px;
  font-weight: 400;
  line-height: 1.2;
  color: #5b21b6;
}
.button {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin: 40px 0;
  padding: 16px 24px;
  border-radius: 30px;
  background: #000;
  color: #fff;
  text-decoration: none;
}
.arrow {
  width: 20px;
  height: 20px;
}
.pages {
  display: flex;
  gap: 16px;
}
.pages button {
  border: 0;
  border-bottom: 3px solid transparent;
  background: none;
  color: #5b21b6;
  cursor: pointer;
}
.pages .active {
  border-bottom-color: #5b21b6;
}
@media (max-width: 768px) {
  .hero {
    padding: 40px 24px;
    background-position: 30% center;
  }
  h1 {
    font-size: 44px;
  }
}
</style>
