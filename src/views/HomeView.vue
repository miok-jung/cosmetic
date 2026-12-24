<script setup lang="ts">
import type { Component } from 'vue'
import AppHeader from '@/components/AppHeader.vue'
import HeroSection from '@/components/main/HeroSection.vue'
import ServiceInfo from '@/components/main/ServiceInfo.vue'
import BestSeller from '@/components/main/BestSeller.vue'
import EventBanner from '@/components/main/EventBanner.vue'
import BrandStory from '@/components/main/BrandStory.vue'

type SectionId = 'hero' | 'service' | 'best' | 'event' | 'brand'

interface HomeSection {
  id: SectionId
  component: Component
  visible: boolean
}

// 순서 변경: 줄 이동 / 숨김: visible: false / 교체: component 변경
const sections: readonly HomeSection[] = [
  { id: 'hero', component: HeroSection, visible: true },
  { id: 'service', component: ServiceInfo, visible: true },
  { id: 'best', component: BestSeller, visible: true },
  { id: 'event', component: EventBanner, visible: true },
  { id: 'brand', component: BrandStory, visible: true },
]
</script>

<template>
  <AppHeader />
  <main>
    <template v-for="section in sections" :key="section.id">
      <component :is="section.component" v-if="section.visible" />
    </template>
  </main>
</template>
