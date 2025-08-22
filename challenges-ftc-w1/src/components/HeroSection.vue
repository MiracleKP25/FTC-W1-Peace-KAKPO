<template>
  <section class="relative min-h-screen bg-slate-900 overflow-hidden" >
    <!-- Background image -->
    <div
        class="absolute bg-center bg-cover inset-0 z-0"
        :style="{ backgroundImage: `url(${bgImage})` }">
    </div>

    <!-- Content -->
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-20 pb-16 text-center">
        <button class="mx-auto text-[#ECECEC] px-5 py-2 my-7.5 font-normal border border-[#ECECEC] text-base rounded-[50px] hover:from-purple-600 hover:to-pink-600 transition-all flex items-center space-x-2">
        We just raised $20M in Series B. Learn more
        </button>

        <h1 class="text-[80px] md:text-6xl lg:text-7xl font-medium text-white mb-6 leading-none">
        Modern analytics<br/>
        <span class="text-[80px] md:text-6xl lg:text-7xl font-medium text-white">
            for the modern world
        </span>
        </h1>

        <p class="text-lg md:text-xl text-slate-300 mb-8 max-w-2xl mx-auto font-normal leading-[160%]">
        Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros elementum tristique.
        </p>
    

        
        <!-- CTA buttons -->
        <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-16">
          <button class="bg-[#ECECEC] text-[#0B081C] px-5 py-2 font-normal border-1 border-[#ECECEC] text-base rounded-[50px] hover:from-purple-600 hover:to-pink-600 transition-all flex items-center space-x-2">
            Download the app
          </button>
          <button class=" text-[#ECECEC] px-5 py-2 font-normal border-1 border-[#ECECEC] text-base rounded-[50px] hover:from-purple-600 hover:to-pink-600 transition-all flex items-center space-x-2">
            Talk to an expert
          </button>
        </div>
    </div>
      
      <!-- Dashboard mockup -->
      <div class="relative max-w-5xl mx-auto shadow-[0px_-2px_40px_0px_#BB9BFF26,0px_-2px_10px_0px_#E9DFFF4D,0px_0.5px_0px_0px_#FFFFFF80_inset]">
        <img src="../assets/images/0f363edb00a593c6b0409bf6415019e6783426c1.png" alt="">
      </div>
    
  </section>
</template>

<script setup lang="ts">
import { ArrowRight, Play } from 'lucide-vue-next'
import bgImage from '../assets/images/fond.jpg'

const metrics = [
  { name: 'Conversion Rate', value: '3.2%' },
  { name: 'Bounce Rate', value: '24.5%' },
  { name: 'Page Views', value: '12.4K' },
  { name: 'Session Duration', value: '4:32' }
]
</script>