<template>
  <section id="about" class="py-24 bg-gray-900 text-white relative overflow-hidden">
    <!-- Decorative background -->
    <div class="absolute inset-0 z-0 opacity-20">
      <div class="absolute top-0 right-0 w-1/2 h-full bg-gradient-to-l from-primary/40 to-transparent"></div>
    </div>
    
    <div class="container mx-auto px-6 lg:px-12 max-w-6xl relative z-10">
      <div class="flex flex-col md:flex-row items-center gap-12 lg:gap-24">
        <!-- Visual side -->
        <div class="w-full md:w-5/12 flex justify-center">
          <div class="relative">
            <div class="w-64 h-64 md:w-80 md:h-80 rounded-full bg-gradient-to-tr from-primary to-accent overflow-hidden shadow-2xl p-1 relative z-10">
              <div class="w-full h-full bg-gray-800 rounded-full flex items-center justify-center overflow-hidden">
                <!-- Using an image placeholder as requested by PRD, later replaced with real image -->
                <img src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?auto=format&fit=crop&q=80&w=600&h=600" alt="Founders" class="w-full h-full object-cover opacity-80" />
              </div>
            </div>
            <div class="absolute -bottom-6 -right-6 w-32 h-32 bg-accent rounded-full -z-10 blur-2xl opacity-40"></div>
          </div>
        </div>

        <!-- Text side -->
        <div class="w-full md:w-7/12 text-center md:text-left">
          <h2 class="text-3xl md:text-5xl font-bold mb-6">Our Story</h2>
          <div class="w-20 h-1 bg-accent mb-8 mx-auto md:mx-0"></div>
          <p class="text-lg md:text-xl text-gray-300 leading-relaxed mb-6">
            Building a POS for small businesses from an ex-big company employee who saw many small business owners struggle to manage their day-to-day operations.
          </p>
          <p class="text-lg text-gray-400 leading-relaxed">
            We decided to build a platform that strips away the clunky, complicated interfaces, offering instead a tool that is delightfully easy to use, highly affordable, and capable of streamlining everything. Let Mozzy handle the complexity so you can focus on what matters most.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
