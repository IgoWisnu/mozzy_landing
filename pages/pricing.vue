<template>
  <div class="min-h-screen bg-white font-sans selection:bg-primary/30 selection:text-primary-dark overflow-x-hidden">
    <!-- Navbar -->
    <AppNavbar />

    <!-- Page Header Hero -->
    <header class="relative pt-44 pb-16 bg-gradient-to-br from-primary-dark via-primary to-purple-900 text-white overflow-hidden">
      <!-- Background Decorative Blobs -->
      <div class="absolute -top-40 -right-40 w-96 h-96 bg-accent/20 rounded-full blur-3xl animate-pulse"></div>
      <div class="absolute -bottom-20 -left-20 w-96 h-96 bg-primary-light/30 rounded-full blur-3xl"></div>
      
      <div class="container mx-auto px-6 lg:px-12 max-w-7xl relative z-10 text-center">
        <!-- Breadcrumbs -->
        <nav class="flex justify-center items-center gap-2 text-sm text-purple-200 mb-4 font-medium">
          <NuxtLink to="/" class="hover:text-white transition-colors">Home</NuxtLink>
          <span class="text-purple-300">/</span>
          <span class="text-white">Pricing</span>
        </nav>
        
        <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold tracking-tight mb-6 animate-fade-in">
          Simple, Transparent <span class="bg-clip-text text-transparent bg-gradient-to-r from-accent-light to-accent">Pricing Plans</span>
        </h1>
        <p class="max-w-2xl mx-auto text-lg md:text-xl text-purple-100 font-light">
          Choose a plan that fits your business stage. No setup fees, no contracts, and a 14-day free trial on all plans.
        </p>
      </div>
    </header>

    <!-- Main Pricing Controls and Cards -->
    <main class="container mx-auto px-6 lg:px-12 py-10 max-w-7xl">
      <!-- Billing Toggle Switch -->
      <div class="flex flex-col items-center justify-center gap-4 mb-10">
        <div class="relative bg-slate-100 p-1.5 rounded-full flex items-center shadow-inner border border-slate-200">
          <button 
            @click="billingCycle = 'monthly'"
            class="px-6 py-2.5 rounded-full text-sm font-bold transition-all duration-300"
            :class="billingCycle === 'monthly' ? 'bg-white text-gray-900 shadow-md' : 'text-slate-500 hover:text-slate-800'"
          >
            Bill Monthly
          </button>
          <button 
            @click="billingCycle = 'yearly'"
            class="px-6 py-2.5 rounded-full text-sm font-bold transition-all duration-300 flex items-center gap-2"
            :class="billingCycle === 'yearly' ? 'bg-white text-gray-900 shadow-md' : 'text-slate-500 hover:text-slate-800'"
          >
            Bill Yearly
          </button>
        </div>
        <!-- Savings badge -->
        <div class="bg-emerald-100 text-emerald-800 text-xs font-bold px-3 py-1 rounded-full border border-emerald-200 flex items-center gap-1 shadow-sm">
          <SparklesIcon class="w-3.5 h-3.5 text-emerald-600" />
          Save up to 25% on annual billing
        </div>
      </div>

      <!-- Pricing Cards Grid (2 Cards) -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 lg:gap-12 max-w-4xl mx-auto items-stretch mb-24">
        
        <!-- Plan 1: Starter -->
        <div class="bg-white rounded-3xl border border-slate-200 p-6 md:p-8 shadow-sm flex flex-col justify-between hover:shadow-xl transition-all duration-300 hover:border-slate-300 relative group">
          <div>
            <!-- Header elements -->
            <div class="flex items-center justify-between mb-4">
              <div>
                <h3 class="text-2xl font-bold text-slate-800">Starter Plan</h3>
                <p class="text-xs text-slate-500 mt-1">For single shops and pop-ups</p>
              </div>
              <div class="p-2.5 bg-purple-50 text-primary rounded-xl group-hover:scale-110 transition-transform duration-300">
                <ZapIcon class="w-5 h-5" />
              </div>
            </div>

            <!-- Price pricing -->
            <div class="mb-6">
              <div class="flex items-baseline gap-1.5 text-slate-900">
                <span class="text-base font-bold">Rp</span>
                <span class="text-4xl font-extrabold tracking-tight transition-all duration-500">
                  {{ billingCycle === 'monthly' ? '99,000' : '79,000' }}
                </span>
                <span class="text-slate-500 text-xs">/ month</span>
              </div>
              <p v-if="billingCycle === 'yearly'" class="text-[11px] font-semibold text-emerald-600 mt-0.5">
                Billed annually (Rp 948,000)
              </p>
              <p v-else class="text-[11px] font-medium text-slate-400 mt-0.5">
                Cancel any time
              </p>
            </div>

            <hr class="border-slate-100 mb-6" />

            <!-- Features list -->
            <h4 class="text-xs font-bold text-slate-800 uppercase tracking-wider mb-3">Core Features Included:</h4>
            <ul class="space-y-3 mb-6">
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">1 Register / Device</span>
              </li>
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">Unlimited Transactions & Orders</span>
              </li>
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">Essential Stock & Product Catalog</span>
              </li>
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">Digital Receipts (SMS, WhatsApp, Email)</span>
              </li>
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">Standard Email & Chat Support</span>
              </li>
            </ul>
          </div>

          <NuxtLink 
            to="/#cta" 
            class="w-full text-center py-4 rounded-full font-bold border-2 border-primary text-primary hover:bg-primary hover:text-white transition-all duration-300 hover:shadow-lg shadow-sm block"
          >
            Start 14-Day Free Trial
          </NuxtLink>
        </div>

        <!-- Plan 2: Pro (Featured Plan) -->
        <div class="bg-white rounded-3xl border-2 border-primary p-6 md:p-8 shadow-lg flex flex-col justify-between hover:shadow-2xl transition-all duration-300 relative overflow-hidden group">
          <!-- Recommended Badge -->
          <div class="absolute top-4 right-4 bg-primary text-white text-[10px] font-extrabold uppercase tracking-widest px-2.5 py-0.5 rounded-full shadow-sm">
            Recommended
          </div>

          <div>
            <!-- Header elements -->
            <div class="flex items-center justify-between mb-4">
              <div>
                <h3 class="text-2xl font-bold text-slate-800">Pro Plan</h3>
                <p class="text-xs text-slate-500 mt-1">For growing teams and multi-branches</p>
              </div>
              <div class="p-2.5 bg-purple-100 text-primary rounded-xl group-hover:scale-110 transition-transform duration-300">
                <RocketIcon class="w-5 h-5" />
              </div>
            </div>

            <!-- Price pricing -->
            <div class="mb-6">
              <div class="flex items-baseline gap-1.5 text-slate-900">
                <span class="text-base font-bold">Rp</span>
                <span class="text-4xl font-extrabold tracking-tight transition-all duration-500">
                  {{ billingCycle === 'monthly' ? '199,000' : '149,000' }}
                </span>
                <span class="text-slate-500 text-xs">/ month</span>
              </div>
              <p v-if="billingCycle === 'yearly'" class="text-[11px] font-semibold text-emerald-600 mt-0.5">
                Billed annually (Rp 1,788,000)
              </p>
              <p v-else class="text-[11px] font-medium text-slate-400 mt-0.5">
                Cancel any time
              </p>
            </div>

            <hr class="border-slate-100 mb-6" />

            <!-- Features list -->
            <h4 class="text-xs font-bold text-slate-800 uppercase tracking-wider mb-3">Everything in Starter plus:</h4>
            <ul class="space-y-3 mb-6">
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">Unlimited Registers / Devices</span>
              </li>
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">Multi-branch Central Dashboard</span>
              </li>
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">Real-time Stock Alerts & Low-stock Triggers</span>
              </li>
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-medium">Advanced Profit/COGS & Bookkeeping Reports</span>
              </li>
              <li class="flex items-start gap-3 text-slate-600">
                <CheckIcon class="w-5 h-5 text-emerald-500 mt-0.5 flex-shrink-0" />
                <span class="text-sm font-bold text-slate-800">24/7 Priority Support (Dedicated Manager)</span>
              </li>
            </ul>
          </div>

          <NuxtLink 
            to="/#cta" 
            class="w-full text-center py-4 rounded-full font-bold bg-accent hover:bg-accent-dark text-gray-900 transition-all duration-300 hover:shadow-lg shadow-md block hover:scale-[1.02] active:scale-[0.98]"
          >
            Start 14-Day Free Trial
          </NuxtLink>
        </div>

      </div>

      <!-- FAQ Section -->
      <section class="max-w-4xl mx-auto border-t border-slate-100 pt-12 pb-8">
        <h2 class="text-2xl md:text-3xl font-extrabold text-gray-900 text-center tracking-tight mb-8">
          Frequently Asked Questions
        </h2>

        <!-- FAQ Accordion Layout -->
        <div class="space-y-3">
          <div 
            v-for="(faq, fIdx) in faqs" 
            :key="fIdx"
            class="bg-slate-50 border border-slate-200 rounded-xl overflow-hidden transition-all duration-300"
          >
            <button 
              @click="toggleFaq(fIdx)"
              class="w-full px-5 py-4 flex items-center justify-between text-left font-bold text-slate-800 hover:text-primary transition-colors focus:outline-none"
            >
              <span>{{ faq.question }}</span>
              <ChevronDownIcon 
                class="w-5 h-5 text-slate-400 transition-transform duration-300" 
                :class="{ 'rotate-180 text-primary': activeFaq === fIdx }"
              />
            </button>
            <div 
              v-show="activeFaq === fIdx"
              class="px-6 pb-6 text-slate-600 text-sm md:text-base leading-relaxed border-t border-slate-200/50 pt-4"
            >
              {{ faq.answer }}
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Call to Action Section -->
    <section class="bg-primary py-24 text-white relative overflow-hidden">
      <!-- Background Shapes -->
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[800px] h-[800px] bg-primary/10 rounded-full border border-white/5 pointer-events-none"></div>
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] bg-primary/5 rounded-full border border-accent/10 pointer-events-none"></div>

      <div class="container mx-auto px-6 lg:px-12 max-w-4xl text-center relative z-10">
        <h2 class="text-3xl md:text-4xl lg:text-5xl font-black mb-6 tracking-tight">
          Ready to Elevate Your Business?
        </h2>
        <p class="text-lg md:text-xl text-purple-200 mb-10 max-w-2xl mx-auto font-light leading-relaxed">
          Unlock all features with a 14-day free trial. Setup takes under 5 minutes. No card details required.
        </p>
        
        <div class="flex flex-col sm:flex-row justify-center items-center gap-4">
          <NuxtLink 
            to="/#cta" 
            class="w-full sm:w-auto bg-accent hover:bg-accent-dark text-gray-900 font-bold px-8 py-4 rounded-full shadow-lg shadow-accent/20 transition-all hover:shadow-xl hover:scale-105 active:scale-95"
          >
            Claim My Free Trial
          </NuxtLink>
          <NuxtLink 
            to="/#footer" 
            class="w-full sm:w-auto border border-white/30 hover:border-white hover:bg-white/10 text-white font-semibold px-8 py-4 rounded-full transition-all active:scale-95"
          >
            Contact Sales
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <AppFooter />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { 
  Zap as ZapIcon, 
  Rocket as RocketIcon,
  Check as CheckIcon,
  Sparkles as SparklesIcon,
  ChevronDown as ChevronDownIcon
} from 'lucide-vue-next'

// SEO Head metadata
useHead({
  title: 'Mozzy POS Pricing - Simple Monthly & Annual Plans',
  meta: [
    { name: 'description', content: 'Explore simple, affordable pricing plans for Mozzy POS. Monthly and yearly options with starter and pro registers.' }
  ]
})

const billingCycle = ref('yearly') // Default to yearly billing for recommended value
const activeFaq = ref(0) // Default open first FAQ

const toggleFaq = (index) => {
  if (activeFaq.value === index) {
    activeFaq.value = null
  } else {
    activeFaq.value = index
  }
}

const faqs = [
  {
    question: 'Can I change plans or cancel at any time?',
    answer: 'Absolutely. Mozzy POS is a pay-as-you-go service. You can upgrade, downgrade, or cancel your subscription at any time directly from your dashboard configuration. If you cancel, your access continues until the end of your current billing period.'
  },
  {
    question: 'Are there any hidden installation or setup fees?',
    answer: 'No. We believe in complete transparency. There are zero onboarding setup charges, transaction percentage fees, or hidden hardware linking fees. You only pay the flat subscription price.'
  },
  {
    question: 'How does the 14-day free trial work?',
    answer: 'You can register and access all premium tools on the Pro Plan for 14 days without inputting any credit card details. Once the trial ends, you can select which plan you wish to subscribe to.'
  },
  {
    question: 'Can I link multiple outlets and summarize reports?',
    answer: 'Yes. With the Pro Plan, you can connect an unlimited number of devices across multiple branches and sync catalogs, shift permissions, and run consolidated corporate reports in real time.'
  }
]
</script>
