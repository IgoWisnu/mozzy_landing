<template>
  <div class="min-h-screen bg-gradient-to-b from-gray-900 via-primary-dark to-gray-900 text-white font-sans selection:bg-accent/30 selection:text-white overflow-x-hidden">
    <AppNavbar />

    <!-- Hero Section -->
    <header class="relative pt-48 pb-32 overflow-hidden">
      <!-- Decorative Blobs -->
      <div class="absolute top-0 left-1/4 w-96 h-96 bg-primary/30 rounded-full blur-[100px] pointer-events-none"></div>
      <div class="absolute bottom-0 right-1/4 w-[30rem] h-[30rem] bg-accent/20 rounded-full blur-[120px] pointer-events-none"></div>
      
      <div class="container mx-auto px-6 lg:px-12 max-w-5xl relative z-10 text-center">
        <h1 class="text-5xl md:text-6xl lg:text-7xl font-extrabold tracking-tight mb-8">
          Empowering <span class="text-transparent bg-clip-text bg-gradient-to-r from-accent to-accent-light">Small Businesses</span>
        </h1>
        <p class="text-xl md:text-2xl text-gray-300 max-w-3xl mx-auto leading-relaxed font-light">
          We believe that every small business deserves the same powerful tools as the big guys, without the complexity or the hefty price tag.
        </p>
      </div>
    </header>

    <!-- Our Story Section -->
    <section class="py-24 relative">
      <div class="container mx-auto px-6 lg:px-12 max-w-6xl relative z-10">
        <div class="flex flex-col lg:flex-row items-center gap-16">
          <div class="w-full lg:w-1/2 relative">
            <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl relative z-10 border border-white/10 group">
              <img src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?auto=format&fit=crop&q=80&w=800" alt="Founders" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105" />
              <div class="absolute inset-0 bg-gradient-to-t from-gray-900/80 to-transparent"></div>
            </div>
            <div class="absolute -bottom-10 -right-10 w-64 h-64 bg-primary/40 rounded-full blur-3xl -z-10"></div>
          </div>
          
          <div class="w-full lg:w-1/2 space-y-8">
            <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white/5 border border-white/10 text-accent text-sm font-semibold tracking-wider uppercase">
              <span class="w-2 h-2 rounded-full bg-accent animate-pulse"></span>
              Our Story
            </div>
            <h2 class="text-4xl md:text-5xl font-bold leading-tight">Born from frustration, built for simplicity.</h2>
            <div class="w-20 h-1 bg-gradient-to-r from-accent to-transparent rounded-full"></div>
            <p class="text-lg text-gray-300 leading-relaxed">
              Mozzy started with a simple observation: small business owners were struggling. Built by an ex-big company employee, we saw firsthand how clunky, complicated, and expensive traditional POS systems were.
            </p>
            <p class="text-lg text-gray-400 leading-relaxed">
              We decided to build a platform that strips away the unnecessary interfaces. Our goal? To offer a tool that is delightfully easy to use, highly affordable, and capable of streamlining everything. Let Mozzy handle the complexity so you can focus on what matters most.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us Section -->
    <section class="py-24 relative overflow-hidden bg-white/5 border-y border-white/5">
      <!-- Background pattern -->
      <div class="absolute inset-0 opacity-[0.03]" style="background-image: radial-gradient(#fff 1px, transparent 1px); background-size: 32px 32px;"></div>
      
      <div class="container mx-auto px-6 lg:px-12 max-w-6xl relative z-10">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">Why Choose Us?</h2>
          <p class="text-xl text-gray-400 max-w-2xl mx-auto">We're not just another POS system. We're your partner in growth.</p>
        </div>
        
        <div class="grid md:grid-cols-3 gap-8">
          <!-- Card 1 -->
          <div class="bg-gray-800/50 backdrop-blur-sm border border-white/10 p-8 rounded-3xl hover:-translate-y-2 transition-all duration-300 hover:shadow-[0_0_30px_rgba(var(--color-primary),0.3)] group">
            <div class="w-14 h-14 bg-primary/20 rounded-2xl flex items-center justify-center mb-6 text-primary-light group-hover:bg-primary group-hover:text-white transition-colors">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold mb-4 text-white">Lightning Fast</h3>
            <p class="text-gray-400 leading-relaxed">Experience zero lag during peak hours. Our system is optimized to keep your checkout line moving quickly.</p>
          </div>
          
          <!-- Card 2 -->
          <div class="bg-gray-800/50 backdrop-blur-sm border border-white/10 p-8 rounded-3xl hover:-translate-y-2 transition-all duration-300 hover:shadow-[0_0_30px_rgba(var(--color-accent),0.3)] group">
            <div class="w-14 h-14 bg-accent/20 rounded-2xl flex items-center justify-center mb-6 text-accent group-hover:bg-accent group-hover:text-gray-900 transition-colors">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold mb-4 text-white">Bank-Grade Security</h3>
            <p class="text-gray-400 leading-relaxed">Your data is encrypted and securely backed up to the cloud. Never worry about losing your transaction history.</p>
          </div>
          
          <!-- Card 3 -->
          <div class="bg-gray-800/50 backdrop-blur-sm border border-white/10 p-8 rounded-3xl hover:-translate-y-2 transition-all duration-300 hover:shadow-[0_0_30px_rgba(var(--color-primary),0.3)] group">
            <div class="w-14 h-14 bg-primary/20 rounded-2xl flex items-center justify-center mb-6 text-primary-light group-hover:bg-primary group-hover:text-white transition-colors">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <h3 class="text-xl font-bold mb-4 text-white">Highly Affordable</h3>
            <p class="text-gray-400 leading-relaxed">Enterprise-level features at a fraction of the cost. Simple, transparent pricing with no hidden fees.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Call to Action -->
    <section class="py-24 relative text-center">
      <div class="container mx-auto px-6 max-w-4xl">
        <h2 class="text-3xl md:text-5xl font-black mb-8">Ready to transform your business?</h2>
        <NuxtLink to="/#cta" class="inline-block bg-accent text-gray-900 font-bold px-10 py-5 rounded-full shadow-[0_0_20px_rgba(var(--color-accent),0.4)] hover:shadow-[0_0_30px_rgba(var(--color-accent),0.6)] hover:scale-105 transition-all">
          Get Started Today
        </NuxtLink>
      </div>
    </section>

    <AppFooter />
  </div>
</template>

<script setup>
useHead({
  title: 'About Us | Mozzy POS',
  meta: [
    { name: 'description', content: 'Learn more about Mozzy POS, our story, and why we are the best choice for small businesses.' }
  ]
})
</script>
