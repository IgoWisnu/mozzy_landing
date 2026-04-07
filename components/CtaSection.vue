<template>
  <section id="cta" class="py-24 bg-primary text-white relative overflow-hidden">
    <!-- Decorative elements -->
    <div class="absolute top-0 left-0 w-full h-full overflow-hidden z-0">
      <div class="absolute top-[-20%] left-[-10%] w-[50%] h-[150%] bg-white/5 rotate-12 transform origin-top-left"></div>
      <div class="absolute bottom-[-20%] right-[-10%] w-[50%] h-[150%] bg-primary-dark/20 -rotate-12 transform origin-bottom-right"></div>
    </div>

    <div class="container mx-auto px-6 lg:px-12 max-w-4xl text-center relative z-10">
      <h2 class="text-4xl md:text-5xl font-bold mb-8 leading-tight">
        Ready to Take Your Business <br class="hidden md:block"/> to the Next Level?
      </h2>
      
      <div class="bg-white/10 backdrop-blur-md rounded-2xl p-8 md:p-12 border border-white/20 shadow-2xl max-w-2xl mx-auto">
        <div class="mb-6 flex flex-col md:flex-row items-center justify-center gap-4">
          <span class="text-3xl font-bold line-through text-white/60">Rp 199,000</span>
          <span class="text-4xl font-extrabold text-accent">Free Trial</span>
        </div>
        
        <p class="text-lg text-white mb-8">
          Offer expires in: 
          <span class="font-mono font-bold bg-black/30 px-3 py-1 rounded text-accent ml-2">
            {{ formattedTime }}
          </span>
        </p>

        <button class="w-full sm:w-auto bg-accent hover:bg-accent-dark text-gray-900 text-xl px-10 py-5 rounded-full font-bold transition-all shadow-[0_0_20px_rgba(234,179,8,0.4)] hover:shadow-[0_0_30px_rgba(234,179,8,0.6)] transform hover:-translate-y-1">
          Claim My Free Trial
        </button>
        <p class="text-sm text-white/70 mt-4">No credit card required.</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const timeLeft = ref(10 * 60) // 10 minutes in seconds
let timer = null

const formattedTime = computed(() => {
  const minutes = Math.floor(timeLeft.value / 60)
  const seconds = timeLeft.value % 60
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
})

onMounted(() => {
  timer = setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--
    } else {
      clearInterval(timer)
    }
  }, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>
