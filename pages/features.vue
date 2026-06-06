<template>
  <div class="min-h-screen bg-white font-sans selection:bg-primary/30 selection:text-primary-dark overflow-x-hidden">
    <!-- Navbar -->
    <AppNavbar />

    <!-- Page Header Hero -->
    <header class="relative pt-48 pb-24 bg-gradient-to-br from-primary-dark via-primary to-purple-900 text-white overflow-hidden">
      <!-- Background Blobs -->
      <div class="absolute -top-40 -right-40 w-96 h-96 bg-accent/20 rounded-full blur-3xl animate-pulse"></div>
      <div class="absolute -bottom-20 -left-20 w-96 h-96 bg-primary-light/30 rounded-full blur-3xl"></div>
      
      <div class="container mx-auto px-6 lg:px-12 max-w-7xl relative z-10 text-center">
        <!-- Breadcrumbs -->
        <nav class="flex justify-center items-center gap-2 text-sm text-purple-200 mb-4 font-medium">
          <NuxtLink to="/" class="hover:text-white transition-colors">Home</NuxtLink>
          <span class="text-purple-300">/</span>
          <span class="text-white">Features</span>
        </nav>
        
        <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold tracking-tight mb-6 animate-fade-in">
          Explore <span class="bg-clip-text text-transparent bg-gradient-to-r from-accent-light to-accent">Mozzy's Capabilities</span>
        </h1>
        <p class="max-w-2xl mx-auto text-lg md:text-xl text-purple-100 font-light">
          A fully integrated suite of business tools designed to run your retail shop, cafe, or restaurant effortlessly from one centralized screen.
        </p>
      </div>
    </header>

    <!-- Filters and Features Container -->
    <main class="container mx-auto px-6 lg:px-12 py-16 max-w-7xl">
      <!-- Category Tabs (Filter) -->
      <div class="flex flex-wrap justify-center gap-3 md:gap-4 mb-10">
        <button 
          v-for="tab in tabs" 
          :key="tab.key"
          @click="selectCategory(tab.key)"
          class="px-6 py-5 rounded-full text-sm font-semibold transition-all duration-300 transform active:scale-95 shadow-sm"
          :class="selectedCategory === tab.key 
            ? 'bg-primary text-white shadow-md shadow-primary/30 scale-105' 
            : 'bg-white text-gray-600 hover:bg-gray-100 hover:text-primary border border-gray-200'"
        >
          {{ tab.label }}
        </button>
      </div>

      <!-- Feature Sections -->
      <div class="space-y-32">
        <div 
          v-for="group in filteredGroups" 
          :key="group.key"
          class="category-group"
        >
          <!-- Category Section Header -->
          <div class="mb-12 border-b border-gray-200 pb-4">
            <h2 class="text-2xl md:text-3xl font-extrabold text-gray-900 tracking-tight flex items-center gap-3">
              <span class="w-2.5 h-7 bg-primary rounded-full"></span>
              {{ group.label }}
            </h2>
          </div>

          <!-- Feature Item List -->
          <div class="space-y-20">
            <div 
              v-for="(feature, idx) in group.features" 
              :key="feature.id"
              class="feature-row flex flex-col lg:flex-row items-center gap-12 lg:gap-16 transition-all duration-500"
              :class="idx % 2 === 1 ? 'lg:flex-row-reverse' : ''"
            >
              <!-- Feature Image Column -->
              <div class="w-full lg:w-1/2 flex-shrink-0">
                <!-- Browser mockup container -->
                <div class="relative bg-gray-950 rounded-2xl overflow-hidden shadow-2xl border border-slate-800">
                  <!-- Browser mock tab bar -->
                  <div class="bg-slate-900 px-4 py-3 flex items-center gap-2 border-b border-slate-800">
                    <div class="w-3 h-3 rounded-full bg-rose-500"></div>
                    <div class="w-3 h-3 rounded-full bg-amber-500"></div>
                    <div class="w-3 h-3 rounded-full bg-emerald-500"></div>
                  </div>

                  <!-- Carousel wrapper -->
                  <div class="relative aspect-[16/10] bg-slate-900 overflow-hidden group">
                    <!-- Images -->
                    <div class="w-full h-full flex transition-transform duration-500 ease-out"
                         :style="{ transform: `translateX(-${(activeSlides[feature.id] || 0) * 100}%)` }">
                      <div v-for="(image, imgIdx) in feature.images" :key="imgIdx" class="w-full h-full flex-shrink-0 relative">
                        <NuxtImg 
                          :src="image" 
                          :alt="feature.title" 
                          class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                          loading="lazy"
                        />
                      </div>
                    </div>

                    <!-- Slide Controls (Only show if multiple images) -->
                    <template v-if="feature.images.length > 1">
                      <button 
                        @click="prevSlide(feature.id, feature.images.length)"
                        class="absolute left-3 top-1/2 -translate-y-1/2 bg-black/40 hover:bg-black/60 text-white p-2.5 rounded-full backdrop-blur-sm opacity-0 group-hover:opacity-100 transition-opacity duration-300"
                        aria-label="Previous image"
                      >
                        <ChevronLeftIcon class="w-5 h-5" />
                      </button>
                      <button 
                        @click="nextSlide(feature.id, feature.images.length)"
                        class="absolute right-3 top-1/2 -translate-y-1/2 bg-black/40 hover:bg-black/60 text-white p-2.5 rounded-full backdrop-blur-sm opacity-0 group-hover:opacity-100 transition-opacity duration-300"
                        aria-label="Next image"
                      >
                        <ChevronRightIcon class="w-5 h-5" />
                      </button>

                      <!-- Slide indicators (dots) -->
                      <div class="absolute bottom-4 left-1/2 -translate-x-1/2 flex gap-1.5 z-20">
                        <button 
                          v-for="(_, dotIdx) in feature.images" 
                          :key="dotIdx"
                          @click="setSlide(feature.id, dotIdx)"
                          class="w-2 h-2 rounded-full transition-all duration-300"
                          :class="(activeSlides[feature.id] || 0) === dotIdx ? 'bg-primary-light w-5' : 'bg-white/60 hover:bg-white'"
                          aria-label="Go to slide"
                        ></button>
                      </div>
                    </template>
                  </div>
                </div>
              </div>

              <!-- Feature Text Column -->
              <div class="w-full lg:w-1/2 flex flex-col justify-center">
                <!-- Icon badge & Category -->
                <div class="flex items-center gap-3 mb-4">
                  <div class="p-3 bg-primary/10 text-primary rounded-xl">
                    <component :is="feature.badgeIcon" class="w-6 h-6" />
                  </div>
                  <span class="text-xs font-bold text-primary uppercase tracking-widest bg-primary/5 px-2.5 py-1 rounded-md">
                    {{ feature.category }}
                  </span>
                </div>

                <!-- Title & Description -->
                <h3 class="text-2xl md:text-3xl font-extrabold text-gray-900 mb-4 hover:text-primary transition-colors duration-300">
                  {{ feature.title }}
                </h3>
                <p class="text-gray-600 mb-6 leading-relaxed">
                  {{ feature.description }}
                </p>

                <!-- Detailed bullet points -->
                <ul class="space-y-3.5">
                  <li v-for="(detail, detIdx) in feature.details" :key="detIdx" class="flex items-start gap-3">
                    <div class="flex-shrink-0 mt-1 bg-emerald-100 text-emerald-600 rounded-full p-0.5">
                      <CheckIcon class="w-4 h-4 stroke-[3]" />
                    </div>
                    <span class="text-gray-700 text-sm md:text-base font-medium">{{ detail }}</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </div>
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
          Join hundreds of active businesses using Mozzy POS to manage transactions, optimize stock, and generate live insights.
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
import { ref, computed, onMounted } from 'vue'
import { 
  ShoppingCart, WifiOff, Receipt, 
  BarChart3, PieChart, TrendingUp, 
  Layers, Users, Globe,
  ChevronLeft as ChevronLeftIcon,
  ChevronRight as ChevronRightIcon,
  Check as CheckIcon
} from 'lucide-vue-next'

// SEO Meta details
useHead({
  title: 'Mozzy POS Features - Advanced Point of Sale Capabilities',
  meta: [
    { name: 'description', content: 'Explore all the features Mozzy POS provides, categorized by transaction checkout, financial reports, and inventory management.' }
  ]
})

// Tab navigation structure
const tabs = [
  { key: 'all', label: 'All Features' },
  { key: 'transaction', label: 'Transaction' },
  { key: 'report', label: 'Report & Analytics' },
  { key: 'management', label: 'Management' }
]

const selectedCategory = ref('all')

const selectCategory = (categoryKey) => {
  selectedCategory.value = categoryKey
  
  // Animate transition using GSAP if client-side
  if (process.client) {
    nextTick(async () => {
      const gsap = (await import('gsap')).default
      gsap.from('.feature-row', {
        opacity: 0,
        y: 30,
        duration: 0.6,
        stagger: 0.1,
        ease: 'power2.out',
        overwrite: 'auto'
      })
    })
  }
}

// Track active slide indexes for carousels
// Key is feature.id, value is current slide index
const activeSlides = ref({})

const nextSlide = (featureId, totalImages) => {
  const current = activeSlides.value[featureId] || 0
  activeSlides.value[featureId] = (current + 1) % totalImages
}

const prevSlide = (featureId, totalImages) => {
  const current = activeSlides.value[featureId] || 0
  activeSlides.value[featureId] = (current - 1 + totalImages) % totalImages
}

const setSlide = (featureId, index) => {
  activeSlides.value[featureId] = index
}

// Features detailed listings grouped into categories
const featuresData = [
  {
    id: 'pos-billing',
    title: 'Smart Checkout & POS Billing',
    category: 'transaction',
    description: 'Elevate your checkout experience with a highly responsive, modern billing screen. Process orders, manage tabs, and accept diverse payments seamlessly.',
    badgeIcon: ShoppingCart,
    details: [
      'Multi-payment support (Cash, Cards, QRIS, E-wallets)',
      'Split billing and table merge options for hospitality business',
      'Instant discount, coupon, and loyalty points redemption',
      'Automatic tax computations, local charges, and rounding rules'
    ],
    images: [
      'https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?auto=format&fit=crop&w=1200&q=80',
      'https://images.unsplash.com/photo-1556742111-a301076d9d18?auto=format&fit=crop&w=1200&q=80'
    ]
  },
  {
    id: 'offline-mode',
    title: 'Robust Offline Processing',
    category: 'transaction',
    description: 'Never let poor internet stop a sale. Cache transactions locally during dropouts, and watch everything auto-sync to the cloud once you reconnect.',
    badgeIcon: WifiOff,
    details: [
      'Full local database access for catalog searches offline',
      'Secure offline transaction cache with AES encryption',
      'Automatic background synchronization when connection returns',
      'Sync safety protocols to prevent duplicate logs'
    ],
    images: [
      'https://images.unsplash.com/photo-1563013544-824ae1d704d3?auto=format&fit=crop&w=1200&q=80'
    ]
  },
  {
    id: 'digital-receipts',
    title: 'Digital Invoices & Receipts',
    category: 'transaction',
    description: 'Lower printing overheads while building customer retention. Deliver clean, mobile-responsive invoice summaries directly to your customer’s device.',
    badgeIcon: Receipt,
    details: [
      'Instant SMS, Email, or WhatsApp receipt transmissions',
      'Custom templates for logos, social links, and discount codes',
      'Dynamic ratings and feedback collection link inside receipt',
      'Automatic unpaid invoice alerts and invoice PDF generation'
    ],
    images: [
      'https://images.unsplash.com/photo-1554224155-8d04cb21cd6c?auto=format&fit=crop&w=1200&q=80'
    ]
  },
  {
    id: 'sales-reports',
    title: 'Sales Reports & Analytics',
    category: 'report',
    description: 'Transform numbers into strategy. View real-time transactions, track gross profit margins, and identify peak hours and top product performance.',
    badgeIcon: BarChart3,
    details: [
      'Real-time revenue, cost, and profit margins dashboards',
      'Bestsellers and slow-moving inventory velocity reports',
      'Interactive visual graphs (Revenue trends, average basket size)',
      'Export financial summaries directly to CSV/PDF formats'
    ],
    images: [
      'https://images.unsplash.com/photo-1551836022-d5d88e9218df?auto=format&fit=crop&w=1200&q=80',
      'https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=1200&q=80'
    ]
  },
  {
    id: 'inventory-reports',
    title: 'Cost & Valuation Reports',
    category: 'report',
    description: 'Maintain healthy margins by staying on top of inventory values and cost fluctuations. Monitor inventory assets, shrinkage, and write-offs.',
    badgeIcon: PieChart,
    details: [
      'Accurate Cost of Goods Sold (COGS) tracking per item',
      'Detailed inventory shrinkage and damage logging reports',
      'Gross profit margin analyzer grouped by category',
      'Recommended reorder quantities based on sales speed'
    ],
    images: [
      'https://images.unsplash.com/photo-1507537297725-24a1c029d3ca?auto=format&fit=crop&w=1200&q=80'
    ]
  },
  {
    id: 'tax-summary',
    title: 'Tax & Accounting Ledgers',
    category: 'report',
    description: 'Simplify your accounting and tax filing. Access consolidated financial summaries, tax breakdowns per outlet, and export bookkeeping logs.',
    badgeIcon: TrendingUp,
    details: [
      'Dynamic multi-tier local tax rate settings and reports',
      'Detailed audit trails logging cancellations and modifications',
      'Bookkeeper-ready reports formatted for standard systems',
      'Aggregated business-wide financial statements'
    ],
    images: [
      'https://images.unsplash.com/photo-1586486855514-8c633cc6fa98?auto=format&fit=crop&w=1200&q=80'
    ]
  },
  {
    id: 'stock-management',
    title: 'Real-time Stock Control',
    category: 'management',
    description: 'Achieve total control over your stock count. Automate alerts when levels run low, trace variants, and manage batches from one panel.',
    badgeIcon: Layers,
    details: [
      'Instant, real-time inventory count adjustments post-checkout',
      'Low-stock threshold rules with email notifications',
      'Complex variants tracking (Colors, sizes, modifiers)',
      'Supplier contact directory and automated purchase orders'
    ],
    images: [
      'https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?auto=format&fit=crop&w=1200&q=80',
      'https://images.unsplash.com/photo-1553413719-8758712a865f?auto=format&fit=crop&w=1200&q=80'
    ]
  },
  {
    id: 'staff-management',
    title: 'Staff Scheduling & Commission',
    category: 'management',
    description: 'Maximize staff performance while securing operations. Monitor active cashier shifts, calculate commissions, and configure permissions.',
    badgeIcon: Users,
    details: [
      'Granular role levels (Cashier, Manager, Admin, Warehouse)',
      'Secure shift checkout with cash drawer audit reports',
      'Automated sales commission calculator per employee',
      'Auditing tracker logging all manual price adjustments & voids'
    ],
    images: [
      'https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=1200&q=80',
      'https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?auto=format&fit=crop&w=1200&q=80'
    ]
  },
  {
    id: 'branch-control',
    title: 'Multi-Outlet Headquarters',
    category: 'management',
    description: 'Standardize catalog definitions and run inter-branch comparisons. Set consolidated controls to coordinate multi-store networks.',
    badgeIcon: Globe,
    details: [
      'Centralized catalog editor with outlet-specific pricing overrides',
      'Inter-outlet inventory transfers tracking and logs',
      'Aggregated dashboards comparing outlet metrics',
      'Universal worker permissions valid across all locations'
    ],
    images: [
      'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=1200&q=80'
    ]
  }
]

// Available categories metadata
const categoriesMetadata = [
  { key: 'transaction', label: 'Transaction & Checkout' },
  { key: 'report', label: 'Reports & Business Analytics' },
  { key: 'management', label: 'Management & Operations' }
]

// Reactive groups filtered by user selection
const filteredGroups = computed(() => {
  if (selectedCategory.value === 'all') {
    return categoriesMetadata.map(cat => ({
      ...cat,
      features: featuresData.filter(f => f.category === cat.key)
    }))
  } else {
    const cat = categoriesMetadata.find(c => c.key === selectedCategory.value)
    return cat ? [{
      ...cat,
      features: featuresData.filter(f => f.category === selectedCategory.value)
    }] : []
  }
})

// Initialize slide indexes for multi-image carousels
featuresData.forEach(f => {
  activeSlides.value[f.id] = 0
})

onMounted(async () => {
  if (process.client) {
    const gsap = (await import('gsap')).default
    
    // Initial page load animations
    gsap.from('.category-group', {
      opacity: 0,
      y: 40,
      duration: 1,
      stagger: 0.2,
      ease: 'power3.out',
      overwrite: 'auto'
    })
  }
})
</script>
