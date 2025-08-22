<template>
  <div class="min-h-screen bg-slate-900">
    <AppHeader />
    <HeroSection />
    <PartnersSection />
    <FeaturesSection />
    <AppFooter />
  </div>
</template>

<script setup lang="ts">
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import PartnersSection from './components/PartnersSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import AppFooter from './components/AppFooter.vue'
</script>