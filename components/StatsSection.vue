<template>
  <section class="py-16 bg-white" ref="sectionRef">
    <div class="container mx-auto px-6 lg:px-12 max-w-5xl">
      <div 
        class="grid grid-cols-1 md:grid-cols-2 gap-8 divide-y md:divide-y-0 md:divide-x divide-gray-200 transition-all duration-1000 transform"
        :class="isVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10'"
      >
        <!-- Metric 1 -->
        <div class="text-center p-8">
          <div class="text-5xl font-bold text-primary mb-2 flex justify-center items-baseline">
            <ClientOnly>
              <CountUp 
                v-if="isVisible"
                :end-val="100" 
                :duration="2.5"
              />
              <span v-else>0</span>
            </ClientOnly>
            <span class="text-3xl ml-1">+</span>
          </div>
          <p class="text-xl text-gray-600 font-medium">Active Users</p>
        </div>

        <!-- Metric 2 -->
        <div class="text-center p-8">
          <div class="text-5xl font-bold text-primary mb-2 flex justify-center items-baseline">
            <ClientOnly>
              <CountUp 
                v-if="isVisible"
                :end-val="500" 
                :duration="3"
                separator=","
              />
              <span v-else>0</span>
            </ClientOnly>
            <span class="text-3xl ml-1">+</span>
          </div>
          <p class="text-xl text-gray-600 font-medium">Transactions Processed</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'
import CountUp from 'vue-countup-v3'

const sectionRef = ref(null)
const isVisible = ref(false)

useIntersectionObserver(
  sectionRef,
  ([{ isIntersecting }]) => {
    if (isIntersecting) {
      isVisible.value = true
    }
  },
  { threshold: 0.3 }
)
</script>
