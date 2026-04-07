<template>
  <section class="py-24 bg-gray-50 overflow-hidden" ref="sectionRef">
    <div class="container mx-auto px-6 lg:px-12 max-w-6xl">
      <div class="text-center mb-16">
        <h2 class="text-4xl font-bold mb-4">Why Choose Mozzy?</h2>
        <p class="text-gray-600 max-w-2xl mx-auto text-lg">Designed to eliminate friction, so you can focus on growing your business while we handle the rest.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div v-for="(usp, index) in usps" :key="index" 
             class="usp-card bg-white p-8 rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2 opacity-0">
          <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-primary-light to-primary flex items-center justify-center mb-6 shadow-lg shadow-primary/30">
            <component :is="usp.icon" class="w-8 h-8 text-white" />
          </div>
          <h3 class="text-xl font-bold mb-3 text-gray-900">{{ usp.title }}</h3>
          <p class="text-gray-600 leading-relaxed">{{ usp.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { Store, Infinity as InfinityIcon, Wrench, LifeBuoy } from 'lucide-vue-next'
import { useIntersectionObserver } from '@vueuse/core'

const sectionRef = ref(null)

const usps = [
  {
    title: 'Comprehensive POS Features',
    description: 'Everything needed for checkout, inventory, and customer management.',
    icon: Store
  },
  {
    title: 'Unlimited Transactions',
    description: 'No monthly transaction quotas or limits. Scale without restrictions.',
    icon: InfinityIcon
  },
  {
    title: 'Free Setup',
    description: 'Zero installation fees with complimentary onboarding guidance.',
    icon: Wrench
  },
  {
    title: '24/7 Support',
    description: 'A dedicated support team available around the clock to assist you.',
    icon: LifeBuoy
  }
]

onMounted(async () => {
  if (process.client) {
    const gsap = (await import('gsap')).default

    useIntersectionObserver(
      sectionRef,
      ([{ isIntersecting }]) => {
        if (isIntersecting) {
          gsap.to('.usp-card', {
            y: 0,
            opacity: 1,
            duration: 0.8,
            stagger: 0.15,
            ease: "power3.out",
            overwrite: "auto"
          })
        }
      },
      { threshold: 0.1 }
    )
    
    // Initial state for GSAP
    gsap.set('.usp-card', { y: 50, opacity: 0 })
  }
})
</script>
