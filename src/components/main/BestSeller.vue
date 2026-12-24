<script setup lang="ts">
import { ref } from 'vue'
import { Icon } from '@iconify/vue'
import StarRating from '@/components/StarRating.vue'
import image1 from '@/assets/images/main/product1.jpg'
import image2 from '@/assets/images/main/product2.jpg'
import image3 from '@/assets/images/main/product3.jpg'
import image4 from '@/assets/images/main/product4.jpg'

interface Product {
  id: number
  name: string
  description: string
  price: number
  reviews: number
  image: string
  liked: boolean
  rating: number
}

// 3.0 ~ 5.0 사이, 소수점 첫째 자리
const randomRating = (): number => Math.round((3 + Math.random() * 2) * 10) / 10

const products = ref<Product[]>([
  {
    id: 1,
    name: '매트 립',
    description: '한층 성숙해보이는 매트 립',
    price: 32000,
    reviews: 1234,
    image: image1,
    liked: false,
    rating: randomRating(),
  },
  {
    id: 2,
    name: '핑크블라썸 향수',
    description: '은은한 로즈레미 향수',
    price: 43100,
    reviews: 764,
    image: image2,
    liked: true,
    rating: randomRating(),
  },
  {
    id: 3,
    name: '블러셔',
    description: '생기를 불어주는 블러셔',
    price: 16000,
    reviews: 534,
    image: image3,
    liked: false,
    rating: randomRating(),
  },
  {
    id: 4,
    name: '무향 핸드크림',
    description: '향이 없고 성분은 좋은 크림',
    price: 11000,
    reviews: 492,
    image: image4,
    liked: false,
    rating: randomRating(),
  },
])
</script>

<template>
  <section class="best">
    <p><strong>BEST SELLER</strong></p>
    <div class="heading">
      <h2>지금 가장 사랑받는 제품</h2>
      <a href="#" class="more">
        전체보기
        <Icon icon="lucide:arrow-right" aria-hidden="true" />
      </a>
    </div>

    <ul>
      <li v-for="product in products" :key="product.id">
        <div class="thumb">
          <img :src="product.image" :alt="product.name" />
          <button
            type="button"
            class="like"
            :class="{ liked: product.liked }"
            :aria-pressed="product.liked"
            :aria-label="`${product.name} 찜하기`"
            @click="product.liked = !product.liked"
          >
            <Icon icon="lucide:heart" aria-hidden="true" />
          </button>
        </div>
        <h3>{{ product.name }}</h3>
        <p>{{ product.description }}</p>
        <strong>{{ product.price.toLocaleString('ko-KR') }}원</strong>
        <p class="rating">
          <StarRating :rating="product.rating" />
          <strong>{{ product.rating.toFixed(1) }}</strong>
          <span>({{ product.reviews.toLocaleString('ko-KR') }})</span>
        </p>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.best {
  padding: 60px 56px;
}
.heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.more {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  color: #000;
  text-decoration: none;
}
ul {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 36px;
  padding: 0;
  list-style: none;
}
.thumb {
  position: relative;
}
img {
  display: block;
  width: 100%;
}
.like {
  position: absolute;
  top: 8px;
  right: 8px;
  display: flex;
  padding: 4px;
  border: 0;
  background: none;
  color: #000;
  font-size: 26px;
  cursor: pointer;
}
.like.liked {
  color: #ef4444;
}
.like.liked :deep(path) {
  fill: currentColor;
}
.rating {
  display: flex;
  align-items: center;
  gap: 6px;
}
@media (max-width: 900px) {
  .best {
    padding: 40px 16px;
  }
  ul {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }
}
</style>
