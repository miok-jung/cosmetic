<script setup lang="ts">
import { Icon } from '@iconify/vue'

interface Service {
  icon: string
  title: string
  text: string
}

const services: Service[] = [
  { icon: 'lucide:van', title: '무료 배송', text: '3만원 이상 구매 시' },
  { icon: 'lucide:gift', title: '선물 포장 서비스', text: '5만원 이상 구매 시' },
  { icon: 'lucide:shield-check', title: '정품 보장', text: '모든 상품은 정품입니다.' },
]
</script>

<template>
  <ul class="services">
    <li v-for="service in services" :key="service.title">
      <Icon :icon="service.icon" class="icon" aria-hidden="true" />
      <div>
        <strong>{{ service.title }}</strong>
        <p>{{ service.text }}</p>
      </div>
    </li>
  </ul>
</template>

<style scoped>
.services {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 24px;
  margin: 0;
  padding: 70px 95px;
  list-style: none;
  background: #ede9fe;
}
li {
  display: flex;
  align-items: center;
  gap: 40px;
}
.icon {
  flex-shrink: 0;
  width: 40px;
  height: 40px;
  color: #7c3aed;
}
p {
  margin: 8px 0 0;
  font-size: 14px;
}
@media (max-width: 768px) {
  .services {
    padding: 32px 24px;
    flex-direction: column;
  }
}
</style>
