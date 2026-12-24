<script setup lang="ts">
import leftImage from '@/assets/images/main/brand1.jpg'
import rightImage from '@/assets/images/main/brand2.jpg'
</script>

<template>
  <section class="brand">
    <img :src="leftImage" alt="분홍 종이 사이로 보이는 입술" />
    <div>
      <p class="label">OUR BRAND</p>
      <h2>자연이 주는 아름다움을<br />피부에 그대로</h2>
      <p>루모라는 자연에서 영감을 받은<br />순수한 성분으로 건강한 아름다움을 선사합니다.</p>
      <a href="#">브랜드 스토리 →</a>
    </div>
    <img :src="rightImage" alt="헤어밴드와 화장품 용기" />
  </section>
</template>

<style scoped>
.brand {
  display: grid;
  grid-template-columns: 1fr 1.3fr 1fr;
  align-items: center;
  gap: 56px;
  padding: 75px 56px 140px;
}
img {
  width: 100%;
}
.label {
  color: #6d28d9;
  font-weight: 700;
}
a {
  display: inline-block;
  padding: 10px 24px;
  border: 1px solid #000;
  border-radius: 24px;
  color: #000;
  text-decoration: none;
}
@media (max-width: 900px) {
  .brand {
    grid-template-columns: 1fr;
    padding: 40px 16px;
    gap: 24px;
  }
}
</style>
