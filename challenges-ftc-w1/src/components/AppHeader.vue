<template>
  <header class="relative z-50 bg-[#0B0121] border-b border-slate-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Logo -->
        <div class="flex items-center space-x-2">
          <div class="w-[138px] h-[22px]  rounded-lg flex items-center justify-center">
            <img src="../assets/images/NavbarBrand.png" alt="logo">
          </div>
        </div>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8">
          <a href="#" class="text-[#ECECEC] text-base font-normal hover:text-white transition-colors font-sans">Features</a>
          <a href="#" class="text-[#ECECEC] text-base font-normal hover:text-white transition-colors font-sans">Pricing</a>
          <a href="#" class="text-[#ECECEC] text-base font-normal hover:text-white transition-colors font-sans">About</a>
          <a href="#" class="text-[#ECECEC] text-base font-normal hover:text-white transition-colors font-sans">Contact</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden md:flex items-center space-x-4">
          <button class="bg-[#ECECEC] text-[#0B081C] px-5 py-2 font-normal border-1 border-[#ECECEC] text-base rounded-[50px] hover:from-purple-600 hover:to-pink-600 transition-all flex items-center space-x-2">
            Download the app
          </button>
          <button class=" text-[#ECECEC] px-5 py-2 font-normal border-1 border-[#ECECEC] text-base rounded-[50px] hover:from-purple-600 hover:to-pink-600 transition-all flex items-center space-x-2">
            Talk to an expert
          </button>
        </div>

        <!-- Mobile menu button -->
        <button
          class="md:hidden text-slate-300 hover:text-white"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <X v-if="mobileMenuOpen" class="w-6 h-6" />
          <Menu v-else class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Navigation -->
      <div v-if="mobileMenuOpen" class="md:hidden py-4 border-t border-slate-800 h-[750px] flex flex-col">
        <nav class="flex flex-col flex-1 space-y-4">
          <a href="#" class="text-slate-300 hover:text-white transition-colors">Features</a>
          <a href="#" class="text-slate-300 hover:text-white transition-colors">Pricing</a>
          <a href="#" class="text-slate-300 hover:text-white transition-colors">About</a>

          <!-- Bouton en bas -->
          <div class="mt-auto flex flex-col space-y-3  pt-4">
            <button class="text-[#ECECEC] px-5 py-2 text-center font-normal border border-[#ECECEC] text-base rounded-[50px] hover:from-purple-600 transition-all">
              Talk to an expert
            </button>
          </div>
        </nav>
      </div>

    </div>
  </header>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Menu, X, ArrowRight } from 'lucide-vue-next'

const mobileMenuOpen = ref(false)
</script>