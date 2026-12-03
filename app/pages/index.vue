<script setup lang="ts">
import { ref, computed } from 'vue'

// Single Source of Truth Business Data
const business = {
  title: 'Khan Home Electrician Services',
  category: 'Electrician',
  categories: ['Electrician'],
  rating: 5,
  reviewCount: 27,
  phone: '+92 330 5617058',
  phoneFormatted: '+92 330 5617058',
  phoneRaw: 'tel:+923305617058',
  address: 'D, Street 1 Block, Soan Gardens CBR Town, 44000, Pakistan',
  completeAddress: {
    borough: 'Soan Gardens Block B CBR Town',
    street: 'D, Street 1 Block',
    city: 'Islamabad',
    postalCode: '44000',
    country: 'Pakistan'
  },
  coordinates: {
    lat: 33.560003,
    lng: 73.149548
  },
  mapsLink: 'https://www.google.com/maps/place/Khan+Home+Electrician+Services/data=!4m7!3m6!1s0x38dfed36750989fb:0x2a2e63e4ae9da153!8m2!3d33.560003!4d73.149548!16s%2Fg%2F11zxfddnjv!19sChIJ-4kJdTbt3zgRU6GdruRjLio?authuser=0&hl=en&g_ep=EgoyMDI2MTEzMC4wIJJjKgBIAVAD&rclk=1',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdfgagfwJZFZF2pCixCX8byCWN6MxEP7xNd3zIgvYcfi5Bf-zDfaL0G20ZwsObLqXoba7OZTAcYFavboRqAzoY-IpM1T-fFEk5vQSgztqje_RW6RcvZ6GWHn3Afrou7hechKhwcs3dDUJ8=w408-h725-k-no',
  images: [
    {
      title: 'All Electrician Services',
      image: 'https://lh3.googleusercontent.com/gps-cs-s/ANWiy9SgQBgdcgUX7g70vkpxBQ5rZPOGPbZW2Ry34J9o90_llXG99spOdBhakzljxHuTx-gh1_ctPTMFK33oPlBfVgy_N_X0T-2JEsHsWmVU4SNMAp3yRoaqsZm3KowwKbnqzeW9jcN4CF0MXU4=w224-h398-k-no'
    },
    {
      title: 'By Owner - Work Samples',
      image: 'https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TLSakpZEuYAnhAfxCgxRfl63-bNVKrj2XNlf_jTtIXQiGvm4lcKidWwVwyTFiGlnCluK2SRBPKaTqqWA5nPpImUt13AcFQigXjQPg-FtK4Lw1_whRvFNJpGknZB_Sxxh0WYo05a5vC2h9V=w224-h398-k-no'
    },
    {
      title: 'Work Demonstration Video',
      image: 'https://lh3.googleusercontent.com/gps-cs-s/ANWiy9QnAy3EC3KuYpOfZ97Qi_muX9z9WYSvry1-WG6ETWbxkpAVrnKCPHnpsgFpQ4DTTLtgUAD-yaENsGIV6Yur51lZFlARCQsuPKcfmwVUiJMjxE21cMlKZZNPccuWR-bq2FwwQdU7OLUfxrQQ=w224-h398-k-no'
    }
  ],
  openHours: [
    { day: 'Monday', hours: 'Open 24 hours' },
    { day: 'Tuesday', hours: 'Open 24 hours' },
    { day: 'Wednesday', hours: 'Open 24 hours' },
    { day: 'Thursday', hours: 'Open 24 hours' },
    { day: 'Friday', hours: 'Open 24 hours' },
    { day: 'Saturday', hours: 'Open 24 hours' },
    { day: 'Sunday', hours: 'Open 24 hours' }
  ],
  attributes: [
    { name: 'Onsite Services', description: 'Fast doorstep arrival for all residential electrical repairs & installations.' },
    { name: '24/7 Availability', description: 'Round-the-clock emergency electrical fault breakdown assistance.' },
    { name: 'Wheelchair Accessible', description: 'Accessible entrance and seating facilities at physical location.' }
  ],
  userReviews: [
    {
      name: 'Waheed Khan',
      rating: 5,
      when: 'a month ago',
      text: 'Amazing service and superb quality work. Keep up the great work, highly recommended👍',
      profilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJs-p4mwzKGMhN85GJMrZGsHZnEm7konhkeHBnt0WzvbYx2zA=s120-c-rp-mo-br100'
    },
    {
      name: 'Sam Wilson',
      rating: 5,
      when: '2 months ago',
      text: 'Amazing Experience. Satisfied and highly recommended',
      profilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJvyjKzv1aR4jERgqXfkAK5wdKiUxed2FMqzVCPILAxqqoeIw=s120-c-rp-mo-br100'
    },
    {
      name: 'Hashir Waheed',
      rating: 5,
      when: '2 months ago',
      text: 'Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended.',
      profilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJF7jYg-ENYNx19dGQ5-b_vX8URfW1YLCG3EfHR115WdFUeHg=s120-c-rp-mo-br100'
    },
    {
      name: 'Muhammad Khalid',
      rating: 5,
      when: '2 months ago',
      text: 'Good and hardworking electrician. Excellent service provider in town',
      profilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVdMGAEbihz3EwUoX6aSRlAXQQNXOYIoPe_40K_s2jmGyDaca0=s120-c-rp-mo-br100'
    },
    {
      name: 'Muhammad Sikandar',
      rating: 5,
      when: '4 weeks ago',
      text: 'Arrived quickly and good fault Analysis',
      profilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUukcJW4yHcjYcBzT9yBbIaWGkHqT5UAC-F3TgbqjUeynuZecSw=s120-c-rp-mo-br100'
    },
    {
      name: 'Allahbakhs Allahbakhs',
      rating: 5,
      when: '2 months ago',
      text: 'Good work 10mint fan installation',
      profilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKpXN8XeCaIIBayOvQvZB6mvNblnWgck7a438QUARYVjRgMFQ=s120-c-rp-mo-br100'
    },
    {
      name: 'Ahtisam Iqbal',
      rating: 5,
      when: 'a month ago',
      text: 'Great service',
      profilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVYh67kJzu67oD182P46MvQEciKTJ-llLCa9BcpClCMB_eidwat=s120-c-rp-mo-br100'
    },
    {
      name: 'Mubashir Iqbal',
      rating: 5,
      when: '2 months ago',
      text: 'Excellent services',
      profilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocK2iF9IXs8EQgmZczZ0GbSV2u8vQNnwzF_gtOZ1xrnplhJkaA=s120-c-rp-mo-br100'
    }
  ],
  services: [
    {
      title: 'Fan & Dimmer Installation',
      description: 'Quick 10-minute ceiling fan mounting, dimmer replacement, and speed control wiring.',
      icon: 'M13 10V3L4 14h7v7l9-11h-7z'
    },
    {
      title: 'Fault Analysis & Diagnostics',
      description: 'Rapid on-site detection of short circuits, trip breakers, and hidden wiring faults.',
      icon: 'M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z'
    },
    {
      title: '24/7 Emergency Repairs',
      description: 'Immediate response for power outages, burning switchboards, and electrical emergencies.',
      icon: 'M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z'
    },
    {
      title: 'Home Wiring & Switchboards',
      description: 'Professional socket upgrades, light fixture installations, and main breaker box wiring.',
      icon: 'M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10'
    },
    {
      title: 'Appliance Fitting & Testing',
      description: 'Safe connection and testing for home electrical appliances, water pumps, and UPS systems.',
      icon: 'M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z'
    },
    {
      title: 'Doorstep Onsite Service',
      description: 'Prompt technician visits directly to your CBR Town, Soan Gardens, or Islamabad residence.',
      icon: 'M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6'
    }
  ]
}

// State management
const mobileMenuOpen = ref(false)
const formSubmitted = ref(false)
const formData = ref({
  name: '',
  phone: '',
  service: 'General Inspection',
  address: '',
  notes: ''
})

// Current Day calculation
const currentDayName = computed(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  return days[new Date().getDay()]
})

// Form submit action
const handleContactSubmit = () => {
  if (!formData.value.name || !formData.value.phone) return
  formSubmitted.value = true
  setTimeout(() => {
    formSubmitted.value = false
    formData.value = {
      name: '',
      phone: '',
      service: 'General Inspection',
      address: '',
      notes: ''
    }
  }, 5000)
}

// SEO & Head Metadata
useSeoMeta({
  title: `${business.title} | 24/7 Home Electrician in Islamabad & CBR Town`,
  description: `Top-rated 5.0-star home electrician serving Soan Gardens, CBR Town, and Islamabad. 24/7 fast arrival for fan installation, fault analysis, switchboard wiring, and emergency repair.`,
  ogTitle: `${business.title} - 24/7 Professional Electrician`,
  ogDescription: `Need a reliable electrician fast? Khan Home Electrician Services offers 24/7 onsite doorstep electrical repairs in CBR Town, Soan Gardens & Islamabad. Rated 5.0 stars!`,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en' },
  link: [
    { rel: 'preconnect', href: 'https://lh3.googleusercontent.com' }
  ]
})
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-800 font-sans antialiased selection:bg-amber-100 selection:text-amber-900">
    
    <!-- TOP EMERGENCY ANNOUNCEMENT BAR -->
    <div class="bg-slate-900 text-slate-200 text-xs sm:text-sm py-2 px-4 border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
        <div class="flex items-center gap-2 text-center sm:text-left">
          <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30 animate-pulse">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 mr-1.5"></span>
            Open 24/7 Now
          </span>
          <span class="text-slate-300">Fast Doorstep Electrician Service in CBR Town & Soan Gardens</span>
        </div>
        <div class="flex items-center gap-4 text-xs">
          <a :href="business.phoneRaw" class="flex items-center gap-1.5 text-amber-400 hover:text-amber-300 font-semibold transition-colors">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
            <span>Emergency Call: {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- MAIN STICKY NAVIGATION HEADER -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          
          <!-- Brand Logo & Name -->
          <a href="#home" class="flex items-center gap-3 group">
            <div class="w-11 h-11 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center font-black text-xl shadow-md shadow-amber-500/20 group-hover:scale-105 transition-transform">
              <svg class="w-6 h-6 fill-current" viewBox="0 0 24 24">
                <path d="M13 10V3L4 14h7v7l9-11h-7z"/>
              </svg>
            </div>
            <div>
              <span class="block font-extrabold text-lg sm:text-xl text-slate-900 leading-tight group-hover:text-amber-600 transition-colors">
                Khan Home Electrician
              </span>
              <span class="block text-xs font-medium text-slate-500">
                24/7 Electrical Repairs & Installation
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Links -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-semibold text-slate-700">
            <a href="#about" class="hover:text-amber-600 transition-colors py-1">About Us</a>
            <a href="#services" class="hover:text-amber-600 transition-colors py-1">Services</a>
            <a href="#why-choose-us" class="hover:text-amber-600 transition-colors py-1">Why Us</a>
            <a href="#reviews" class="hover:text-amber-600 transition-colors py-1">Customer Reviews</a>
            <a href="#hours" class="hover:text-amber-600 transition-colors py-1">Hours</a>
            <a href="#contact" class="hover:text-amber-600 transition-colors py-1">Contact & Map</a>
          </nav>

          <!-- Call Action Button & Mobile Toggle -->
          <div class="flex items-center gap-3">
            <a
              :href="business.phoneRaw"
              class="hidden sm:inline-flex items-center gap-2 bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold px-5 py-2.5 rounded-xl shadow-sm hover:shadow-md transition-all active:scale-95 text-sm"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
              <span>Call Now</span>
            </a>

            <!-- Mobile Menu Toggle Button -->
            <button
              @click="mobileMenuOpen = !mobileMenuOpen"
              type="button"
              class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-none focus:ring-2 focus:ring-amber-500"
              aria-label="Toggle Menu"
            >
              <svg v-if="!mobileMenuOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
              <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-show="mobileMenuOpen" class="md:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-amber-50 hover:text-amber-600">About Us</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-amber-50 hover:text-amber-600">Services</a>
        <a @click="mobileMenuOpen = false" href="#why-choose-us" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-amber-50 hover:text-amber-600">Why Us</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-amber-50 hover:text-amber-600">Customer Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-amber-50 hover:text-amber-600">Opening Hours</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-amber-50 hover:text-amber-600">Contact & Directions</a>
        <div class="pt-2">
          <a
            :href="business.phoneRaw"
            class="w-full flex items-center justify-center gap-2 bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold py-3 rounded-xl shadow-sm text-base"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
            <span>Call {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- HERO SECTION -->
    <section id="home" class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28 bg-gradient-to-b from-white via-slate-50 to-slate-100 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
          
          <!-- Hero Text Content -->
          <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
            
            <!-- Category & Badge -->
            <div class="inline-flex items-center gap-2 bg-amber-50 border border-amber-200 text-amber-800 text-xs sm:text-sm font-semibold px-3.5 py-1.5 rounded-full shadow-xs">
              <svg class="w-4 h-4 text-amber-500" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg>
              <span>5.0 Star Rated Electrician in CBR Town & Soan Gardens</span>
            </div>

            <!-- Main Heading -->
            <h1 class="text-3xl sm:text-4xl lg:text-5xl font-black text-slate-900 tracking-tight leading-tight sm:leading-none">
              Fast, Reliable <span class="text-amber-500 underline decoration-amber-300 underline-offset-4">24/7 Home</span> Electrician Services
            </h1>

            <!-- Description -->
            <p class="text-base sm:text-lg text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
              Professional, prompt, and hardworking electrical solutions right at your doorstep. Specializing in rapid fault diagnosis, fan installations, switchboard repair, dimmer replacements, and complete residential electrical wiring.
            </p>

            <!-- Key Strengths List -->
            <div class="grid sm:grid-cols-3 gap-3 pt-2 text-left max-w-xl mx-auto lg:mx-0">
              <div class="flex items-center gap-2 bg-white p-3 rounded-xl border border-slate-200/80 shadow-xs">
                <div class="w-8 h-8 rounded-lg bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"/></svg>
                </div>
                <span class="text-xs font-bold text-slate-800">10-Min Fast Fan Fitting</span>
              </div>
              <div class="flex items-center gap-2 bg-white p-3 rounded-xl border border-slate-200/80 shadow-xs">
                <div class="w-8 h-8 rounded-lg bg-amber-100 text-amber-600 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
                </div>
                <span class="text-xs font-bold text-slate-800">Accurate Fault Analysis</span>
              </div>
              <div class="flex items-center gap-2 bg-white p-3 rounded-xl border border-slate-200/80 shadow-xs">
                <div class="w-8 h-8 rounded-lg bg-blue-100 text-blue-600 flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                </div>
                <span class="text-xs font-bold text-slate-800">Onsite Doorstep Visit</span>
              </div>
            </div>

            <!-- Action Buttons -->
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
              <a
                :href="business.phoneRaw"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-3 bg-amber-500 hover:bg-amber-600 text-slate-950 font-extrabold text-base px-8 py-4 rounded-xl shadow-lg shadow-amber-500/25 hover:shadow-amber-500/35 transition-all active:scale-98"
              >
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                <span>Call Electrician Now</span>
              </a>
              <a
                href="#contact"
                class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-100 text-slate-800 font-bold text-base px-6 py-4 rounded-xl border border-slate-300 shadow-xs transition-all"
              >
                <span>Book Onsite Visit</span>
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
              </a>
            </div>

            <!-- Rating & Trust Footer -->
            <div class="pt-4 flex items-center justify-center lg:justify-start gap-4 text-slate-600 text-sm">
              <div class="flex items-center text-amber-400">
                <svg v-for="i in 5" :key="i" class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                  <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                </svg>
              </div>
              <span class="font-bold text-slate-900">5.0 / 5.0</span>
              <span class="text-slate-400">|</span>
              <span>Based on <strong>{{ business.reviewCount }} Verified Google Reviews</strong></span>
            </div>

          </div>

          <!-- Hero Image & Card Preview -->
          <div class="lg:col-span-5 relative">
            <div class="relative mx-auto max-w-md lg:max-w-none">
              
              <!-- Decorative Backdrop Blur -->
              <div class="absolute -inset-2 bg-gradient-to-tr from-amber-400 to-amber-200 rounded-3xl blur-xl opacity-40"></div>

              <!-- Main Hero Image Box -->
              <div class="relative bg-white p-4 rounded-3xl border border-slate-200 shadow-xl overflow-hidden">
                <div class="relative h-96 rounded-2xl overflow-hidden bg-slate-100">
                  <img
                    :src="business.thumbnail"
                    :alt="business.title"
                    class="w-full h-full object-cover object-top hover:scale-105 transition-transform duration-500"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-slate-950/20 to-transparent"></div>
                  
                  <!-- Floating Status Tag -->
                  <div class="absolute top-4 left-4 bg-emerald-500 text-slate-950 font-black text-xs px-3 py-1.5 rounded-full shadow-md flex items-center gap-1.5">
                    <span class="w-2 h-2 rounded-full bg-white animate-ping"></span>
                    <span>24/7 EMERGENCY READY</span>
                  </div>

                  <!-- Overlay Content -->
                  <div class="absolute bottom-4 left-4 right-4 text-white p-4 bg-slate-900/80 backdrop-blur-md rounded-xl border border-white/10">
                    <p class="font-bold text-base text-amber-400 flex items-center gap-2">
                      <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                      <span>{{ business.completeAddress.borough }}</span>
                    </p>
                    <p class="text-xs text-slate-300 mt-1">
                      Serving D Street 1 Block, Soan Gardens, CBR Town, & Phase 1 Islamabad.
                    </p>
                  </div>
                </div>

                <!-- Quick Stats Footer -->
                <div class="mt-4 grid grid-cols-2 gap-3 text-center">
                  <div class="bg-slate-50 p-3 rounded-xl border border-slate-100">
                    <span class="block text-xs text-slate-500 font-medium">Customer Satisfaction</span>
                    <span class="block text-lg font-black text-amber-500">100% 5-Star</span>
                  </div>
                  <div class="bg-slate-50 p-3 rounded-xl border border-slate-100">
                    <span class="block text-xs text-slate-500 font-medium">Average Response</span>
                    <span class="block text-lg font-black text-slate-900">Immediate</span>
                  </div>
                </div>

              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- TRUST & HIGHLIGHTS BAR -->
    <section class="py-8 bg-slate-900 text-white border-b border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          
          <div class="space-y-1">
            <span class="block text-2xl sm:text-3xl font-black text-amber-400">24 / 7</span>
            <span class="text-xs sm:text-sm text-slate-300 font-medium">Always Open Every Day</span>
          </div>

          <div class="space-y-1">
            <span class="block text-2xl sm:text-3xl font-black text-amber-400">5.0 ★</span>
            <span class="text-xs sm:text-sm text-slate-300 font-medium">27 Verified Google Reviews</span>
          </div>

          <div class="space-y-1">
            <span class="block text-2xl sm:text-3xl font-black text-amber-400">10 Mins</span>
            <span class="text-xs sm:text-sm text-slate-300 font-medium">Fast Fan Installations</span>
          </div>

          <div class="space-y-1">
            <span class="block text-2xl sm:text-3xl font-black text-amber-400">Onsite</span>
            <span class="text-xs sm:text-sm text-slate-300 font-medium">Doorstep Visit Available</span>
          </div>

        </div>
      </div>
    </section>

    <!-- ABOUT SECTION -->
    <section id="about" class="py-16 sm:py-24 bg-white border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-2 gap-12 items-center">
          
          <!-- About Image Grid -->
          <div class="space-y-4">
            <div class="bg-amber-50 p-6 rounded-3xl border border-amber-200 space-y-4">
              <div class="flex items-center gap-4">
                <div class="w-12 h-12 rounded-2xl bg-amber-500 text-slate-950 flex items-center justify-center font-bold text-2xl">
                  ⚡
                </div>
                <div>
                  <h3 class="font-extrabold text-slate-900 text-lg">Local CBR Town & Soan Gardens Specialist</h3>
                  <p class="text-xs text-slate-600">Dedicated electrician committed to safety and precision work</p>
                </div>
              </div>
              <p class="text-sm text-slate-700 leading-relaxed">
                Khan Home Electrician Services provides trusted, honest, and expert electrical assistance for homeowners and residential properties across CBR Town Phase 1, Soan Gardens Block B, and Islamabad. From minor fan dimmer replacements to major electrical fault diagnostics, we ensure quick arrival and high quality workmanship.
              </p>
            </div>

            <!-- Attributes Cards -->
            <div class="grid sm:grid-cols-2 gap-4">
              <div v-for="(attr, idx) in business.attributes" :key="idx" class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                <div class="flex items-center gap-2 font-bold text-slate-900 text-sm mb-1">
                  <svg class="w-4 h-4 text-emerald-500 shrink-0" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/></svg>
                  <span>{{ attr.name }}</span>
                </div>
                <p class="text-xs text-slate-600">{{ attr.description }}</p>
              </div>
            </div>
          </div>

          <!-- About Text Content -->
          <div class="space-y-6">
            <div class="inline-flex items-center gap-2 text-amber-600 text-xs font-bold uppercase tracking-widest">
              <span>About Khan Electrician</span>
            </div>
            
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 leading-tight">
              Hardworking, Expert & Quick Doorstep Electrical Solutions
            </h2>

            <p class="text-slate-600 text-base leading-relaxed">
              When electrical issues occur, you need an electrician who arrives quickly, accurately diagnoses the fault, and resolves the problem without unnecessary delays or hidden fees. Khan Home Electrician Services has built a 100% 5-star reputation in town for speed, honesty, and reliable fault analysis.
            </p>

            <div class="space-y-3">
              <div class="flex items-start gap-3">
                <div class="mt-1 w-5 h-5 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center text-xs font-bold shrink-0">✓</div>
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">Rapid Arrival Guarantee</h4>
                  <p class="text-xs text-slate-600">Prompt responses for emergency calls across Soan Gardens & CBR Town.</p>
                </div>
              </div>

              <div class="flex items-start gap-3">
                <div class="mt-1 w-5 h-5 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center text-xs font-bold shrink-0">✓</div>
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">Professional Fault Analysis</h4>
                  <p class="text-xs text-slate-600">Troubleshooting trip switches, short circuits, and damaged dimmers with ease.</p>
                </div>
              </div>

              <div class="flex items-start gap-3">
                <div class="mt-1 w-5 h-5 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center text-xs font-bold shrink-0">✓</div>
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">10-Minute Fan & Light Fittings</h4>
                  <p class="text-xs text-slate-600">Fast and clean installation of ceiling fans, wall lamps, and dimmers.</p>
                </div>
              </div>
            </div>

            <!-- Call Out Box -->
            <div class="p-5 bg-slate-900 rounded-2xl text-white flex flex-col sm:flex-row items-center justify-between gap-4">
              <div>
                <span class="block text-xs text-amber-400 font-bold uppercase">Have an electrical issue right now?</span>
                <span class="block text-sm font-semibold">Available 24 hours daily for immediate service.</span>
              </div>
              <a :href="business.phoneRaw" class="shrink-0 bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-xs px-5 py-2.5 rounded-xl transition-all">
                Call {{ business.phone }}
              </a>
            </div>

          </div>

        </div>
      </div>
    </section>

    <!-- SERVICES SECTION -->
    <section id="services" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <!-- Section Header -->
        <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
          <div class="inline-flex items-center gap-2 text-amber-600 text-xs font-bold uppercase tracking-widest">
            <span>Our Expertise & Services</span>
          </div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">
            Complete Home Electrical Solutions
          </h2>
          <p class="text-slate-600 text-sm sm:text-base">
            Verified, high-quality electrical services designed for safety, efficiency, and instant peace of mind.
          </p>
        </div>

        <!-- Service Cards Grid -->
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div
            v-for="(service, idx) in business.services"
            :key="idx"
            class="bg-white p-8 rounded-3xl border border-slate-200/80 shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-300 group flex flex-col justify-between"
          >
            <div class="space-y-4">
              <div class="w-14 h-14 rounded-2xl bg-amber-50 text-amber-600 group-hover:bg-amber-500 group-hover:text-slate-950 flex items-center justify-center transition-colors">
                <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" :d="service.icon" />
                </svg>
              </div>

              <h3 class="text-xl font-bold text-slate-900 group-hover:text-amber-600 transition-colors">
                {{ service.title }}
              </h3>

              <p class="text-slate-600 text-sm leading-relaxed">
                {{ service.description }}
              </p>
            </div>

            <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between text-xs font-bold text-amber-600">
              <span>Onsite Visit Service</span>
              <a :href="business.phoneRaw" class="inline-flex items-center gap-1 hover:underline">
                <span>Book Service</span>
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg>
              </a>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- IMAGE GALLERY / SHOWCASE SECTION -->
    <section class="py-16 sm:py-24 bg-white border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
          <div class="space-y-2">
            <div class="text-amber-600 text-xs font-bold uppercase tracking-widest">Visual Portfolio</div>
            <h2 class="text-3xl font-extrabold text-slate-900">Work Demonstration & Photos</h2>
            <p class="text-slate-600 text-sm">Real work footage and business imagery provided by owner.</p>
          </div>
          <a :href="business.mapsLink" target="_blank" class="inline-flex items-center gap-2 text-sm font-bold text-amber-600 hover:text-amber-700">
            <span>View All Photos on Google Maps</span>
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
          </a>
        </div>

        <!-- Responsive Image Grid -->
        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="(img, idx) in business.images" :key="idx" class="group relative bg-slate-100 rounded-3xl overflow-hidden border border-slate-200 aspect-4/3 shadow-xs">
            <img
              :src="img.image"
              :alt="img.title"
              class="w-full h-full object-cover group-hover:scale-108 transition-transform duration-500"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-transparent to-transparent opacity-90 group-hover:opacity-100 transition-opacity"></div>
            <div class="absolute bottom-4 left-4 right-4 text-white">
              <span class="block text-xs font-semibold text-amber-400">Khan Electrician Work</span>
              <h4 class="font-bold text-sm text-white">{{ img.title }}</h4>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- WHY CHOOSE US -->
    <section id="why-choose-us" class="py-16 sm:py-24 bg-slate-900 text-white border-b border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-5 space-y-6">
            <div class="inline-flex items-center gap-2 text-amber-400 text-xs font-bold uppercase tracking-widest">
              <span>Why Hire Khan Electrician</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-white leading-tight">
              Top-Rated Electrician in CBR Town for a Reason
            </h2>
            <p class="text-slate-300 text-base leading-relaxed">
              We know electrical emergencies don't wait for convenient office hours. Our focus is delivering reliable, fast, and completely safe electrical work directly to your home.
            </p>

            <div class="pt-4">
              <a :href="business.phoneRaw" class="inline-flex items-center gap-3 bg-amber-500 hover:bg-amber-600 text-slate-950 font-extrabold px-6 py-3.5 rounded-xl shadow-lg transition-all">
                <span>Call +92 330 5617058</span>
              </a>
            </div>
          </div>

          <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
            
            <div class="bg-slate-800/80 border border-slate-700/80 p-6 rounded-2xl space-y-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                1
              </div>
              <h3 class="font-bold text-lg text-white">100% 5-Star Reputation</h3>
              <p class="text-xs text-slate-300">
                Backed by 27 verified 5-star customer reviews praising speed, work quality, and honesty.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700/80 p-6 rounded-2xl space-y-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                2
              </div>
              <h3 class="font-bold text-lg text-white">Open 24 Hours Daily</h3>
              <p class="text-xs text-slate-300">
                Ready to handle middle-of-the-night electrical breakdowns, tripped breakers, and urgent repairs.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700/80 p-6 rounded-2xl space-y-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                3
              </div>
              <h3 class="font-bold text-lg text-white">Fast Doorstep Arrival</h3>
              <p class="text-xs text-slate-300">
                Located right in CBR Town Block D, guaranteeing quick response times across Soan Gardens and Islamabad.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700/80 p-6 rounded-2xl space-y-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold">
                4
              </div>
              <h3 class="font-bold text-lg text-white">Fair & Honest Service</h3>
              <p class="text-xs text-slate-300">
                No hidden costs. Accurate fault diagnostic before starting any work on your electrical system.
              </p>
            </div>

          </div>

        </div>

      </div>
    </section>

    <!-- CUSTOMER REVIEWS SECTION -->
    <section id="reviews" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <!-- Header -->
        <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
          <div class="inline-flex items-center gap-2 text-amber-600 text-xs font-bold uppercase tracking-widest">
            <span>Verified Feedback</span>
          </div>
          <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">
            What Customers Say About Us
          </h2>
          <div class="flex items-center justify-center gap-2 text-amber-500 pt-1">
            <div class="flex">
              <svg v-for="i in 5" :key="i" class="w-6 h-6 fill-current" viewBox="0 0 24 24">
                <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
              </svg>
            </div>
            <span class="font-black text-slate-900 text-lg">5.0 / 5.0</span>
            <span class="text-slate-500 text-sm">({{ business.reviewCount }} Reviews on Google)</span>
          </div>
        </div>

        <!-- Reviews Grid -->
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
          <div
            v-for="(rev, idx) in business.userReviews"
            :key="idx"
            class="bg-white p-6 rounded-3xl border border-slate-200 shadow-xs flex flex-col justify-between hover:shadow-md transition-shadow"
          >
            <div class="space-y-4">
              <!-- Rating Stars & Source -->
              <div class="flex justify-between items-center">
                <div class="flex text-amber-400">
                  <svg v-for="s in rev.rating" :key="s" class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                    <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                  </svg>
                </div>
                <span class="text-xs text-slate-400 font-medium">{{ rev.when }}</span>
              </div>

              <!-- Review Text -->
              <p class="text-slate-700 text-sm leading-relaxed italic">
                "{{ rev.text }}"
              </p>
            </div>

            <!-- Author Info -->
            <div class="pt-4 mt-6 border-t border-slate-100 flex items-center gap-3">
              <img
                :src="rev.profilePicture"
                :alt="rev.name"
                class="w-9 h-9 rounded-full object-cover border border-slate-200"
                loading="lazy"
              />
              <div>
                <h4 class="font-bold text-slate-900 text-xs">{{ rev.name }}</h4>
                <span class="text-2xs text-emerald-600 font-semibold flex items-center gap-1">
                  <svg class="w-3 h-3 fill-current" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/></svg>
                  Verified Customer
                </span>
              </div>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- OPENING HOURS SECTION -->
    <section id="hours" class="py-16 sm:py-24 bg-white border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-4xl mx-auto bg-slate-900 text-white rounded-3xl p-8 sm:p-12 shadow-2xl border border-slate-800">
          
          <div class="grid lg:grid-cols-12 gap-8 items-center">
            
            <div class="lg:col-span-5 space-y-4 text-center lg:text-left">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-400 text-xs font-bold border border-emerald-500/30">
                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
                ALWAYS OPEN
              </span>
              <h2 class="text-3xl font-black text-white">Opening Hours</h2>
              <p class="text-slate-300 text-sm leading-relaxed">
                We operate 24 hours a day, 7 days a week, including weekends and public holidays. Call us anytime for emergency electrical visits.
              </p>
              <div class="pt-2">
                <a :href="business.phoneRaw" class="inline-flex items-center gap-2 bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold px-5 py-2.5 rounded-xl text-sm transition-all">
                  <span>Call Emergency Line</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 bg-slate-800/90 rounded-2xl p-6 border border-slate-700">
              <div class="space-y-3">
                <div
                  v-for="(item, idx) in business.openHours"
                  :key="idx"
                  class="flex justify-between items-center py-2 px-3 rounded-lg text-sm transition-colors"
                  :class="item.day === currentDayName ? 'bg-amber-500/20 text-amber-300 font-bold border border-amber-500/30' : 'text-slate-300 hover:bg-slate-700/50'"
                >
                  <span class="flex items-center gap-2">
                    <span v-if="item.day === currentDayName" class="w-2 h-2 rounded-full bg-amber-400"></span>
                    <span>{{ item.day }}</span>
                  </span>
                  <span class="font-semibold text-emerald-400">{{ item.hours }}</span>
                </div>
              </div>
            </div>

          </div>

        </div>
      </div>
    </section>

    <!-- LOCATION & CONTACT SECTION -->
    <section id="contact" class="py-16 sm:py-24 bg-slate-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid lg:grid-cols-12 gap-12">
          
          <!-- Contact Info & Directions -->
          <div class="lg:col-span-5 space-y-8">
            <div>
              <div class="text-amber-600 text-xs font-bold uppercase tracking-widest mb-2">Visit & Contact</div>
              <h2 class="text-3xl font-extrabold text-slate-900">Get In Touch</h2>
              <p class="text-slate-600 text-sm mt-2">
                Located conveniently in CBR Town, serving all nearby blocks, Soan Gardens, and Phase 1 Islamabad.
              </p>
            </div>

            <!-- Details Cards -->
            <div class="space-y-4">
              
              <!-- Address Box -->
              <div class="bg-white p-5 rounded-2xl border border-slate-200 flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0 mt-1">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">Business Address</h4>
                  <p class="text-xs text-slate-600 mt-1 leading-relaxed">{{ business.address }}</p>
                  <a :href="business.mapsLink" target="_blank" class="inline-flex items-center gap-1 text-xs font-bold text-amber-600 hover:underline mt-2">
                    <span>Open in Google Maps</span>
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
                  </a>
                </div>
              </div>

              <!-- Phone Box -->
              <div class="bg-white p-5 rounded-2xl border border-slate-200 flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0 mt-1">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">Direct Emergency Phone</h4>
                  <p class="text-xs text-slate-600 mt-1">Call or WhatsApp for immediate technician dispatch.</p>
                  <a :href="business.phoneRaw" class="inline-block font-extrabold text-amber-600 text-base mt-1 hover:underline">
                    {{ business.phone }}
                  </a>
                </div>
              </div>

              <!-- Hours Box -->
              <div class="bg-white p-5 rounded-2xl border border-slate-200 flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-blue-100 text-blue-600 flex items-center justify-center shrink-0 mt-1">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">Service Availability</h4>
                  <p class="text-xs text-slate-600 mt-1">Open 24 Hours / 7 Days a week</p>
                  <span class="text-xs font-semibold text-emerald-600">Active Onsite Response</span>
                </div>
              </div>

            </div>
          </div>

          <!-- Quick Request Booking Form -->
          <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-slate-200 shadow-xl">
            <h3 class="text-xl font-bold text-slate-900 mb-2">Request an Onsite Electrician Visit</h3>
            <p class="text-xs text-slate-500 mb-6">Fill out your details below and we will contact you immediately to confirm arrival.</p>

            <form @submit.prevent="handleContactSubmit" class="space-y-4">
              
              <div v-if="formSubmitted" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm font-medium">
                ✓ Thank you! Your request has been sent. We will call you back shortly.
              </div>

              <div class="grid sm:grid-cols-2 gap-4">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Your Full Name *</label>
                  <input
                    v-model="formData.name"
                    type="text"
                    required
                    placeholder="e.g. Waheed Khan"
                    class="w-full px-4 py-3 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-amber-500 bg-slate-50"
                  />
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Phone Number *</label>
                  <input
                    v-model="formData.phone"
                    type="tel"
                    required
                    placeholder="+92 300 0000000"
                    class="w-full px-4 py-3 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-amber-500 bg-slate-50"
                  />
                </div>
              </div>

              <div class="grid sm:grid-cols-2 gap-4">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Required Service</label>
                  <select
                    v-model="formData.service"
                    class="w-full px-4 py-3 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-amber-500 bg-slate-50"
                  >
                    <option>Fan & Dimmer Installation</option>
                    <option>Electrical Fault Analysis</option>
                    <option>24/7 Emergency Breakdown</option>
                    <option>Switchboard & Socket Fitting</option>
                    <option>General Inspection</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Your Address / Street</label>
                  <input
                    v-model="formData.address"
                    type="text"
                    placeholder="e.g. Street 1, CBR Town Phase 1"
                    class="w-full px-4 py-3 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-amber-500 bg-slate-50"
                  />
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Issue Description / Notes</label>
                <textarea
                  v-model="formData.notes"
                  rows="3"
                  placeholder="Describe the electrical issue (e.g. Fan dimmer stopped working, breaker tripping...)"
                  class="w-full px-4 py-3 text-sm rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-amber-500 bg-slate-50"
                ></textarea>
              </div>

              <button
                type="submit"
                class="w-full bg-amber-500 hover:bg-amber-600 text-slate-950 font-extrabold text-base py-4 rounded-xl shadow-md transition-all active:scale-98"
              >
                Submit Visit Request
              </button>
            </form>
          </div>

        </div>

      </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <div class="grid md:grid-cols-4 gap-8 pb-12 border-b border-slate-800">
          
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center font-black text-xl">
                ⚡
              </div>
              <span class="font-extrabold text-white text-xl">{{ business.title }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed max-w-sm">
              Your 24/7 dedicated local electrician in CBR Town, Soan Gardens, and Islamabad. Specializing in rapid doorstep visits, fan dimmer installations, and accurate fault diagnosis.
            </p>
            <div class="text-xs text-slate-400">
              Address: {{ business.address }}
            </div>
          </div>

          <div>
            <h4 class="font-bold text-white text-sm mb-4">Quick Links</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#home" class="hover:text-amber-400 transition-colors">Home</a></li>
              <li><a href="#about" class="hover:text-amber-400 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-amber-400 transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Google Reviews</a></li>
              <li><a href="#contact" class="hover:text-amber-400 transition-colors">Contact & Directions</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-white text-sm mb-4">Emergency Call</h4>
            <p class="text-xs text-slate-400 mb-3">Operating 24/7 every day of the week.</p>
            <a :href="business.phoneRaw" class="inline-block bg-amber-500 text-slate-950 font-bold text-xs px-4 py-2.5 rounded-lg">
              Call {{ business.phone }}
            </a>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row justify-between items-center text-xs text-slate-400 gap-4">
          <p>© 2026 {{ business.title }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a :href="business.mapsLink" target="_blank" class="hover:text-amber-400">Google Maps Profile</a>
          </div>
        </div>

      </div>
    </footer>

  </div>
</template>
