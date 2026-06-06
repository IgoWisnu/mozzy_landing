<template>
  <footer id="footer" class="bg-gray-50 border-t border-gray-200 pt-16 pb-8">
    <div class="container mx-auto px-6 lg:px-12 max-w-7xl">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
        <!-- Brand -->
        <div class="col-span-1 md:col-span-1">
          <div class="text-2xl font-bold text-primary-dark mb-4">Mozzy POS</div>
          <p class="text-gray-500 text-sm mb-6">
            Elevating small businesses with faster, easier, and smarter point-of-sale solutions.
          </p>
          <div class="flex gap-4">
            <a href="#" class="text-gray-400 hover:text-primary transition-colors"><TwitterIcon class="w-5 h-5"/></a>
            <a href="#" class="text-gray-400 hover:text-primary transition-colors"><FacebookIcon class="w-5 h-5"/></a>
            <a href="#" class="text-gray-400 hover:text-primary transition-colors"><InstagramIcon class="w-5 h-5"/></a>
            <a href="#" class="text-gray-400 hover:text-primary transition-colors"><LinkedinIcon class="w-5 h-5"/></a>
          </div>
        </div>

        <!-- Quick Links -->
        <div>
          <h4 class="font-semibold text-gray-900 mb-4">Quick Links</h4>
          <ul class="space-y-3 text-sm text-gray-500">
            <li><NuxtLink to="/#about" class="hover:text-primary transition-colors">About Us</NuxtLink></li>
            <li><NuxtLink to="/features" class="hover:text-primary transition-colors">Features</NuxtLink></li>
            <li><NuxtLink to="/pricing" class="hover:text-primary transition-colors">Pricing</NuxtLink></li>
            <li><NuxtLink to="#" class="hover:text-primary transition-colors">Blog</NuxtLink></li>
          </ul>
        </div>

        <!-- Support -->
        <div>
          <h4 class="font-semibold text-gray-900 mb-4">Support</h4>
          <ul class="space-y-3 text-sm text-gray-500">
            <li><a href="#" class="hover:text-primary transition-colors">Help Center</a></li>
            <li><a href="#" class="hover:text-primary transition-colors">Contact</a></li>
            <li><a href="#" class="hover:text-primary transition-colors">System Status</a></li>
          </ul>
        </div>

        <!-- Legal -->
        <div>
          <h4 class="font-semibold text-gray-900 mb-4">Legal</h4>
          <ul class="space-y-3 text-sm text-gray-500">
            <li><a href="#" class="hover:text-primary transition-colors">Terms & Conditions</a></li>
            <li><a href="#" class="hover:text-primary transition-colors">Privacy Policy</a></li>
            <li><a href="#" class="hover:text-primary transition-colors">Cookie Policy</a></li>
          </ul>
        </div>
      </div>

      <div class="border-t border-gray-200 pt-8 flex flex-col md:flex-row justify-between items-center text-sm text-gray-400">
        <p>&copy; {{ new Date().getFullYear() }} Mozzy POS. All rights reserved.</p>
        <p class="mt-4 md:mt-0">Designed for growing businesses.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { Twitter as TwitterIcon, Facebook as FacebookIcon, Instagram as InstagramIcon, Linkedin as LinkedinIcon } from 'lucide-vue-next'
</script>
