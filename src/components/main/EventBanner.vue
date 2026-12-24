<script setup lang="ts">
import eventImage from '@/assets/images/main/event.jpg'
</script>

<template>
  <section class="event" :style="{ backgroundImage: `url(${eventImage})` }">
    <p><strong>SPECIAL EVENT</strong></p>
    <h2>지금 회원가입하고<br />10% 할인 쿠폰을 받아보세요!</h2>
    <p>신규 회원 전용 혜택을 지금 바로 만나보세요.</p>
    <a href="#">회원가입 하기 →</a>
  </section>
</template>

<style scoped lang="scss">
.event {
  min-height: 382px;
  padding: 60px 75px;
  background: #eee2e2 center / cover no-repeat;
}
h2 {
  font-size: 34px;
  letter-spacing: 3px;
}
a {
  display: inline-block;
  padding: 10px 24px;
  border: 1px solid #6d28d9;
  border-radius: 24px;
  color: #6d28d9;
  text-decoration: none;
}
@media (max-width: 900px) {
  .event {
    padding: 32px 24px 220px;
    background-position: center bottom;
    background-size: auto 200px;
  }
  h2 {
    font-size: 24px;
  }
}
</style>
