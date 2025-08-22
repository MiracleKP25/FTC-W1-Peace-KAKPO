<template>
  <section class="bg-[#0B0121] py-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-[1440px] h-[210.27px] pt-[60px] pr-[20px] pb-[60px] pl-[20px] gap-[40px] opacity-100 rotate-0
">
      <div class="text-center mb-12">
        <p class="text-slate-400">Trusted by teams at over 1,000 of the world’s leading organizations</p>
      </div>
      
      <div class="flex flex-wrap items-center justify-center gap-8 md:gap-12 opacity-50">
        <!-- Affichage des images -->
        <div
          v-for="(partner, index) in partners"
          :key="index"
          class="flex items-center justify-center"
        >
          <img
            :src="partner.urlImage"
            :alt="partner.alt"
            class="h-7 w-auto object-contain hover:opacity-80 transition"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const partners = [
  { urlImage: new URL("../assets/images/logodell.png", import.meta.url).href, alt: "Dell logo" },
  { urlImage: new URL("../assets/images/logozendesk.png", import.meta.url).href, alt: "Zendesk logo" },
  { urlImage: new URL("../assets/images/logorakuten.png", import.meta.url).href, alt: "Rakuten logo" },
  { urlImage: new URL("../assets/images/logopacific.png", import.meta.url).href, alt: "Pacific Funds logo" },
  { urlImage: new URL("../assets/images/logoncr.png", import.meta.url).href, alt: "NCR logo" },
  { urlImage: new URL("../assets/images/logolottice.png", import.meta.url).href, alt: "Lottice logo" },
]
</script>