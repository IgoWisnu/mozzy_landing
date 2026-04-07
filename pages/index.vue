<template>
  <div class="min-h-screen font-sans selection:bg-primary/30 selection:text-primary-dark">
    <AppNavbar />
    <main>
      <HeroSection />
      <StatsSection />
      <UspSection />
      <FeaturesSection />
      <AboutSection />
      <CtaSection />
    </main>
    <AppFooter />
  </div>
</template>

<script setup>
// All components are automatically imported by Nuxt component auto-discovery
useHead({
  title: 'Mozzy POS - Effortless Point of Sale',
  meta: [
    { name: 'description', content: 'Manage transactions, track inventory, and grow your business from a single screen. Mozzy makes everything effortless.' }
  ]
})
</script>
