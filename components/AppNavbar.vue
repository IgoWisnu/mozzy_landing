<template>
  <nav class="fixed top-0 left-0 w-full z-50 transition-all duration-300" :class="{ 'glass-effect py-4 border-b border-gray-100': scrolled, 'bg-transparent py-6': !scrolled }">
    <div class="container mx-auto px-6 lg:px-12 flex justify-between items-center max-w-7xl">
      <!-- Logo -->
      <NuxtLink to="/" class="flex items-center gap-2">
        <NuxtImg src="/images/mozzy.png" alt="Mozzy POS" class="w-12 h-12" />
        <div class="text-2xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-primary to-accent-dark">Mozzy POS</div>
      </NuxtLink>

      <!-- Desktop Links -->
      <div class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-700">
        <a href="#features" class="hover:text-primary transition-colors">Features</a>
        <a href="#about" class="hover:text-primary transition-colors">About</a>
        <a href="#cta" class="hover:text-primary transition-colors">Pricing</a>
        <a href="#footer" class="hover:text-primary transition-colors">Contact</a>
      </div>

      <!-- CTA -->
      <div class="hidden md:block">
        <a href="#cta" class="bg-primary hover:bg-primary-light text-white px-6 py-2.5 rounded-full font-medium transition-all shadow-md hover:shadow-lg transform hover:-translate-y-0.5 inline-block">
          Get Started
        </a>
      </div>
      
      <!-- Mobile menu toggle (simplified) -->
      <button class="md:hidden text-primary p-2">
        <MenuIcon class="w-6 h-6" />
      </button>
    </div>
  </nav>
</template>

<script setup>
import { computed } from 'vue'
import { Menu as MenuIcon } from 'lucide-vue-next'
import { useWindowScroll } from '@vueuse/core'

const { y } = useWindowScroll()
const scrolled = computed(() => y.value > 20)
</script>
