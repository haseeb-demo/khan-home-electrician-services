<script setup lang="ts">
import { ref, computed } from 'vue'

// Business Data Source
const businessData = {
  longitude: 73.149548,
  latitude: 33.560003,
  title: "Khan Home Electrician Services",
  categories: ["Electrician"],
  category: "Electrician",
  address: "D, Street 1 Block, Soan Gardens CBR Town, 44000, Pakistan",
  complete_address: {
    borough: "Soan Gardens Block B CBR Town",
    street: "D, Street 1 Block",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  open_hours: {
    Monday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Friday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"]
  },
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
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdfgagfwJZFZF2pCixCX8byCWN6MxEP7xNd3zIgvYcfi5Bf-zDfaL0G20ZwsObLqXoba7OZTAcYFavboRqAzoY-IpM1T-fFEk5vQSgztqje_RW6RcvZ6GWHn3Afrou7hechKhwcs3dDUJ8=w408-h725-k-no",
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Khan+Home+Electrician+Services/data=!4m7!3m6!1s0x38dfed36750989fb:0x2a2e63e4ae9da153!8m2!3d33.560003!4d73.149548!16s%2Fg%2F11zxfddnjv!19sChIJ-4kJdTbt3zgRU6GdruRjLio?authuser=0&hl=en&g_ep=EgoyMDI2MTEzMC4wIJJjKgBIAVAD&rclk=1",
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
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Waheed Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJs-p4mwzKGMhN85GJMrZGsHZnEm7konhkeHBnt0WzvbYx2zA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing service and superb quality work. Keep up the great work, highly recommended👍",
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

// Reactive UI state
const isMobileMenuOpen = ref(false)
const formSubmitted = ref(false)
const formState = ref({
  name: '',
  phone: '',
  service: 'Emergency Electrical Repair',
  message: ''
})

// Derived state & helpers
const phoneLink = computed(() => `tel:${businessData.phone.replace(/\s+/g, '')}`)
const mapsDirectionsLink = computed(() => {
  if (businessData.link) return businessData.link
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessData.address)}`
})

const servicesList = [
  {
    title: "24/7 Emergency Electrical Repairs",
    description: "Instant response for sudden power outages, tripped breakers, short circuits, and urgent home electrical faults.",
    icon: "i-heroicons-bolt",
    badge: "Available 24/7",
    features: ["Rapid doorstep dispatch", "Safety-first diagnostics", "Immediate power restoration"]
  },
  {
    title: "Fan Installation & Dimmer Replacement",
    description: "Fast 10-minute ceiling fan installation, speed regulator replacement, and custom mounting.",
    icon: "i-heroicons-arrow-path",
    badge: "Quick Service",
    features: ["Precise fan mounting", "Speed dimmer replacement", "Vibration-free balancing"]
  },
  {
    title: "Electrical Fault Analysis",
    description: "Comprehensive home wiring checks to locate hidden circuit issues, voltage fluctuations, and dangerous leakage.",
    icon: "i-heroicons-magnifying-glass-circle",
    badge: "Expert Diagnosis",
    features: ["Circuit continuity testing", "Overload prevention", "Detailed safety check"]
  },
  {
    title: "Switchboard & Socket Wiring",
    description: "Installation and repair of modern wall switches, power plugs, breakers, and heavy appliance sockets.",
    icon: "i-heroicons-wrench-screwdriver",
    badge: "Home Electrical",
    features: ["Heavy load sockets", "MCB breaker replacement", "Clean switchboard finish"]
  },
  {
    title: "Lighting & Appliance Setup",
    description: "Professional fitting for indoor LED lights, chandeliers, exhaust fans, and home electrical appliances.",
    icon: "i-heroicons-light-bulb",
    badge: "Onsite Service",
    features: ["Energy-efficient lighting", "Exhaust fan installation", "Neat concealed wiring"]
  },
  {
    title: "Onsite Doorstep Service",
    description: "Hassle-free onsite technician visits right at your residence in Soan Gardens, CBR Town, and nearby Islamabad areas.",
    icon: "i-heroicons-home",
    badge: "Local Service",
    features: ["Prompt arrival", "Courteous technicians", "Transparent work"]
  }
]

const whyChooseUs = [
  {
    title: "24/7 Availability",
    desc: "Electrical emergencies don't wait for business hours. We operate 24 hours a day, 7 days a week.",
    icon: "i-heroicons-clock"
  },
  {
    title: "100% 5-Star Rated Service",
    desc: "Proudly rated 5.0/5 stars across all customer reviews on Google for quality, speed, and honesty.",
    icon: "i-heroicons-star"
  },
  {
    title: "Rapid Doorstep Arrival",
    desc: "Conveniently located in Soan Gardens CBR Town to provide swift onsite service right at your doorstep.",
    icon: "i-heroicons-truck"
  },
  {
    title: "Hardworking & Reliable",
    desc: "Professional fault detection, clean work execution, and long-lasting electrical solutions.",
    icon: "i-heroicons-shield-check"
  }
]

const galleryImages = computed(() => {
  if (businessData.images && businessData.images.length > 0) {
    return businessData.images.map(img => img.image)
  }
  return [businessData.thumbnail]
})

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

// Current day indicator
const currentDayName = computed(() => {
  const now = new Date()
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  return days[now.getDay()]
})

// Submission handler for contact form
function handleFormSubmit() {
  formSubmitted.value = true
}

// SEO Meta
useSeoMeta({
  title: `${businessData.title} | 24/7 Electrician in Soan Gardens CBR Town Islamabad`,
  description: `Top-rated 5.0-star home electrician services in Soan Gardens CBR Town, Islamabad. 24/7 emergency electrical repairs, fan installation, wiring fault analysis, and doorstep onsite service. Call ${businessData.phone}.`,
  ogTitle: `${businessData.title} - 24/7 Emergency Home Electrician`,
  ogDescription: `Trusted home electrician in Islamabad. 24/7 availability, rapid arrival, fan installation, fault analysis, and wiring services. Rated 5.0 stars on Google.`,
  ogImage: businessData.thumbnail,
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en'
  },
  link: [
    { rel: 'canonical', href: mapsDirectionsLink.value }
  ]
})
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900 font-sans antialiased selection:bg-amber-200 selection:text-amber-900">
    
    <!-- Top Alert Banner -->
    <div class="bg-slate-900 text-slate-100 text-xs sm:text-sm py-2 px-4 text-center font-medium border-b border-slate-800 flex items-center justify-center gap-2">
      <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-amber-500 text-slate-950 animate-pulse">
        24/7 EMERGENCY
      </span>
      <span>Need an electrician right now? We are open 24 hours a day in CBR Town & Soan Gardens!</span>
      <a :href="phoneLink" class="underline font-bold text-amber-400 hover:text-amber-300 ml-1 inline-flex items-center gap-1">
        <UIcon name="i-heroicons-phone" class="w-3.5 h-3.5" />
        Call {{ businessData.phone }}
      </a>
    </div>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Logo & Brand Name -->
          <a href="#" class="flex items-center gap-3 group">
            <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-amber-400 to-amber-600 flex items-center justify-center text-slate-950 shadow-md group-hover:scale-105 transition-transform duration-200">
              <UIcon name="i-heroicons-bolt" class="w-7 h-7 text-slate-950" />
            </div>
            <div>
              <span class="block text-lg font-extrabold tracking-tight text-slate-900 leading-tight">
                Khan Home Electrician
              </span>
              <span class="block text-xs font-semibold text-amber-600 tracking-wide uppercase">
                Services • CBR Town Islamabad
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-700">
            <a href="#about" class="hover:text-amber-600 transition-colors">About</a>
            <a href="#services" class="hover:text-amber-600 transition-colors">Services</a>
            <a href="#reviews" class="hover:text-amber-600 transition-colors flex items-center gap-1">
              Reviews
              <span class="bg-amber-100 text-amber-800 text-xs px-1.5 py-0.5 rounded-full font-bold">5.0 ★</span>
            </a>
            <a href="#hours" class="hover:text-amber-600 transition-colors">Opening Hours</a>
            <a href="#location" class="hover:text-amber-600 transition-colors">Location</a>
          </nav>

          <!-- Action Button -->
          <div class="hidden sm:flex items-center gap-3">
            <UButton
              :to="phoneLink"
              size="lg"
              color="amber"
              variant="solid"
              class="font-bold text-slate-950 shadow-sm hover:shadow-md transition-all duration-200 rounded-xl"
            >
              <template #leading>
                <UIcon name="i-heroicons-phone" class="w-5 h-5" />
              </template>
              Call {{ businessData.phone }}
            </UButton>
          </div>

          <!-- Mobile Hamburger Toggle -->
          <div class="flex sm:hidden">
            <button
              @click="isMobileMenuOpen = !isMobileMenuOpen"
              type="button"
              class="p-2 rounded-xl text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden"
              aria-label="Toggle Navigation Menu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-heroicons-x-mark' : 'i-heroicons-bars-3'" class="w-7 h-7" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="isMobileMenuOpen" class="sm:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-lg text-base font-semibold text-slate-800 hover:bg-amber-50 hover:text-amber-700"
        >About Us</a>
        <a
          href="#services"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-lg text-base font-semibold text-slate-800 hover:bg-amber-50 hover:text-amber-700"
        >Our Services</a>
        <a
          href="#reviews"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-lg text-base font-semibold text-slate-800 hover:bg-amber-50 hover:text-amber-700 flex items-center justify-between"
        >
          <span>Customer Reviews</span>
          <span class="bg-amber-100 text-amber-800 text-xs px-2 py-0.5 rounded-full font-bold">5.0 ★ (27)</span>
        </a>
        <a
          href="#hours"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-lg text-base font-semibold text-slate-800 hover:bg-amber-50 hover:text-amber-700"
        >24/7 Hours</a>
        <a
          href="#location"
          @click="isMobileMenuOpen = false"
          class="block px-3 py-2 rounded-lg text-base font-semibold text-slate-800 hover:bg-amber-50 hover:text-amber-700"
        >Location & Contact</a>

        <div class="pt-2">
          <UButton
            :to="phoneLink"
            size="lg"
            block
            color="amber"
            variant="solid"
            class="font-bold text-slate-950 py-3 rounded-xl shadow-xs"
          >
            <template #leading>
              <UIcon name="i-heroicons-phone" class="w-5 h-5" />
            </template>
            Call Now: {{ businessData.phone }}
          </UButton>
        </div>
      </div>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative bg-gradient-to-b from-white via-amber-50/30 to-slate-50 pt-10 pb-16 lg:pt-16 lg:pb-24 overflow-hidden">
        <!-- Background Accent Grid -->
        <div class="absolute inset-0 bg-[radial-gradient(#e2e8f0_1px,transparent_1px)] [background-size:24px_24px] opacity-60 pointer-events-none"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- Badges Row -->
              <div class="inline-flex flex-wrap items-center justify-center lg:justify-start gap-2 sm:gap-3">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-900 border border-amber-300/80">
                  <UIcon name="i-heroicons-star-solid" class="w-4 h-4 text-amber-500" />
                  5.0 Rating (27 Google Reviews)
                </span>
                <span class="inline-flex items-center gap-1 px-3 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800 border border-emerald-300/80">
                  <span class="w-2 h-2 rounded-full bg-emerald-500 animate-ping"></span>
                  Open 24/7 Today
                </span>
                <span class="inline-flex items-center gap-1 px-3 py-1 rounded-full text-xs font-bold bg-slate-100 text-slate-800 border border-slate-300/80">
                  <UIcon name="i-heroicons-map-pin" class="w-3.5 h-3.5 text-slate-600" />
                  Soan Gardens & CBR Town
                </span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black text-slate-900 tracking-tight leading-[1.1]">
                Reliable & Fast <br class="hidden sm:inline" />
                <span class="bg-gradient-to-r from-amber-600 via-amber-500 to-amber-700 bg-clip-text text-transparent">
                  Home Electrician Services
                </span>
              </h1>

              <!-- Hero Subtitle -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl font-normal leading-relaxed mx-auto lg:mx-0">
                Professional 24/7 doorstep electrical repairs, fault diagnostics, ceiling fan installation, switchboard wiring, and emergency electrical solutions across CBR Town, Soan Gardens, and Islamabad.
              </p>

              <!-- Quick Highlights list -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 pt-2 max-w-xl mx-auto lg:mx-0 text-left">
                <div class="flex items-center gap-2 bg-white/80 p-2.5 rounded-xl border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-heroicons-bolt" class="w-5 h-5 text-amber-500 shrink-0" />
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">Quick Arrival</span>
                </div>
                <div class="flex items-center gap-2 bg-white/80 p-2.5 rounded-xl border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-heroicons-home" class="w-5 h-5 text-amber-500 shrink-0" />
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">Onsite Service</span>
                </div>
                <div class="flex items-center gap-2 bg-white/80 p-2.5 rounded-xl border border-slate-200/80 shadow-2xs col-span-2 sm:col-span-1">
                  <UIcon name="i-heroicons-check-circle" class="w-5 h-5 text-amber-500 shrink-0" />
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">Quality Work</span>
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton
                  :to="phoneLink"
                  size="xl"
                  color="amber"
                  variant="solid"
                  class="w-full sm:w-auto font-extrabold text-slate-950 px-8 py-4 text-base shadow-lg hover:shadow-xl hover:scale-[1.02] active:scale-[0.98] transition-all duration-200 rounded-xl"
                >
                  <template #leading>
                    <UIcon name="i-heroicons-phone" class="w-6 h-6" />
                  </template>
                  Call Now: {{ businessData.phone }}
                </UButton>

                <UButton
                  :to="mapsDirectionsLink"
                  target="_blank"
                  size="xl"
                  color="neutral"
                  variant="outline"
                  class="w-full sm:w-auto font-bold px-7 py-4 text-base rounded-xl hover:bg-slate-100 transition-colors"
                >
                  <template #leading>
                    <UIcon name="i-heroicons-map-pin" class="w-5 h-5 text-amber-600" />
                  </template>
                  Get Location & Directions
                </UButton>
              </div>

              <!-- Real Review Snippet -->
              <div class="pt-4 border-t border-slate-200/70 flex items-center justify-center lg:justify-start gap-4 text-xs sm:text-sm text-slate-600">
                <div class="flex -space-x-2">
                  <img
                    v-for="(rev, idx) in businessData.user_reviews.slice(0, 4)"
                    :key="idx"
                    :src="rev.ProfilePicture"
                    :alt="rev.Name"
                    class="w-9 h-9 rounded-full border-2 border-white object-cover"
                  />
                </div>
                <div>
                  <p class="font-semibold text-slate-900">
                    "Arrived quickly and good fault analysis"
                  </p>
                  <p class="text-xs text-slate-500">Verified local resident review</p>
                </div>
              </div>

            </div>

            <!-- Right Hero Visual Card -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Outer Decorative Glow -->
                <div class="absolute -inset-2 bg-gradient-to-r from-amber-400 to-amber-600 rounded-3xl blur-xl opacity-30 animate-pulse"></div>

                <div class="relative bg-white rounded-3xl shadow-xl border border-slate-200 overflow-hidden">
                  
                  <!-- Main Hero Image -->
                  <div class="relative h-72 sm:h-80 bg-slate-900 overflow-hidden">
                    <img
                      :src="businessData.thumbnail"
                      :alt="businessData.title"
                      class="w-full h-full object-cover object-center transform hover:scale-105 transition-transform duration-700"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-transparent to-transparent"></div>

                    <!-- Floating Badge on Image -->
                    <div class="absolute bottom-4 left-4 right-4 flex items-center justify-between text-white">
                      <div>
                        <span class="text-xs font-semibold uppercase tracking-wider text-amber-400">Emergency & Routine</span>
                        <h3 class="text-lg font-bold">Onsite Electrical Services</h3>
                      </div>
                      <span class="bg-amber-500 text-slate-950 text-xs font-black px-3 py-1.5 rounded-lg shadow-sm">
                        24 HOURS
                      </span>
                    </div>
                  </div>

                  <!-- Quick Stats Grid Inside Card -->
                  <div class="p-6 bg-white space-y-4">
                    <div class="grid grid-cols-2 gap-4 pb-4 border-b border-slate-100">
                      <div>
                        <span class="block text-2xl font-black text-slate-900">5.0 / 5.0</span>
                        <div class="flex items-center gap-0.5 text-amber-400 text-sm mt-0.5">
                          <UIcon name="i-heroicons-star-solid" class="w-4 h-4" v-for="i in 5" :key="i" />
                        </div>
                        <span class="text-xs text-slate-500 mt-1 block">27 Google Ratings</span>
                      </div>
                      <div class="border-l border-slate-100 pl-4">
                        <span class="block text-2xl font-black text-emerald-600">Open 24/7</span>
                        <span class="text-xs font-medium text-slate-600 mt-1 block">Mon – Sun Always Ready</span>
                      </div>
                    </div>

                    <!-- Address summary -->
                    <div class="flex items-start gap-3 text-sm text-slate-600 pt-1">
                      <UIcon name="i-heroicons-map-pin" class="w-5 h-5 text-amber-600 shrink-0 mt-0.5" />
                      <div>
                        <span class="font-semibold text-slate-800 block">Service Location:</span>
                        <span>{{ businessData.address }}</span>
                      </div>
                    </div>
                  </div>
                  
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Trust Metrics & Highlights Bar -->
      <section class="bg-slate-900 text-white py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-800">
            
            <div class="pt-4 md:pt-0">
              <div class="text-3xl sm:text-4xl font-black text-amber-400">5.0 ★</div>
              <p class="text-xs sm:text-sm text-slate-300 mt-1 font-medium">100% 5-Star Reviews</p>
              <p class="text-[11px] text-slate-500">Verified on Google</p>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-3xl sm:text-4xl font-black text-amber-400">24 / 7</div>
              <p class="text-xs sm:text-sm text-slate-300 mt-1 font-medium">Non-Stop Service</p>
              <p class="text-[11px] text-slate-500">Day & Night Assistance</p>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-3xl sm:text-4xl font-black text-amber-400">10 min</div>
              <p class="text-xs sm:text-sm text-slate-300 mt-1 font-medium">Quick Fan Setup</p>
              <p class="text-[11px] text-slate-500">Fast & Neat Work</p>
            </div>

            <div class="pt-4 md:pt-0">
              <div class="text-3xl sm:text-4xl font-black text-amber-400">Onsite</div>
              <p class="text-xs sm:text-sm text-slate-300 mt-1 font-medium">Doorstep Visits</p>
              <p class="text-[11px] text-slate-500">CBR Town & Soan Gardens</p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Us Section -->
      <section id="about" class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Column: Visual Showcase -->
            <div class="lg:col-span-5 space-y-4">
              <div class="relative rounded-2xl overflow-hidden shadow-lg border border-slate-200 bg-slate-100">
                <img
                  :src="businessData.images[0]?.image || businessData.thumbnail"
                  alt="Khan Home Electrician Services Work Preview"
                  class="w-full h-80 sm:h-96 object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-slate-900/70 via-transparent to-transparent"></div>
                <div class="absolute bottom-4 left-4 right-4 text-white">
                  <span class="text-xs font-bold uppercase tracking-wider text-amber-400">Local Expert</span>
                  <p class="font-bold text-lg">Khan Home Electrician Services</p>
                  <p class="text-xs text-slate-300">Serving CBR Town, Soan Gardens Block B, & Islamabad</p>
                </div>
              </div>

              <!-- Badges Card -->
              <div class="bg-amber-50 p-6 rounded-2xl border border-amber-200/80 space-y-3">
                <h4 class="font-bold text-amber-950 text-sm flex items-center gap-2">
                  <UIcon name="i-heroicons-shield-check" class="w-5 h-5 text-amber-600" />
                  Verified Business Features
                </h4>
                <div class="flex flex-wrap gap-2 text-xs">
                  <span class="bg-white text-slate-800 font-semibold px-3 py-1.5 rounded-lg border border-amber-200">
                    ✓ Onsite Services Available
                  </span>
                  <span class="bg-white text-slate-800 font-semibold px-3 py-1.5 rounded-lg border border-amber-200">
                    ✓ Wheelchair Accessible Entrance
                  </span>
                  <span class="bg-white text-slate-800 font-semibold px-3 py-1.5 rounded-lg border border-amber-200">
                    ✓ Wheelchair Accessible Seating
                  </span>
                </div>
              </div>
            </div>

            <!-- Right Column: Text Information -->
            <div class="lg:col-span-7 space-y-6">
              <div>
                <span class="text-amber-600 font-extrabold uppercase tracking-wider text-xs">About Khan Home Electrician</span>
                <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mt-1 tracking-tight">
                  Your Trusted Doorstep Electrician in CBR Town & Soan Gardens
                </h2>
              </div>

              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                Khan Home Electrician Services provides dependable, high-quality, and prompt electrical work for residential homes and commercial spaces across Soan Gardens, CBR Town, and surrounding Islamabad sectors.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Whether you have a sudden circuit fault in the middle of the night, need a ceiling fan installed in 10 minutes, or require speed dimmer replacements and switchboard wiring, our technician arrives quickly with the right tools for a safe, clean, and durable job.
              </p>

              <!-- Feature Grid -->
              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3 bg-slate-50 rounded-xl border border-slate-200/70">
                  <div class="p-2 bg-amber-100 text-amber-800 rounded-lg shrink-0">
                    <UIcon name="i-heroicons-bolt" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Emergency Assistance</h4>
                    <p class="text-xs text-slate-600">Available 24 hours a day for urgent blackouts and short circuits.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 bg-slate-50 rounded-xl border border-slate-200/70">
                  <div class="p-2 bg-amber-100 text-amber-800 rounded-lg shrink-0">
                    <UIcon name="i-heroicons-wrench-screwdriver" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Professional Diagnostics</h4>
                    <p class="text-xs text-slate-600">Accurate fault analysis to prevent recurring electrical problems.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 bg-slate-50 rounded-xl border border-slate-200/70">
                  <div class="p-2 bg-amber-100 text-amber-800 rounded-lg shrink-0">
                    <UIcon name="i-heroicons-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Fast Arrival Time</h4>
                    <p class="text-xs text-slate-600">Prompt arrival across Soan Gardens Phase 1 & CBR Town.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 bg-slate-50 rounded-xl border border-slate-200/70">
                  <div class="p-2 bg-amber-100 text-amber-800 rounded-lg shrink-0">
                    <UIcon name="i-heroicons-star" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Top Rated Reputation</h4>
                    <p class="text-xs text-slate-600">Backing every service with a flawless 5.0 Google rating.</p>
                  </div>
                </div>
              </div>

              <!-- Owner & Direct Call box -->
              <div class="pt-4 border-t border-slate-200 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
                <div>
                  <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Direct Hotline</span>
                  <p class="text-xl font-black text-slate-900">{{ businessData.phone }}</p>
                </div>
                <UButton
                  :to="phoneLink"
                  color="amber"
                  size="lg"
                  class="font-extrabold text-slate-950 rounded-xl shadow-xs"
                >
                  <template #leading>
                    <UIcon name="i-heroicons-phone" class="w-5 h-5" />
                  </template>
                  Call Electrician Now
                </UButton>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 sm:py-24 bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Section Header -->
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-amber-600 font-extrabold uppercase tracking-wider text-xs">What We Do</span>
            <h2 class="text-3xl sm:text-4xl font-black text-slate-900 tracking-tight">
              Our Comprehensive Electrical Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              From quick fan installations to deep wiring fault analysis, we handle all your household electrical needs with maximum safety and speed.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(service, index) in servicesList"
              :key="index"
              class="bg-white rounded-2xl p-8 border border-slate-200/90 shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-300 flex flex-col justify-between group"
            >
              <div class="space-y-4">
                
                <!-- Service Icon & Badge -->
                <div class="flex items-center justify-between">
                  <div class="w-14 h-14 rounded-2xl bg-amber-100 text-amber-700 flex items-center justify-center group-hover:bg-amber-500 group-hover:text-slate-950 transition-colors duration-300">
                    <UIcon :name="service.icon" class="w-7 h-7" />
                  </div>
                  <span class="text-xs font-bold px-3 py-1 rounded-full bg-slate-100 text-slate-700">
                    {{ service.badge }}
                  </span>
                </div>

                <!-- Service Title & Description -->
                <div>
                  <h3 class="text-xl font-bold text-slate-900 group-hover:text-amber-600 transition-colors">
                    {{ service.title }}
                  </h3>
                  <p class="text-slate-600 text-sm leading-relaxed mt-2">
                    {{ service.description }}
                  </p>
                </div>

                <!-- Bullet Points -->
                <ul class="space-y-2 pt-2 border-t border-slate-100 text-xs text-slate-700">
                  <li v-for="(feat, fIdx) in service.features" :key="fIdx" class="flex items-center gap-2">
                    <UIcon name="i-heroicons-check-circle" class="w-4 h-4 text-emerald-500 shrink-0" />
                    <span>{{ feat }}</span>
                  </li>
                </ul>
              </div>

              <!-- Service CTA Button -->
              <div class="pt-6 mt-6 border-t border-slate-100">
                <a
                  :href="phoneLink"
                  class="inline-flex items-center justify-between w-full text-sm font-bold text-slate-900 group-hover:text-amber-600 transition-colors"
                >
                  <span>Request This Service</span>
                  <UIcon name="i-heroicons-arrow-right" class="w-4 h-4 group-hover:translate-x-1 transition-transform" />
                </a>
              </div>
            </div>
          </div>

          <!-- Bottom Banner Callout -->
          <div class="mt-12 bg-slate-900 text-white p-8 rounded-3xl flex flex-col md:flex-row items-center justify-between gap-6 shadow-xl">
            <div class="space-y-2 text-center md:text-left">
              <span class="bg-amber-500 text-slate-950 text-xs font-bold px-3 py-1 rounded-full uppercase tracking-wider">
                Custom Electrical Need?
              </span>
              <h3 class="text-2xl font-extrabold">Have a specific electrical issue not listed above?</h3>
              <p class="text-slate-300 text-sm max-w-xl">
                Give us a call anytime! We perform custom fault diagnosis, main breaker replacements, and general wiring maintenance.
              </p>
            </div>
            <UButton
              :to="phoneLink"
              color="amber"
              size="xl"
              class="font-bold text-slate-950 px-8 py-3.5 rounded-xl shrink-0"
            >
              <template #leading>
                <UIcon name="i-heroicons-phone" class="w-5 h-5" />
              </template>
              Call {{ businessData.phone }}
            </UButton>
          </div>

        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-amber-600 font-extrabold uppercase tracking-wider text-xs">Why Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-black text-slate-900 tracking-tight">
              Why Residents Trust Khan Home Electrician
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              We stand out through prompt doorstep service, transparent communication, and uncompromised electrical safety.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="(item, idx) in whyChooseUs"
              :key="idx"
              class="bg-slate-50 p-6 rounded-2xl border border-slate-200/80 space-y-4 hover:border-amber-400 transition-colors"
            >
              <div class="w-12 h-12 rounded-xl bg-amber-400 text-slate-950 flex items-center justify-center font-bold text-xl shadow-xs">
                <UIcon :name="item.icon" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">{{ item.title }}</h3>
              <p class="text-sm text-slate-600 leading-relaxed">{{ item.desc }}</p>
            </div>
          </div>

        </div>
      </section>

      <!-- Image Gallery Section -->
      <section v-if="galleryImages.length > 0" class="py-16 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
            <div>
              <span class="text-amber-600 font-extrabold uppercase tracking-wider text-xs">Work Gallery</span>
              <h2 class="text-3xl font-black text-slate-900 tracking-tight">Photos & Work Showcase</h2>
            </div>
            <p class="text-slate-600 text-sm max-w-md">
              Real work images directly provided by Khan Home Electrician Services.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="group relative h-72 rounded-2xl overflow-hidden bg-slate-200 border border-slate-300 shadow-sm"
            >
              <img
                :src="img"
                :alt="`${businessData.title} Image ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
                loading="lazy"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/70 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end p-4">
                <span class="text-white text-xs font-bold uppercase tracking-wider bg-amber-500 text-slate-950 px-3 py-1 rounded-md">
                  Onsite Work Photo
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Section Header -->
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-amber-600 font-extrabold uppercase tracking-wider text-xs">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-black text-slate-900 tracking-tight">
              What Our Customers Say
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-400 text-xl">
                <UIcon name="i-heroicons-star-solid" class="w-6 h-6" v-for="i in 5" :key="i" />
              </div>
              <span class="text-xl font-extrabold text-slate-900">5.0 / 5.0 Rating</span>
              <span class="text-slate-500 text-sm font-medium">({{ businessData.review_count }} Reviews on Google)</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(review, index) in businessData.user_reviews"
              :key="index"
              class="bg-slate-50 p-6 rounded-2xl border border-slate-200/90 shadow-2xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                
                <!-- Stars & Source -->
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon name="i-heroicons-star-solid" class="w-4 h-4" v-for="i in review.Rating" :key="i" />
                  </div>
                  <span class="text-xs font-semibold text-slate-400 flex items-center gap-1">
                    <UIcon name="i-heroicons-check-circle" class="w-3.5 h-3.5 text-emerald-500" />
                    Google Review
                  </span>
                </div>

                <!-- Review Text -->
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>

              <!-- Reviewer Info -->
              <div class="flex items-center gap-3 pt-4 mt-4 border-t border-slate-200/60">
                <img
                  :src="review.ProfilePicture"
                  :alt="review.Name"
                  class="w-10 h-10 rounded-full object-cover border border-slate-300"
                />
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">{{ review.Name }}</h4>
                  <span class="text-xs text-slate-500">{{ review.When }}</span>
                </div>
              </div>

            </div>
          </div>

          <!-- Google Reviews Callout -->
          <div class="mt-12 text-center">
            <a
              :href="businessData.link"
              target="_blank"
              class="inline-flex items-center gap-2 text-sm font-bold text-slate-700 hover:text-amber-600 underline underline-offset-4"
            >
              <span>Read all 27 5-star reviews on Google Maps</span>
              <UIcon name="i-heroicons-arrow-top-right-on-square" class="w-4 h-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hours Text Left -->
            <div class="lg:col-span-6 space-y-6">
              <span class="bg-amber-500 text-slate-950 text-xs font-extrabold px-3 py-1 rounded-full uppercase tracking-wider">
                Non-Stop Service
              </span>
              <h2 class="text-3xl sm:text-4xl font-black tracking-tight">
                24 Hours a Day, 7 Days a Week
              </h2>
              <p class="text-slate-300 text-base sm:text-lg leading-relaxed">
                Electrical breakdowns happen without warning. That’s why Khan Home Electrician Services remains open and ready 24/7 across Soan Gardens Phase 1 and CBR Town Islamabad.
              </p>

              <div class="p-4 bg-slate-800/80 rounded-2xl border border-slate-700 space-y-2">
                <div class="flex items-center gap-2 text-amber-400 font-bold text-sm">
                  <UIcon name="i-heroicons-bolt" class="w-5 h-5 animate-pulse" />
                  <span>Late Night & Weekend Emergency Hotline</span>
                </div>
                <p class="text-xs text-slate-300">
                  Call anytime day or night for immediate technician dispatch.
                </p>
                <a :href="phoneLink" class="inline-block mt-2 font-black text-amber-400 text-lg hover:underline">
                  {{ businessData.phone }}
                </a>
              </div>
            </div>

            <!-- Hours Schedule Box Right -->
            <div class="lg:col-span-6">
              <div class="bg-slate-800 rounded-3xl p-6 sm:p-8 border border-slate-700 shadow-xl space-y-3">
                <h3 class="text-xl font-bold border-b border-slate-700 pb-4 flex items-center justify-between">
                  <span>Weekly Opening Hours</span>
                  <span class="text-xs font-bold text-emerald-400 bg-emerald-950/60 border border-emerald-800 px-2.5 py-1 rounded-full">
                    ● Open 24 Hours
                  </span>
                </h3>

                <div class="space-y-2 text-sm pt-2">
                  <div
                    v-for="day in daysOfWeek"
                    :key="day"
                    :class="[
                      'flex items-center justify-between p-3 rounded-xl transition-colors',
                      day === currentDayName ? 'bg-amber-500/20 text-amber-300 font-bold border border-amber-500/40' : 'text-slate-300 hover:bg-slate-700/50'
                    ]"
                  >
                    <div class="flex items-center gap-2">
                      <span>{{ day }}</span>
                      <span v-if="day === currentDayName" class="text-[10px] bg-amber-400 text-slate-950 px-2 py-0.5 rounded-full uppercase font-black">
                        Today
                      </span>
                    </div>
                    <span class="font-semibold text-emerald-400">Open 24 hours</span>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Location & Contact Section -->
      <section id="location" class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-amber-600 font-extrabold uppercase tracking-wider text-xs">Find & Contact Us</span>
            <h2 class="text-3xl sm:text-4xl font-black text-slate-900 tracking-tight">
              Get In Touch or Request Service
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Located in Soan Gardens CBR Town, Islamabad. Call us directly or get instant location directions.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact Info Box -->
            <div class="lg:col-span-5 space-y-6">
              
              <div class="bg-slate-50 p-6 sm:p-8 rounded-3xl border border-slate-200/90 shadow-xs space-y-6">
                
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-200 pb-4">
                  Contact & Location Details
                </h3>

                <!-- Phone -->
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-heroicons-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Phone Hotline</span>
                    <a :href="phoneLink" class="block text-xl font-black text-slate-900 hover:text-amber-600 transition-colors">
                      {{ businessData.phone }}
                    </a>
                    <span class="text-xs text-emerald-600 font-bold">24/7 Available for Calls</span>
                  </div>
                </div>

                <!-- Address -->
                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-heroicons-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Address</span>
                    <p class="text-sm font-bold text-slate-900 leading-snug">
                      {{ businessData.address }}
                    </p>
                    <p class="text-xs text-slate-500 mt-1">Plus Code: {{ businessData.plus_code }}</p>
                  </div>
                </div>

                <!-- Action Buttons -->
                <div class="space-y-3 pt-4 border-t border-slate-200">
                  <UButton
                    :to="phoneLink"
                    block
                    size="xl"
                    color="amber"
                    class="font-extrabold text-slate-950 py-3.5 rounded-xl shadow-md"
                  >
                    <template #leading>
                      <UIcon name="i-heroicons-phone" class="w-5 h-5" />
                    </template>
                    Call Electrician Now
                  </UButton>

                  <UButton
                    :to="mapsDirectionsLink"
                    target="_blank"
                    block
                    size="xl"
                    color="neutral"
                    variant="outline"
                    class="font-bold py-3.5 rounded-xl"
                  >
                    <template #leading>
                      <UIcon name="i-heroicons-arrow-top-right-on-square" class="w-5 h-5 text-amber-600" />
                    </template>
                    Open Google Maps Directions
                  </UButton>
                </div>

              </div>

            </div>

            <!-- Interactive Request Demo Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-6 sm:p-8 rounded-3xl border border-slate-200 shadow-lg space-y-6">
                <div>
                  <h3 class="text-2xl font-black text-slate-900">Request Doorstep Service</h3>
                  <p class="text-slate-600 text-sm mt-1">
                    Fill out the form below or call us directly for immediate service.
                  </p>
                </div>

                <!-- Success Message -->
                <div v-if="formSubmitted" class="p-6 bg-emerald-50 rounded-2xl border border-emerald-200 text-center space-y-3">
                  <div class="w-12 h-12 bg-emerald-500 text-white rounded-full flex items-center justify-center mx-auto">
                    <UIcon name="i-heroicons-check" class="w-6 h-6" />
                  </div>
                  <h4 class="text-lg font-bold text-emerald-950">Service Request Received!</h4>
                  <p class="text-sm text-emerald-800">
                    Thank you, {{ formState.name || 'valued customer' }}. For immediate 24/7 response, please call us directly at 
                    <a :href="phoneLink" class="font-bold underline">{{ businessData.phone }}</a>.
                  </p>
                  <UButton size="sm" color="emerald" variant="soft" @click="formSubmitted = false">
                    Submit Another Request
                  </UButton>
                </div>

                <!-- Service Form -->
                <form v-else @submit.prevent="handleFormSubmit" class="space-y-4">
                  <div>
                    <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Your Name
                    </label>
                    <input
                      v-model="formState.name"
                      type="text"
                      required
                      placeholder="e.g. Ali Ahmed"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-hidden text-sm"
                    />
                  </div>

                  <div>
                    <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number
                    </label>
                    <input
                      v-model="formState.phone"
                      type="tel"
                      required
                      placeholder="e.g. 0300 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-hidden text-sm"
                    />
                  </div>

                  <div>
                    <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Select Electrical Service Needed
                    </label>
                    <select
                      v-model="formState.service"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-hidden text-sm bg-white"
                    >
                      <option>Emergency Electrical Repair</option>
                      <option>Fan Installation / Dimmer Replacement</option>
                      <option>Electrical Fault Analysis</option>
                      <option>Switchboard & Breaker Wiring</option>
                      <option>Lighting & Appliance Setup</option>
                      <option>General Home Inspection</option>
                    </select>
                  </div>

                  <div>
                    <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1">
                      Issue Description / Address Details
                    </label>
                    <textarea
                      v-model="formState.message"
                      rows="3"
                      placeholder="Briefly describe your issue and house location in CBR Town / Soan Gardens..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-hidden text-sm"
                    ></textarea>
                  </div>

                  <UButton
                    type="submit"
                    block
                    size="xl"
                    color="amber"
                    class="font-extrabold text-slate-950 py-3.5 rounded-xl shadow-md"
                  >
                    Submit Service Request
                  </UButton>
                  <p class="text-xs text-center text-slate-500">
                    Need urgent help right now? Call <a :href="phoneLink" class="font-bold text-slate-900 underline">{{ businessData.phone }}</a> anytime.
                  </p>
                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-8 border-b border-slate-800">
          
          <!-- Column 1: Brand Info -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500 flex items-center justify-center text-slate-950 font-bold">
                <UIcon name="i-heroicons-bolt" class="w-6 h-6" />
              </div>
              <span class="text-lg font-black text-white">Khan Home Electrician Services</span>
            </div>
            <p class="text-slate-400 text-xs sm:text-sm max-w-sm leading-relaxed">
              24/7 doorstep electrician serving Soan Gardens, CBR Town, and nearby Islamabad areas. Dedicated to quick response, 5-star quality, and safe home electrical work.
            </p>
            <div class="flex items-center gap-2 text-xs font-bold text-amber-400">
              <UIcon name="i-heroicons-star-solid" class="w-4 h-4" />
              <span>Rated 5.0 Stars (27 Google Reviews)</span>
            </div>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="space-y-3">
            <h4 class="text-white font-bold text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-amber-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-amber-400 transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-amber-400 transition-colors">24/7 Opening Hours</a></li>
              <li><a href="#location" class="hover:text-amber-400 transition-colors">Location Map</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Info -->
          <div class="space-y-3">
            <h4 class="text-white font-bold text-sm uppercase tracking-wider">Contact</h4>
            <p class="text-xs text-slate-300">
              {{ businessData.address }}
            </p>
            <p class="text-xs font-bold text-amber-400">
              Phone: <a :href="phoneLink" class="underline">{{ businessData.phone }}</a>
            </p>
            <p class="text-xs text-emerald-400 font-semibold">
              Hours: Open 24 Hours (Mon - Sun)
            </p>
          </div>

        </div>

        <!-- Copyright Bottom -->
        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessData.title }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a :href="mapsDirectionsLink" target="_blank" class="hover:text-amber-400 transition-colors">Google Maps Listing</a>
            <span>•</span>
            <span>Soan Gardens CBR Town, Islamabad</span>
          </div>
        </div>

      </div>
    </footer>

    <!-- Fixed Floating Phone Button for Mobile -->
    <div class="fixed bottom-4 right-4 z-50 sm:hidden">
      <a
        :href="phoneLink"
        class="w-14 h-14 rounded-full bg-amber-500 text-slate-950 flex items-center justify-center shadow-2xl border-2 border-white animate-bounce"
        aria-label="Call Electrician Now"
      >
        <UIcon name="i-heroicons-phone" class="w-7 h-7" />
      </a>
    </div>

  </div>
</template>
