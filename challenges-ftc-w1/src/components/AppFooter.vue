<template>
  <footer style="background: #0B0121;" class="pt-16 pb-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">

        <!-- Contact -->
        <div>
          <h3 class="text-white font-semibold mb-4 font-montserrat">Contact</h3>
          <ul class="space-y-3 text-slate-400 text-sm">
            <li>Work inquires: <a href="mailto:work@vaultflow.com" class="hover:text-white">work@vaultflow.com</a></li>
            <li>PR and speaking: <a href="mailto:press@vaultflow.com" class="hover:text-white">press@vaultflow.com</a></li>
            <li>New business: <a href="mailto:newbusiness@vaultflow.com" class="hover:text-white">newbusiness@vaultflow.com</a></li>
          </ul>
        </div>

        <!-- Careers -->
        <div>
          <h3 class="text-white font-semibold mb-4">Careers</h3>
          <p class="text-slate-400 text-sm">
            <a href="mailto:careers@vaultflow.com" class="hover:text-white">careers@vaultflow.com</a>
          </p>
        </div>

        <!-- Address -->
        <div>
          <h3 class="text-white font-semibold mb-4">Address</h3>
          <p class="text-slate-400 text-sm">
            398 11th Street, Floor 2 <br />
            San Francisco, CA 94103
          </p>
        </div>

        <!-- Social -->
        <div>
          <h3 class="text-white font-semibold mb-4">Social</h3>
          <ul class="space-y-2 text-slate-400 text-sm">
            <li><a href="#" class="hover:text-white">Twitter</a></li>
            <li><a href="#" class="hover:text-white">Instagram</a></li>
            <li><a href="#" class="hover:text-white">Tik Tok</a></li>
          </ul>
        </div>
      </div>

      <!-- Bottom -->
      <div class=" pt-8 flex flex-col md:flex-row items-center justify-between">
        <p class="text-slate-400 text-sm mb-4 md:mb-0">
          © 2023 Vaultflow. All Rights Reserved.
        </p>
        <div class="flex items-center space-x-2">
          <img src="../assets/images/NavbarBrand.png" alt="Vaultflow logo" class="h-5" />
        </div>
      </div>
    </div>
  </footer>
</template>


<script setup lang="ts">
import { Twitter, Github, Linkedin, Mail } from 'lucide-vue-next'
</script>