<template>
  <section class="relative min-h-screen flex items-center justify-center pt-24 pb-16 overflow-hidden">
    <!-- Background accents -->
    <div class="absolute inset-0 bg-[var(--color-bg-light)] z-0">
      <div class="absolute top-[-10%] right-[-5%] w-[500px] h-[500px] rounded-full bg-primary/10 blur-[100px]"></div>
      <div class="absolute bottom-[-10%] left-[-10%] w-[600px] h-[600px] rounded-full bg-accent/10 blur-[120px]"></div>
    </div>

    <div class="container mx-auto px-6 lg:px-12 relative z-10 max-w-5xl text-center">
      <!-- Dynamic Heading -->
      <h1 class="text-5xl md:text-6xl lg:text-7xl font-bold leading-tight mb-6 text-gray-900 tracking-tight">
        Elevate Your Business with a <br class="hidden md:block" />
        <span class="text-transparent bg-clip-text bg-gradient-to-r from-primary to-primary-light inline-block min-w-[280px] text-left" ref="rotatingTextRef"></span> POS.
      </h1>

      <!-- Typewriter Subtitle -->
      <p class="text-lg md:text-xl text-gray-600 mb-10 max-w-3xl mx-auto h-[60px] md:h-auto" ref="typewriterRef"></p>

      <!-- CTA Buttons -->
      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 opacity-0 animate-[slideUp_0.8s_ease-out_1.5s_forwards]">
        <a href="#cta" class="bg-primary hover:bg-primary-dark text-white text-lg px-8 py-4 rounded-full font-medium transition-all shadow-lg hover:shadow-xl transform hover:-translate-y-1 w-full sm:w-auto">
          Get Started
        </a>
        <a href="#features" class="bg-white text-gray-700 hover:bg-gray-50 border border-gray-200 text-lg px-8 py-4 rounded-full font-medium transition-all shadow-sm hover:shadow-md w-full sm:w-auto">
          Learn More
        </a>
      </div>
      
      <!-- Dashboard Mockup (Visual placeholder) -->
      <div class="mt-16 md:mt-24 opacity-0 animate-[slideUp_1s_ease-out_2s_forwards]">
        <div class="relative mx-auto max-w-4xl rounded-xl glass-effect p-2 md:p-4 rotate-1 hover:rotate-0 transition-transform duration-500 shadow-2xl">
          <div class="bg-white rounded-lg shadow-inner overflow-hidden aspect-[16/9] relative flex items-center justify-center">
            <!-- Simulated UI -->
            <div class="absolute top-0 w-full h-8 bg-gray-100 flex items-center px-4 border-b">
              <div class="flex gap-1.5 hover:gap-2 transition-all">
                <div class="w-2.5 h-2.5 rounded-full bg-red-400"></div>
                <div class="w-2.5 h-2.5 rounded-full bg-yellow-400"></div>
                <div class="w-2.5 h-2.5 rounded-full bg-green-400"></div>
              </div>
            </div>
            <!-- <div class="text-center mt-8">
              <h3 class="text-2xl font-semibold text-gray-300 mb-2">Mozzy POS Dashboard</h3>
              <p class="text-gray-400">Beautiful interactions start here.</p>
            </div> -->
            <div class="mt-10">
              <NuxtImg src="/images/mockup1.png" alt="Mozzy POS" class="w-full h-full" />
            </div>
            <!-- <div class="absolute bottom-10 left-10 w-32 h-16 bg-primary/20 rounded-md animate-pulse"></div> -->
            <!-- <div class="absolute bottom-10 left-48 w-48 h-32 bg-accent/20 rounded-md animate-pulse" style="animation-delay: 500ms"></div> -->
            <!-- <div class="absolute top-20 right-10 w-64 h-48 bg-gray-100 rounded-md"></div> -->
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue'

const rotatingTextRef = ref(null)
const typewriterRef = ref(null)

onMounted(async () => {
  // Only import TypeIt on client side to avoid SSR issues
  if (process.client) {
    const TypeIt = (await import('typeit')).default

    // For the rotating words
    new TypeIt(rotatingTextRef.value, {
      speed: 100,
      deleteSpeed: 50,
      waitUntilVisible: true,
      loop: true,
      cursor: false,
    })
      .type("Faster", { delay: 2000 })
      .delete()
      .type("Easier", { delay: 2000 })
      .delete()
      .type("Smarter", { delay: 2000 })
      .delete()
      .type("More Profitable", { delay: 2000 })
      .delete()
      .go()

    // For the subtitle
    new TypeIt(typewriterRef.value, {
      speed: 30,
      waitUntilVisible: true,
      cursor: true,
      startDelay: 500,
    })
      .type("Manage transactions, track inventory, and grow your business from a single screen. ")
      .pause(500)
      .type("<strong class='text-primary'>Mozzy makes everything effortless.</strong>")
      .go()
  }
})
</script>
