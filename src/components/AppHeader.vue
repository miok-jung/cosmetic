<script setup lang="ts">
const menus: string[] = ['Shop', 'Best', 'New', 'Brand', 'About']
</script>

<template>
  <header class="header">
    <a href="/" class="logo">LUMORA</a>
    <nav>
      <a v-for="menu in menus" :key="menu" href="#">{{ menu }}</a>
    </nav>
    <div class="actions">
      <button type="button">검색</button>
      <button type="button">로그인</button>
      <button type="button">장바구니</button>
    </div>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 24px 56px;
}
a {
  color: #000;
  text-decoration: none;
}
.logo {
  font-size: 40px;
  font-weight: 800;
}
nav {
  display: flex;
  gap: clamp(16px, 4vw, 60px);
}
.actions {
  display: flex;
  gap: 12px;
}
button {
  border: 0;
  background: none;
  cursor: pointer;
}
@media (max-width: 768px) {
  .header {
    padding: 16px;
  }
  .logo {
    font-size: 28px;
  }
}
</style>
