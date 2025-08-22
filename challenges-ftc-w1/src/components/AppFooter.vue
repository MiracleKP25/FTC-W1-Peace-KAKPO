<template>
  <footer style="background: #0B0121;" class="border-t border-slate-800 pt-16 pb-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
        <!-- Company -->
        <div>
          <div class="flex items-center space-x-2 mb-4">
            <img src="../assets/NavbarBrand.jpg" alt="Futuristic" class="w-8 h-8 rounded-lg" />
            
          </div>
          <p class="text-slate-400 mb-4">
            Modern analytics for the modern world. Build powerful dashboards and make data-driven decisions.
          </p>
          <div class="flex space-x-4">
            <a href="#" class="text-slate-400 hover:text-white transition-colors">
              <Twitter class="w-5 h-5" />
            </a>
            <a href="#" class="text-slate-400 hover:text-white transition-colors">
              <Github class="w-5 h-5" />
            </a>
            <a href="#" class="text-slate-400 hover:text-white transition-colors">
              <Linkedin class="w-5 h-5" />
            </a>
            <a href="#" class="text-slate-400 hover:text-white transition-colors">
              <Mail class="w-5 h-5" />
            </a>
          </div>
        </div>

        <!-- Product -->
        <div>
          <h3 class="text-white font-semibold mb-4">Product</h3>
          <ul class="space-y-3">
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Analytics</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Dashboard</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Insights</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Reports</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">API</a></li>
          </ul>
        </div>

        <!-- Company -->
        <div>
          <h3 class="text-white font-semibold mb-4">Company</h3>
          <ul class="space-y-3">
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">About</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Careers</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Press</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Partners</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Contact</a></li>
          </ul>
        </div>

        <!-- Support -->
        <div>
          <h3 class="text-white font-semibold mb-4">Support</h3>
          <ul class="space-y-3">
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Help Center</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Documentation</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Tutorials</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Community</a></li>
            <li><a href="#" class="text-slate-400 hover:text-white transition-colors text-sm">Status</a></li>
          </ul>
        </div>
      </div>

      <div class="border-t border-slate-800 pt-8 flex flex-col md:flex-row items-center justify-between">
        <p class="text-slate-400 text-sm mb-4 md:mb-0">
          © 2024 Futuristic Analytics. All rights reserved.
        </p>
        <div class="flex space-x-6 text-sm">
          <a href="#" class="text-slate-400 hover:text-white transition-colors">Privacy Policy</a>
          <a href="#" class="text-slate-400 hover:text-white transition-colors">Terms of Service</a>
          <a href="#" class="text-slate-400 hover:text-white transition-colors">Cookies</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { Twitter, Github, Linkedin, Mail } from 'lucide-vue-next'
</script>