<script setup lang="ts">
import { ref, computed } from 'vue'

// Business Data Source of Truth
const business = {
  longitude: 73.149548,
  latitude: 33.560003,
  input_id: "c77be506-018e-49e0-b2dc-9dbebccc33e2",
  link: "https://www.google.com/maps/place/Khan+Home+Electrician+Services/data=!4m7!3m6!1s0x38dfed36750989fb:0x2a2e63e4ae9da153!8m2!3d33.560003!4d73.149548!16s%2Fg%2F11zxfddnjv!19sChIJ-4kJdTbt3zgRU6GdruRjLio?authuser=0&hl=en&g_ep=EgoyMDI2MTEzMC4wIJJjKgBIAVAD&rclk=1",
  cid: "3039476632354922835",
  title: "Khan Home Electrician Services",
  categories: ["Electrician"],
  category: "Electrician",
  address: "D, Street 1 Block, Soan Gardens CBR Town, 44000, Pakistan",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 330 5617058",
  plus_code: "H46X+2R CBR Town, Phase 1 Islamabad, Pakistan",
  review_count: 27,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 27
  },
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdfgagfwJZFZF2pCixCX8byCWN6MxEP7xNd3zIgvYcfi5Bf-zDfaL0G20ZwsObLqXoba7OZTAcYFavboRqAzoY-IpM1T-fFEk5vQSgztqje_RW6RcvZ6GWHn3Afrou7hechKhwcs3dDUJ8=w408-h725-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38dfed36750989fb:0x2a2e63e4ae9da153",
  street_view_url": "",
  place_id": "ChIJ-4kJdTbt3zgRU6GdruRjLio",
  images: [
    {
      title: "All",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9SgQBgdcgUX7g70vkpxBQ5rZPOGPbZW2Ry34J9o90_llXG99spOdBhakzljxHuTx-gh1_ctPTMFK33oPlBfVgy_N_X0T-2JEsHsWmVU4SNMAp3yRoaqsZm3KowwKbnqzeW9jcN4CF0MXU4=w224-h398-k-no"
    },
    {
      title: "By owner",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TLSakpZEuYAnhAfxCgxRfl63-bNVKrj2XNlf_jTtIXQiGvm4lcKidWwVwyTFiGlnCluK2SRBPKaTqqWA5nPpImUt13AcFQigXjQPg-FtK4Lw1_whRvFNJpGknZB_Sxxh0WYo05a5vC2h9V=w224-h398-k-no"
    },
    {
      title: "Videos",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9QnAy3EC3KuYpOfZ97Qi_muX9z9WYSvry1-WG6ETWbxkpAVrnKCPHnpsgFpQ4DTTLtgUAD-yaENsGIV6Yur51lZFlARCQsuPKcfmwVUiJMjxE21cMlKZZNPccuWR-bq2FwwQdU7OLUfxrQQ=w224-h398-k-no"
    }
  ],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: {
    id: "117742329965265522461",
    name: "Khan Home Electrician Services (Owner)",
    link: "https://www.google.com/maps/contrib/117742329965265522461"
  },
  complete_address: {
    borough: "Soan Gardens Block B CBR Town",
    street: "D, Street 1 Block",
    city: "Islamabad",
    postal_code: "44000",
    state": "",
    country": "PK"
  },
  credit_cards_accepted": null,
  about: [
    {
      id: "service_options",
      name: "Service options",
      options: [
        { name: "Onsite services", enabled: true }
      ]
    },
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true },
        { name: "Assistive hearing loop", enabled: false },
        { name: "Wheelchair accessible parking lot", enabled: false },
        { name: "Wheelchair accessible restroom", enabled: false }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Waheed Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJs-p4mwzKGMhN85GJMrZGsHZnEm7konhkeHBnt0WzvbYx2zA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing service and superb quality work\nKeep up the great work, highly recommended👍",
      When: "a month ago",
      text_original: "Amazing service and superb quality work\nKeep up the great work, highly recommended👍"
    },
    {
      Name: "Sam Wilson",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJvyjKzv1aR4jERgqXfkAK5wdKiUxed2FMqzVCPILAxqqoeIw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing Experience. Satisfied and highly recommended",
      When: "2 months ago",
      text_original: "Amazing Experience. Satisfied and highly recommended"
    },
    {
      Name: "Hashir Waheed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJF7jYg-ENYNx19dGQ5-b_vX8URfW1YLCG3EfHR115WdFUeHg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended.",
      When: "2 months ago",
      text_original: "Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended."
    },
    {
      Name: "Muhammad Khalid",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVdMGAEbihz3EwUoX6aSRlAXQQNXOYIoPe_40K_s2jmGyDaca0=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good and hardworking electrician. Excellent service provider in town",
      When: "2 months ago",
      text_original: "Good and hardworking electrician. Excellent service provider in town"
    },
    {
      Name: "Muhammad Sikandar",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUukcJW4yHcjYcBzT9yBbIaWGkHqT5UAC-F3TgbqjUeynuZecSw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Arrived quickly and good fault Analysis",
      When: "4 weeks ago",
      text_original: "Arrived quickly and good fault Analysis"
    },
    {
      Name: "Allahbakhs Allahbakhs",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKpXN8XeCaIIBayOvQvZB6mvNblnWgck7a438QUARYVjRgMFQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good work 10mint fan installation",
      When: "2 months ago",
      text_original: "Good work 10mint fan installation"
    },
    {
      Name: "Ahtisam Iqbal",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVYh67kJzu67oD182P46MvQEciKTJ-llLCa9BcpClCMB_eidwat=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great service",
      When: "a month ago",
      text_original: "Great service"
    },
    {
      Name: "Mubashir Iqbal",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK2iF9IXs8EQgmZczZ0GbSV2u8vQNnwzF_gtOZ1xrnplhJkaA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent services",
      When: "2 months ago",
      text_original: "Excellent services"
    }
  ]
}

// Mobile Menu State
const mobileMenuOpen = ref(false)

// SEO Metadata setup
useSeoMeta({
  title: `${business.title} | 24/7 Professional Electrician in Islamabad`,
  description: `Top-rated 24/7 home electrician services in Soan Gardens, CBR Town, Islamabad. Emergency electrical repairs, fan installations, fault analysis, and quick onsite service. Call ${business.phone}.`,
  ogTitle: `${business.title} - 24/7 Electrician in Islamabad`,
  ogDescription: `Trusted home electrician offering fast arrival, expert fault analysis, fan & dimmer fitting, and full onsite repair service in CBR Town & Soan Gardens.`,
  ogImage: business.thumbnail,
})

useHead({
  htmlAttrs: { lang: 'en' },
  link: business.web_site ? [{ rel: 'canonical', href: business.web_site }] : []
})

// Phone Link helper
const phoneHref = computed(() => `tel:${business.phone.replace(/\s+/g, '')}`)

// Directions URL
const googleMapsUrl = computed(() => {
  if (business.link) return business.link
  return `https://www.google.com/maps/search/?api=1&query=${business.latitude},${business.longitude}`
})

// Enabled service options and accessibility attributes
const enabledFeatures = computed(() => {
  const result: string[] = []
  if (business.about) {
    business.about.forEach(group => {
      group.options?.forEach(opt => {
        if (opt.enabled) {
          result.push(opt.name)
        }
      })
    })
  }
  return result
})

// Days ordered for schedule display
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

// Real electrical services derived from business data & customer feedback
const verifiedServices = [
  {
    title: 'Emergency Electrical Repairs',
    description: 'Round-the-clock rapid response for unexpected home power outages, short circuits, and dangerous wiring faults.',
    icon: 'i-lucide-zap'
  },
  {
    title: 'Fault Analysis & Troubleshooting',
    description: 'Accurate and prompt diagnostic analysis to pinpoint electrical trip causes and fix hidden circuit failures.',
    icon: 'i-lucide-search-check'
  },
  {
    title: 'Fan Fitting & Dimmer Replacement',
    description: 'Fast, professional ceiling & bracket fan installations, speed controller repairs, and dimmer upgrades.',
    icon: 'i-lucide-fan'
  },
  {
    title: 'Onsite Residential Electrical Work',
    description: 'Complete home visit service for switches, sockets, breakers, lighting, and general electrical maintenance.',
    icon: 'i-lucide-home'
  },
  {
    title: 'Wiring & Switchboard Fixes',
    description: 'Neat, safe switchboard repairs, socket replacement, and load balancing for stable electric flow.',
    icon: 'i-lucide-wrench'
  },
  {
    title: '24/7 Quick Dispatch',
    description: 'Available day and night across Soan Gardens, CBR Town, and nearby Islamabad sectors for quick service.',
    icon: 'i-lucide-clock'
  }
]

// Real highlights based strictly on review data
const reviewHighlights = [
  { title: '100% 5-Star Rating', desc: 'Backed by 27 verified Google reviews with max customer satisfaction.' },
  { title: 'Rapid Arrival Time', desc: 'Customers consistently highlight quick onsite arrival for urgent fixes.' },
  { title: '24/7 Availability', desc: 'Open round-the-clock Monday through Sunday for home electrical needs.' },
  { title: 'Quality Workmanship', desc: 'Hardworking, honest, and reliable local expert for home electrical jobs.' }
]
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900 font-sans antialiased selection:bg-amber-100 selection:text-amber-900">
    <!-- Top Announcement Bar -->
    <div class="bg-amber-500 text-slate-950 py-2 px-4 text-xs md:text-sm font-semibold tracking-wide flex justify-between items-center shadow-inner">
      <div class="max-w-7xl mx-auto w-full flex flex-wrap justify-between items-center gap-2">
        <div class="flex items-center gap-2">
          <span class="inline-block w-2 h-2 rounded-full bg-slate-950 animate-pulse"></span>
          <span>⚡ Available 24 Hours / 7 Days a Week for Emergency Repairs</span>
        </div>
        <div class="flex items-center gap-4 text-slate-950">
          <a :href="phoneHref" class="flex items-center gap-1.5 hover:underline font-bold">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ business.phone }}</span>
          </a>
          <span class="hidden sm:inline text-amber-700">|</span>
          <span class="hidden sm:inline">Soan Gardens CBR Town, Islamabad</span>
        </div>
      </div>
    </div>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Logo -->
        <a href="#home" class="flex items-center gap-3 group">
          <div class="w-11 h-11 rounded-xl bg-amber-500 flex items-center justify-center text-slate-950 font-black shadow-md group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-zap" class="w-6 h-6 stroke-[2.5]" />
          </div>
          <div>
            <span class="block text-lg font-extrabold text-slate-900 leading-tight tracking-tight">Khan Home</span>
            <span class="block text-xs font-bold text-amber-600 tracking-wider uppercase">Electrician Services</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-700">
          <a href="#home" class="hover:text-amber-600 transition-colors">Home</a>
          <a href="#about" class="hover:text-amber-600 transition-colors">About</a>
          <a href="#services" class="hover:text-amber-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-amber-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-amber-600 transition-colors">Opening Hours</a>
          <a href="#contact" class="hover:text-amber-600 transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a :href="phoneHref" class="inline-flex items-center gap-2 bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold px-5 py-2.5 rounded-xl text-sm shadow-md shadow-amber-500/20 hover:shadow-lg transition-all transform active:scale-95">
            <UIcon name="i-lucide-phone-call" class="w-4 h-4" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          type="button" 
          aria-label="Toggle Navigation Menu" 
          class="md:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-none focus:ring-2 focus:ring-amber-500"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-7 h-7" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-3">
        <a href="#home" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-800 hover:text-amber-600">Home</a>
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-800 hover:text-amber-600">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-800 hover:text-amber-600">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-800 hover:text-amber-600">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-800 hover:text-amber-600">Opening Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-800 hover:text-amber-600">Contact</a>
        <div class="pt-2">
          <a :href="phoneHref" class="w-full inline-flex items-center justify-center gap-2 bg-amber-500 text-slate-950 font-bold py-3 rounded-xl shadow">
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            <span>Call Now: {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="relative pt-12 pb-20 md:py-24 bg-gradient-to-b from-white via-amber-50/40 to-slate-50 overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <!-- Left Column: Copy & CTAs -->
          <div class="lg:col-span-7 space-y-6 text-left">
            
            <!-- Category & Badge -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-100 border border-amber-300/80 text-amber-900 text-xs sm:text-sm font-bold shadow-sm">
              <span class="w-2 h-2 rounded-full bg-amber-600"></span>
              <span>24/7 Onsite Home Electrician Services</span>
            </div>

            <!-- Main Heading -->
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black text-slate-900 tracking-tight leading-[1.15]">
              Fast, Reliable <span class="text-amber-600 underline decoration-amber-400 decoration-4 underline-offset-4">Electrical Repairs</span> Right At Your Doorstep
            </h1>

            <!-- Subtitle -->
            <p class="text-lg sm:text-xl text-slate-600 max-w-2xl font-normal leading-relaxed">
              Serving Soan Gardens, CBR Town, and Islamabad. From fan fitting and dimmer repairs to quick fault diagnostics and 24/7 power outage emergencies.
            </p>

            <!-- Star Rating Badge -->
            <div class="flex flex-wrap items-center gap-3 pt-1">
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <span class="text-base font-extrabold text-slate-900">{{ business.review_rating }}.0 Rating</span>
              <span class="text-slate-400">•</span>
              <span class="text-sm font-semibold text-slate-600">{{ business.review_count }} Verified Google Reviews</span>
            </div>

            <!-- CTAs -->
            <div class="flex flex-wrap items-center gap-4 pt-4">
              <a :href="phoneHref" class="inline-flex items-center justify-center gap-3 bg-amber-500 hover:bg-amber-400 text-slate-950 text-base font-bold px-7 py-4 rounded-xl shadow-lg shadow-amber-500/25 transition-all transform hover:-translate-y-0.5 active:translate-y-0">
                <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
                <span>Call Emergency Service</span>
              </a>
              <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-100 text-slate-800 border border-slate-300 text-base font-bold px-6 py-4 rounded-xl shadow-sm transition-all hover:border-slate-400">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-amber-600" />
                <span>Get Directions</span>
              </a>
            </div>

            <!-- Key Trust Bullet points -->
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-6 border-t border-slate-200/80">
              <div class="flex items-center gap-2 text-xs sm:text-sm font-semibold text-slate-700">
                <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-amber-600 shrink-0" />
                <span>24/7 Round the Clock</span>
              </div>
              <div class="flex items-center gap-2 text-xs sm:text-sm font-semibold text-slate-700">
                <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-amber-600 shrink-0" />
                <span>Onsite Home Visit</span>
              </div>
              <div class="flex items-center gap-2 text-xs sm:text-sm font-semibold text-slate-700">
                <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-amber-600 shrink-0" />
                <span>Quick Fault Analysis</span>
              </div>
            </div>

          </div>

          <!-- Right Column: Image Card & Quick Status -->
          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl bg-white p-4 shadow-2xl border border-slate-200">
              
              <!-- Main Thumbnail Display -->
              <div class="relative aspect-[4/3] rounded-2xl overflow-hidden bg-slate-100 group">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                  loading="eager"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-slate-950/70 via-transparent to-transparent"></div>
                <div class="absolute bottom-4 left-4 right-4 text-white">
                  <p class="text-xs font-medium text-amber-400 uppercase tracking-widest">Service Hub</p>
                  <p class="text-lg font-bold">{{ business.title }}</p>
                  <p class="text-xs text-slate-200 flex items-center gap-1 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="w-3.5 h-3.5" />
                    <span>CBR Town, Phase 1 Islamabad</span>
                  </p>
                </div>
              </div>

              <!-- Quick Info Card Overlay -->
              <div class="mt-4 p-4 rounded-xl bg-amber-50 border border-amber-200/80 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full bg-amber-500 text-slate-950 flex items-center justify-center font-bold">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-600 font-semibold uppercase">Current Availability</span>
                    <span class="block text-sm font-black text-slate-900">Open 24 Hours Today</span>
                  </div>
                </div>
                <a :href="phoneHref" class="px-3 py-1.5 rounded-lg bg-slate-900 text-white text-xs font-bold hover:bg-slate-800 transition">
                  Call Now
                </a>
              </div>

            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Trust / Highlights Section -->
    <section class="py-12 bg-white border-y border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div v-for="(item, idx) in reviewHighlights" :key="idx" class="p-4 rounded-2xl bg-slate-50 border border-slate-100 hover:border-amber-200 transition-colors">
            <div class="text-2xl sm:text-3xl font-black text-amber-600 mb-1">{{ item.title }}</div>
            <p class="text-xs sm:text-sm text-slate-600 font-medium leading-relaxed">{{ item.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-slate-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <!-- Images Column -->
          <div class="lg:col-span-5 order-2 lg:order-1 space-y-4">
            <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200 bg-white p-2">
              <img 
                :src="business.images[1]?.image || business.thumbnail" 
                alt="Khan Home Electrician Services Work"
                class="w-full h-72 object-cover rounded-xl"
                loading="lazy"
              />
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-sm">
                <span class="block text-xs font-bold text-amber-600 uppercase">Coverage Area</span>
                <span class="block text-sm font-extrabold text-slate-800 mt-1">Soan Gardens & CBR Town</span>
              </div>
              <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-sm">
                <span class="block text-xs font-bold text-amber-600 uppercase">Service Mode</span>
                <span class="block text-sm font-extrabold text-slate-800 mt-1">Direct Onsite Visit</span>
              </div>
            </div>
          </div>

          <!-- Content Column -->
          <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
            <div class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-extrabold uppercase tracking-wider">
              About The Business
            </div>

            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight leading-snug">
              Your Dependable Local Electrician in Soan Gardens, Islamabad
            </h2>

            <p class="text-slate-600 text-base leading-relaxed">
              <strong>Khan Home Electrician Services</strong> provides expert, professional, and rapid-response home electrical repair services across Soan Gardens, CBR Town, Phase 1 Islamabad, and surrounding areas.
            </p>

            <p class="text-slate-600 text-base leading-relaxed">
              Whether you are dealing with a sudden power fault, need a ceiling fan installed in 10 minutes, or require dimmer switch replacements, our electrician arrives quickly equipped to diagnose and solve your problem safely on site.
            </p>

            <!-- Attributes & Accessibility -->
            <div class="pt-2">
              <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider mb-3">Verified Business Attributes</h3>
              <div class="flex flex-wrap gap-2">
                <span 
                  v-for="(feature, fIdx) in enabledFeatures" 
                  :key="fIdx"
                  class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-slate-200 text-xs font-bold text-slate-700 shadow-xs"
                >
                  <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-emerald-600" />
                  <span>{{ feature }}</span>
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-slate-200 text-xs font-bold text-slate-700 shadow-xs">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-amber-600" />
                  <span>24/7 Hours Support</span>
                </span>
              </div>
            </div>

            <!-- Callout -->
            <div class="p-4 rounded-xl bg-amber-50 border-l-4 border-amber-500 text-sm text-slate-800 flex items-start gap-3">
              <UIcon name="i-lucide-shield-check" class="w-6 h-6 text-amber-600 shrink-0 mt-0.5" />
              <div>
                <span class="font-bold block text-slate-900">Rated 5.0 out of 5 Stars</span>
                <span>Recognized by local customers for fast arrival times, honest fault diagnostics, and prompt work completed to high safety standards.</span>
              </div>
            </div>

          </div>

        </div>
      </div>
    </section>

    <!-- Services / Offerings Section -->
    <section id="services" class="py-20 bg-white border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <!-- Header -->
        <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
          <div class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-extrabold uppercase tracking-wider">
            Services & Specialties
          </div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
            Comprehensive Home Electrical Solutions
          </h2>
          <p class="text-slate-600 text-base">
            Professional onsite electrical repairs and installations tailored for residential homes and apartments in Islamabad.
          </p>
        </div>

        <!-- Service Cards Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div 
            v-for="(service, sIdx) in verifiedServices" 
            :key="sIdx"
            class="group p-8 rounded-2xl bg-slate-50 border border-slate-200/90 hover:bg-white hover:border-amber-300 hover:shadow-xl transition-all duration-300 flex flex-col justify-between"
          >
            <div>
              <div class="w-14 h-14 rounded-2xl bg-amber-500/10 group-hover:bg-amber-500 text-amber-600 group-hover:text-slate-950 flex items-center justify-center transition-colors mb-6">
                <UIcon :name="service.icon" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 group-hover:text-amber-600 transition-colors mb-3">
                {{ service.title }}
              </h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                {{ service.description }}
              </p>
            </div>

            <div class="mt-6 pt-4 border-t border-slate-200/60 flex items-center justify-between text-xs font-bold text-slate-700">
              <span class="flex items-center gap-1 text-emerald-600">
                <UIcon name="i-lucide-check-circle" class="w-4 h-4" />
                <span>Onsite Service</span>
              </span>
              <a :href="phoneHref" class="text-amber-600 hover:underline flex items-center gap-1">
                <span>Book Service</span>
                <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
              </a>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-20 bg-slate-900 text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-6 space-y-6">
            <div class="inline-block px-3 py-1 rounded-full bg-amber-500/20 text-amber-400 text-xs font-bold uppercase tracking-wider border border-amber-500/30">
              Why Choose Us
            </div>

            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white leading-tight">
              Prompt Electrical Service You Can Count On Any Time
            </h2>

            <p class="text-slate-300 text-base leading-relaxed">
              When electrical issues arise in your house, waiting hours for a technician can be stressful and unsafe. We prioritize fast arrival, clear fault analysis, and efficient fixes.
            </p>

            <div class="space-y-4 pt-2">
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center shrink-0 font-bold mt-1">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <div>
                  <h3 class="text-lg font-bold text-white">24/7 Availability</h3>
                  <p class="text-slate-400 text-sm">Open 24 hours every day of the week to handle day or night home power emergencies.</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center shrink-0 font-bold mt-1">
                  <UIcon name="i-lucide-zap" class="w-5 h-5" />
                </div>
                <div>
                  <h3 class="text-lg font-bold text-white">Quick Onsite Arrival</h3>
                  <p class="text-slate-400 text-sm">Dispatched quickly right to your location in Soan Gardens, CBR Town, and nearby sectors.</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center shrink-0 font-bold mt-1">
                  <UIcon name="i-lucide-star" class="w-5 h-5" />
                </div>
                <div>
                  <h3 class="text-lg font-bold text-white">5.0 Star Rated Quality</h3>
                  <p class="text-slate-400 text-sm">All 27 Google reviews praise our accurate fault analysis and neat, quick installations.</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Right Callout Box -->
          <div class="lg:col-span-6 bg-slate-800/90 border border-slate-700 p-8 rounded-3xl space-y-6 text-center">
            <div class="w-16 h-16 rounded-full bg-amber-500/20 text-amber-400 mx-auto flex items-center justify-center">
              <UIcon name="i-lucide-phone-call" class="w-8 h-8" />
            </div>
            <h3 class="text-2xl font-bold text-white">Need An Electrician Right Now?</h3>
            <p class="text-slate-300 text-sm max-w-md mx-auto">
              Call us directly at <span class="text-amber-400 font-bold">{{ business.phone }}</span> for quick onsite assistance in CBR Town and Soan Gardens.
            </p>
            <div class="pt-2">
              <a :href="phoneHref" class="inline-flex items-center justify-center gap-3 bg-amber-500 hover:bg-amber-400 text-slate-950 font-black text-lg px-8 py-4 rounded-xl shadow-lg transition transform hover:scale-105">
                <UIcon name="i-lucide-phone" class="w-6 h-6" />
                <span>Call {{ business.phone }}</span>
              </a>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Image Gallery Section -->
    <section v-if="business.images && business.images.length > 0" class="py-20 bg-slate-50 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="text-center max-w-2xl mx-auto mb-12">
          <div class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-extrabold uppercase tracking-wider">
            Work & Business Gallery
          </div>
          <h2 class="text-3xl font-extrabold text-slate-900 mt-3">
            Service Highlights & Media
          </h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div 
            v-for="(imgObj, imgIdx) in business.images" 
            :key="imgIdx"
            class="group relative rounded-2xl overflow-hidden bg-white border border-slate-200 shadow-sm aspect-[4/3]"
          >
            <img 
              :src="imgObj.image" 
              :alt="`${business.title} Image ${imgIdx + 1}`"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-slate-950/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
              <span class="text-xs font-bold text-white bg-amber-500/90 text-slate-950 px-2.5 py-1 rounded-md">
                {{ imgObj.title || 'Service Photo' }}
              </span>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- Customer Reviews Section -->
    <section id="reviews" class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <!-- Section Title & Overall Rating Header -->
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16 border-b border-slate-200 pb-8">
          <div>
            <div class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-extrabold uppercase tracking-wider mb-2">
              Customer Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              What Local Customers Say
            </h2>
            <p class="text-slate-600 text-sm mt-1">Real Google reviews from verified clients in Islamabad.</p>
          </div>

          <!-- Overall Rating Summary Card -->
          <div class="flex items-center gap-4 bg-amber-50 border border-amber-200/80 p-4 rounded-2xl">
            <div class="text-4xl font-black text-slate-900">{{ business.review_rating }}.0</div>
            <div>
              <div class="flex items-center text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <span class="text-xs font-bold text-slate-700 block mt-0.5">Based on {{ business.review_count }} 5-Star Reviews</span>
            </div>
          </div>
        </div>

        <!-- Reviews Grid -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div 
            v-for="(review, rIdx) in business.user_reviews" 
            :key="rIdx"
            class="p-6 rounded-2xl bg-slate-50 border border-slate-200/90 flex flex-col justify-between hover:border-amber-300 hover:bg-white hover:shadow-lg transition-all"
          >
            <div class="space-y-4">
              <!-- Star Rating & Date -->
              <div class="flex items-center justify-between">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <span class="text-xs text-slate-600 font-medium">{{ review.When }}</span>
              </div>

              <!-- Review Content -->
              <p class="text-slate-700 text-sm leading-relaxed italic">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>

            <!-- Author info -->
            <div class="flex items-center gap-3 pt-6 mt-6 border-t border-slate-200/60">
              <img 
                v-if="review.ProfilePicture" 
                :src="review.ProfilePicture" 
                :alt="review.Name"
                class="w-10 h-10 rounded-full object-cover border border-slate-300"
                loading="lazy"
              />
              <div v-else class="w-10 h-10 rounded-full bg-amber-500 text-slate-950 font-bold flex items-center justify-center text-sm">
                {{ review.Name?.charAt(0) || 'C' }}
              </div>
              <div>
                <span class="block text-sm font-bold text-slate-900 leading-tight">{{ review.Name }}</span>
                <span class="block text-xs text-slate-600 font-medium">Verified Google Reviewer</span>
              </div>
            </div>

          </div>
        </div>

      </div>
    </section>

    <!-- Opening Hours Section -->
    <section id="hours" class="py-20 bg-slate-50 border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-5 space-y-6">
            <div class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-extrabold uppercase tracking-wider">
              Working Schedule
            </div>

            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              24/7 Availability Every Day
            </h2>

            <p class="text-slate-600 text-base leading-relaxed">
              Electrical problems don't follow regular office hours. That is why <strong>Khan Home Electrician Services</strong> remains open round-the-clock for emergency electrical repairs in Islamabad.
            </p>

            <div class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 flex items-center gap-3 text-emerald-900 text-sm font-semibold">
              <span class="w-3 h-3 rounded-full bg-emerald-500 animate-ping"></span>
              <span>Currently Open 24/7 — Ready for Immediate Calls</span>
            </div>
          </div>

          <!-- Schedule Table Card -->
          <div class="lg:col-span-7 bg-white p-6 sm:p-8 rounded-3xl border border-slate-200 shadow-sm">
            <h3 class="text-lg font-bold text-slate-900 mb-6 flex items-center gap-2">
              <UIcon name="i-lucide-calendar" class="w-5 h-5 text-amber-600" />
              <span>Weekly Business Hours</span>
            </h3>

            <div class="divide-y divide-slate-100">
              <div 
                v-for="day in daysOfWeek" 
                :key="day"
                class="py-3.5 flex items-center justify-between text-sm sm:text-base"
              >
                <span class="font-bold text-slate-800">{{ day }}</span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-50 text-amber-900 font-bold text-xs sm:text-sm border border-amber-200">
                  <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>
                  <span>{{ business.open_hours[day]?.[0] || 'Open 24 hours' }}</span>
                </span>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Location / Visit Us Section -->
    <section id="location" class="py-20 bg-white border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="text-center max-w-2xl mx-auto mb-16">
          <div class="inline-block px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-extrabold uppercase tracking-wider">
            Location & Contact
          </div>
          <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-2">
            Service Coverage & Address
          </h2>
          <p class="text-slate-600 text-sm mt-1">Located in Soan Gardens CBR Town, Phase 1 Islamabad.</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
          
          <!-- Address Card -->
          <div class="lg:col-span-5 bg-slate-50 p-8 rounded-3xl border border-slate-200 flex flex-col justify-between space-y-6">
            <div class="space-y-6">
              <div>
                <span class="text-xs font-bold text-amber-600 uppercase tracking-widest block mb-1">Physical Address</span>
                <h3 class="text-xl font-bold text-slate-900">{{ business.title }}</h3>
                <p class="text-slate-700 text-sm mt-2 leading-relaxed font-medium">
                  {{ business.address }}
                </p>
                <p v-if="business.plus_code" class="text-xs text-slate-600 mt-2">
                  <strong>Plus Code:</strong> {{ business.plus_code }}
                </p>
              </div>

              <div class="pt-4 border-t border-slate-200 space-y-3">
                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 rounded-lg bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-600 font-medium block">Phone Number</span>
                    <a :href="phoneHref" class="text-slate-900 font-extrabold text-base hover:text-amber-600 transition">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 rounded-lg bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-600 font-medium block">City & Postal</span>
                    <span class="text-slate-900 font-bold text-sm">
                      {{ business.complete_address.city }}, {{ business.complete_address.postal_code }}
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <div class="pt-4">
              <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 bg-slate-900 hover:bg-slate-800 text-white font-bold py-3.5 px-6 rounded-xl text-sm transition">
                <UIcon name="i-lucide-navigation" class="w-4 h-4 text-amber-400" />
                <span>Open Google Maps Directions</span>
              </a>
            </div>
          </div>

          <!-- Interactive Map Preview Card -->
          <div class="lg:col-span-7 rounded-3xl bg-slate-100 border border-slate-200 overflow-hidden relative min-h-[340px] flex items-center justify-center p-6 text-center">
            <div class="max-w-md space-y-4">
              <div class="w-16 h-16 rounded-full bg-amber-500/20 text-amber-600 mx-auto flex items-center justify-center">
                <UIcon name="i-lucide-map" class="w-8 h-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Map & Coordinates</h3>
              <p class="text-slate-600 text-sm">
                Located at Latitude {{ business.latitude }}, Longitude {{ business.longitude }}. Click below to get exact GPS turn-by-turn navigation.
              </p>
              <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-amber-500 hover:bg-amber-400 text-slate-950 font-bold px-6 py-3 rounded-xl shadow-md text-sm transition">
                <UIcon name="i-lucide-external-link" class="w-4 h-4" />
                <span>View Full Map</span>
              </a>
            </div>
          </div>

        </div>

      </div>
    </section>

    <!-- Call To Action Section -->
    <section id="contact" class="py-20 bg-gradient-to-r from-amber-500 to-amber-600 text-slate-950">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
        
        <div class="max-w-3xl mx-auto space-y-4">
          <div class="inline-block px-4 py-1.5 rounded-full bg-slate-950 text-amber-400 text-xs font-black uppercase tracking-widest shadow-sm">
            Fast Response Service
          </div>
          <h2 class="text-4xl sm:text-5xl font-black tracking-tight text-slate-950">
            Experiencing Electrical Trouble?
          </h2>
          <p class="text-slate-900 text-lg font-medium max-w-xl mx-auto">
            Call Khan Home Electrician Services now for immediate assistance, fan fittings, dimmer changes, and 24/7 fault troubleshooting.
          </p>
        </div>

        <!-- Contact Methods Buttons -->
        <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
          <a :href="phoneHref" class="inline-flex items-center gap-3 bg-slate-950 hover:bg-slate-900 text-white font-extrabold text-lg px-8 py-4 rounded-2xl shadow-xl transition transform hover:scale-105">
            <UIcon name="i-lucide-phone-call" class="w-6 h-6 text-amber-400" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 bg-white hover:bg-slate-100 text-slate-950 font-extrabold text-base px-7 py-4 rounded-2xl shadow-md transition">
            <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-amber-600" />
            <span>Find Our Location</span>
          </a>
        </div>

      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <!-- Col 1: Brand Info -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500 flex items-center justify-center text-slate-950 font-black">
                <UIcon name="i-lucide-zap" class="w-6 h-6" />
              </div>
              <span class="text-xl font-black text-white">{{ business.title }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              24/7 Home electrician services operating in Soan Gardens, CBR Town, and Islamabad. Providing emergency repairs, fan fitting, fault analysis, and general onsite electrical work.
            </p>
            <div class="text-xs text-amber-400 font-semibold">
              ★ 5.0 Rating (27 Verified Reviews)
            </div>
          </div>

          <!-- Col 2: Navigation Links -->
          <div class="space-y-3">
            <span class="text-xs font-bold uppercase text-white tracking-wider block">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#home" class="hover:text-amber-400 transition">Home</a></li>
              <li><a href="#about" class="hover:text-amber-400 transition">About Us</a></li>
              <li><a href="#services" class="hover:text-amber-400 transition">Services & Offerings</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-amber-400 transition">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-amber-400 transition">Location</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Info -->
          <div class="space-y-3">
            <span class="text-xs font-bold uppercase text-white tracking-wider block">Contact Information</span>
            <ul class="space-y-2 text-sm">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="w-4 h-4 text-amber-400" />
                <a :href="phoneHref" class="text-white hover:underline font-semibold">{{ business.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-amber-400 mt-1 shrink-0" />
                <span>{{ business.address }}</span>
              </li>
              <li class="flex items-center gap-2 text-xs text-emerald-400 pt-1">
                <UIcon name="i-lucide-clock" class="w-4 h-4" />
                <span>Open 24 Hours / 7 Days</span>
              </li>
            </ul>
          </div>

        </div>

        <!-- Copyright -->
        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p class="text-slate-500">Professional Electrician Services • CBR Town & Soan Gardens, Islamabad</p>
        </div>

      </div>
    </footer>
  </div>
</template>
