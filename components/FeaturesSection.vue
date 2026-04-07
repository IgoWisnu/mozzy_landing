<template>
  <section id="features" class="py-24 bg-white" ref="sectionRef">
    <div class="container mx-auto px-6 lg:px-12 max-w-6xl">
      <div class="flex flex-col lg:flex-row items-end justify-between mb-16 px-4">
        <div class="max-w-2xl">
          <h2 class="text-4xl font-bold mb-4">Powerful Features</h2>
          <p class="text-gray-600 text-lg">A suite of tools designed to streamline your daily operations and provide actionable insights.</p>
        </div>
      </div>

      <!-- Feature Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div v-for="(feature, index) in features" :key="index"
             class="group relative overflow-hidden rounded-2xl bg-gray-50 border border-gray-100 p-8 transition-all hover:bg-white hover:shadow-xl hover:border-gray-200 feature-card opacity-0">
          <!-- Background decoration -->
          <div class="absolute top-0 right-0 w-32 h-32 bg-primary/5 rounded-bl-full transition-transform transform group-hover:scale-150"></div>
          
          <div class="relative z-10 flex items-start gap-6">
            <div class="p-4 bg-white rounded-xl shadow-sm group-hover:shadow-md transition-shadow text-primary">
              <component :is="feature.icon" class="w-7 h-7" />
            </div>
            <div>
              <h3 class="text-xl font-bold mb-2 group-hover:text-primary transition-colors">{{ feature.title }}</h3>
              <p class="text-gray-500 group-hover:text-gray-700 transition-colors">{{ feature.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { PackageSearch, LineChart, Map, Users } from 'lucide-vue-next'
import { useIntersectionObserver } from '@vueuse/core'

const sectionRef = ref(null)

const features = [
  {
    title: 'Real-time Inventory',
    description: 'Track stock levels intuitively. Set low-stock alerts and manage variants with ease.',
    icon: PackageSearch
  },
  {
    title: 'Sales Reports & Analytics',
    description: 'Comprehensive business insights. Visualize sales trends to make data-driven decisions.',
    icon: LineChart
  },
  {
    title: 'Multi-Branch Management',
    description: 'Control all your stores from one dashboard. Compare branch performance easily.',
    icon: Map
  },
  {
    title: 'Staff Management',
    description: 'Track employee shifts, calculate commissions, and set role-based access permissions.',
    icon: Users
  }
]

onMounted(async () => {
  if (process.client) {
    const gsap = (await import('gsap')).default

    useIntersectionObserver(
      sectionRef,
      ([{ isIntersecting }]) => {
        if (isIntersecting) {
          gsap.to('.feature-card', {
            y: 0,
            opacity: 1,
            duration: 0.8,
            stagger: 0.1,
            ease: "power2.out",
            overwrite: "auto"
          })
        }
      },
      { threshold: 0.1 }
    )
    
    gsap.set('.feature-card', { y: 40, opacity: 0 })
  }
})
</script>
