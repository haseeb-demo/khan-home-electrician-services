<script setup>
import { ref } from 'vue'

const business = {
  longitude: 73.149548,
  latitude: 33.560003,
  title: "Khan Home Electrician Services",
  category: "Electrician",
  address: "D, Street 1 Block, Soan Gardens CBR Town, 44000, Pakistan",
  phone: "+92 330 5617058",
  review_count: 27,
  review_rating: 5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdfgagfwJZFZF2pCixCX8byCWN6MxEP7xNd3zIgvYcfi5Bf-zDfaL0G20ZwsObLqXoba7OZTAcYFavboRqAzoY-IpM1T-fFEk5vQSgztqje_RW6RcvZ6GWHn3Afrou7hechKhwcs3dDUJ8=w408-h725-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  complete_address: {
    borough: "Soan Gardens Block B CBR Town",
    street: "D, Street 1 Block",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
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
  user_reviews: [
    {
      Name: "Waheed Khan",
      Rating: 5,
      Description: "Amazing service and superb quality work\nKeep up the great work, highly recommended👍",
      When: "a month ago"
    },
    {
      Name: "Sam Wilson",
      Rating: 5,
      Description: "Amazing Experience. Satisfied and highly recommended",
      When: "2 months ago"
    },
    {
      Name: "Hashir Waheed",
      Rating: 5,
      Description: "Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended.",
      When: "2 months ago"
    },
    {
      Name: "Muhammad Khalid",
      Rating: 5,
      Description: "Good and hardworking electrician. Excellent service provider in town",
      When: "2 months ago"
    },
    {
      Name: "Muhammad Sikandar",
      Rating: 5,
      Description: "Arrived quickly and good fault Analysis",
      When: "4 weeks ago"
    },
    {
      Name: "Allahbakhs Allahbakhs",
      Rating: 5,
      Description: "Good work 10mint fan installation",
      When: "2 months ago"
    }
  ]
}

useSeoMeta({
  title: `${business.title} - Professional Electrician in Islamabad`,
  description: `Top-rated 24/7 home electrician services in Soan Gardens CBR Town, Islamabad. Fast response, expert fault analysis, fan installation, wiring repairs and onsite electrical solutions.`,
  ogTitle: `${business.title}`,
  ogDescription: `Reliable and professional 24/7 electrical services in Islamabad. Rated 5.0 stars by local homeowners.`,
  ogImage: business.thumbnail
})

const mobileMenuOpen = ref(false)

const servicesList = [
  {
    title: "Onsite Electrical Repairs & Fault Diagnosis",
    description: "Quick and accurate troubleshooting for home electrical faults, circuit issues, and wiring maintenance.",
    icon: "i-lucide-zap"
  },
  {
    title: "Ceiling Fan & Dimmer Installation",
    description: "Professional installation and replacement of ceiling fans, switches, and precision fan dimmers in minutes.",
    icon: "i-lucide-fan"
  },
  {
    title: "24/7 Emergency Support",
    description: "Available round the clock for urgent residential electrical requirements across Soan Gardens and Islamabad.",
    icon: "i-lucide-clock"
  },
  {
    title: "General Residential Maintenance",
    description: "Expert handling of everyday household electrical fixtures, lighting, and general upkeep.",
    icon: "i-lucide-shield-check"
  }
]
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-slate-50 text-slate-800 font-sans selection:bg-amber-500 selection:text-white">
      
      <!-- Top Bar Notification -->
      <div class="bg-amber-500 text-slate-950 px-4 py-2 text-xs sm:text-sm font-medium text-center flex items-center justify-center gap-2 shadow-inner">
        <UIcon name="i-lucide-clock" class="w-4 h-4 shrink-0" />
        <span>Open 24 Hours Daily • Fast Onsite Response in Islamabad</span>
        <a :href="`tel:${business.phone}`" class="underline font-bold ml-2 hover:text-white transition-colors">Call Now</a>
      </div>

      <!-- Navigation / Header -->
      <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          
          <!-- Logo / Brand -->
          <a href="#" class="flex items-center gap-3 group">
            <div class="w-11 h-11 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center shadow-md shadow-amber-500/20 group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-zap" class="w-6 h-6 fill-current" />
            </div>
            <div>
              <span class="block font-bold text-lg sm:text-xl text-slate-900 tracking-tight leading-tight">Khan Home Electrician</span>
              <span class="block text-xs font-medium text-amber-600 uppercase tracking-widest">Services Islamabad</span>
            </div>
          </a>

          <!-- Desktop Navigation Links -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
            <a href="#about" class="hover:text-amber-600 transition-colors">About</a>
            <a href="#services" class="hover:text-amber-600 transition-colors">Services</a>
            <a href="#gallery" class="hover:text-amber-600 transition-colors">Gallery</a>
            <a href="#reviews" class="hover:text-amber-600 transition-colors">Reviews</a>
            <a href="#contact" class="hover:text-amber-600 transition-colors">Contact</a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a :href="`tel:${business.phone}`">
              <UButton 
                icon="i-lucide-phone-call" 
                color="amber" 
                variant="solid" 
                size="lg"
                class="font-semibold shadow-md shadow-amber-500/20 hover:shadow-lg hover:shadow-amber-500/30 transition-all"
              >
                {{ business.phone }}
              </UButton>
            </a>
          </div>

          <!-- Mobile Menu Toggle Button -->
          <div class="md:hidden flex items-center">
            <UButton 
              :icon="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" 
              color="neutral" 
              variant="ghost" 
              size="lg"
              aria-label="Toggle Menu"
              @click="mobileMenuOpen = !mobileMenuOpen"
            />
          </div>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-slate-200 px-6 py-6 space-y-4 shadow-xl">
          <nav class="flex flex-col space-y-3 font-medium text-slate-700">
            <a href="#about" class="py-2 border-b border-slate-100 hover:text-amber-600" @click="mobileMenuOpen = false">About</a>
            <a href="#services" class="py-2 border-b border-slate-100 hover:text-amber-600" @click="mobileMenuOpen = false">Services</a>
            <a href="#gallery" class="py-2 border-b border-slate-100 hover:text-amber-600" @click="mobileMenuOpen = false">Gallery</a>
            <a href="#reviews" class="py-2 border-b border-slate-100 hover:text-amber-600" @click="mobileMenuOpen = false">Reviews</a>
            <a href="#contact" class="py-2 border-b border-slate-100 hover:text-amber-600" @click="mobileMenuOpen = false">Contact</a>
          </nav>
          <div class="pt-2">
            <a :href="`tel:${business.phone}`" class="block w-full">
              <UButton icon="i-lucide-phone-call" color="amber" block size="lg">
                Call Now: {{ business.phone }}
              </UButton>
            </a>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-white via-amber-50/30 to-slate-50 py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Left Content -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-100/80 text-amber-900 text-xs sm:text-sm font-semibold border border-amber-200 shadow-sm mx-auto lg:mx-0">
                <UIcon name="i-lucide-award" class="w-4 h-4 text-amber-700" />
                <span>5.0 Star Rated Electrician in Islamabad (27+ Reviews)</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.15]">
                Professional <span class="text-amber-600 underline decoration-amber-300 decoration-wavy decoration-1">Electrician Services</span> in Islamabad
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed font-normal">
                Reliable 24/7 onsite electrical repairs, rapid fault diagnosis, and expert household installations across Soan Gardens and surrounding areas. Fast, professional, and trusted by homeowners.
              </p>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a :href="`tel:${business.phone}`" class="w-full sm:w-auto">
                  <UButton 
                    icon="i-lucide-phone-call" 
                    color="amber" 
                    size="xl" 
                    class="w-full sm:w-auto justify-center font-bold px-8 shadow-lg shadow-amber-500/25 hover:scale-[1.02] transition-transform"
                  >
                    Call {{ business.phone }}
                  </UButton>
                </a>
                <a href="#contact" class="w-full sm:w-auto">
                  <UButton 
                    icon="i-lucide-map-pin" 
                    color="neutral" 
                    variant="subtle" 
                    size="xl" 
                    class="w-full sm:w-auto justify-center font-semibold px-8"
                  >
                    Get Directions
                  </UButton>
                </a>
              </div>

              <!-- Quick Trust Badges -->
              <div class="pt-8 border-t border-slate-200/80 grid grid-cols-3 gap-4 max-w-lg mx-auto lg:mx-0">
                <div class="text-center lg:text-left">
                  <span class="block text-2xl font-black text-slate-900">5.0</span>
                  <span class="text-xs text-slate-500 font-medium">Google Rating</span>
                </div>
                <div class="text-center lg:text-left">
                  <span class="block text-2xl font-black text-slate-900">27+</span>
                  <span class="text-xs text-slate-500 font-medium">Verified Reviews</span>
                </div>
                <div class="text-center lg:text-left">
                  <span class="block text-2xl font-black text-slate-900">24/7</span>
                  <span class="text-xs text-slate-500 font-medium">Always Open</span>
                </div>
              </div>

            </div>

            <!-- Hero Right Image Card -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md">
                <!-- Background decorative blob -->
                <div class="absolute -inset-2 bg-gradient-to-tr from-amber-400 to-amber-200 rounded-3xl blur-lg opacity-40 -z-10 animate-pulse"></div>
                
                <div class="bg-white p-3 rounded-2xl shadow-xl border border-slate-100">
                  <img 
                    :src="business.thumbnail" 
                    :alt="business.title"
                    class="w-full h-[420px] object-cover rounded-xl shadow-inner"
                    loading="eager"
                  />
                  <div class="mt-4 p-4 bg-slate-50 rounded-xl flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="w-10 h-10 rounded-full bg-amber-500/20 text-amber-700 flex items-center justify-center">
                        <UIcon name="i-lucide-check-circle-2" class="w-6 h-6" />
                      </div>
                      <div>
                        <span class="block font-bold text-sm text-slate-900">Verified Expert Electrician</span>
                        <span class="block text-xs text-slate-500">Soan Gardens Block B, Islamabad</span>
                      </div>
                    </div>
                    <div class="flex items-center text-amber-500 gap-0.5">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Trust / Highlights Section -->
      <section class="py-12 bg-white border-y border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            
            <div class="p-6 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-amber-100 text-amber-700 shrink-0">
                <UIcon name="i-lucide-star" class="w-6 h-6 fill-current" />
              </div>
              <div>
                <h3 class="font-bold text-slate-900 text-base">5.0 Star Rating</h3>
                <p class="text-sm text-slate-600 mt-1">Based on 27 enthusiastic customer reviews on Google.</p>
              </div>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-amber-100 text-amber-700 shrink-0">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div>
                <h3 class="font-bold text-slate-900 text-base">Open 24 Hours</h3>
                <p class="text-sm text-slate-600 mt-1">Available round the clock for emergencies and scheduled repairs.</p>
              </div>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-amber-100 text-amber-700 shrink-0">
                <UIcon name="i-lucide-wrench" class="w-6 h-6" />
              </div>
              <div>
                <h3 class="font-bold text-slate-900 text-base">Onsite Services</h3>
                <p class="text-sm text-slate-600 mt-1">Prompt arrival at your doorstep in Islamabad for quick fault diagnosis.</p>
              </div>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-4">
              <div class="p-3 rounded-xl bg-amber-100 text-amber-700 shrink-0">
                <UIcon name="i-lucide-accessibility" class="w-6 h-6" />
              </div>
              <div>
                <h3 class="font-bold text-slate-900 text-base">Accessible & Inclusive</h3>
                <p class="text-sm text-slate-600 mt-1">Wheelchair accessible entrance and seating options provided.</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold tracking-wide uppercase">
                About The Business
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Trusted Residential Electrician in Soan Gardens, Islamabad
              </h2>
              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                Khan Home Electrician Services provides professional, prompt, and dependable electrical solutions right at your doorstep. Whether you need a simple ceiling fan dimmer replacement, fixture installation, or complex fault analysis, our experienced team ensures top-quality workmanship with utmost safety.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Known across CBR Town and surrounding Islamabad neighborhoods for fast response times and diligent work ethics, we take pride in solving your electrical issues efficiently and affordably.
              </p>

              <div class="grid grid-cols-2 gap-4 pt-2">
                <div class="flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-amber-500"></div>
                  <span class="text-sm font-semibold text-slate-800">Fast Fault Diagnosis</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-amber-500"></div>
                  <span class="text-sm font-semibold text-slate-800">Quick Fan Installation</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-amber-500"></div>
                  <span class="text-sm font-semibold text-slate-800">Professional Quality Work</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-2 h-2 rounded-full bg-amber-500"></div>
                  <span class="text-sm font-semibold text-slate-800">24/7 Availability</span>
                </div>
              </div>

              <div class="pt-4">
                <a :href="`tel:${business.phone}`">
                  <UButton icon="i-lucide-phone" color="amber" size="lg" class="font-bold">
                    Book Service Now
                  </UButton>
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <img 
                    v-if="business.images && business.images[0]" 
                    :src="business.images[0].image" 
                    alt="Electrician Work 1"
                    class="w-full h-64 object-cover rounded-2xl shadow-lg border border-slate-200"
                    loading="lazy"
                  />
                  <div class="p-6 bg-amber-500 text-slate-950 rounded-2xl shadow-md">
                    <span class="block text-3xl font-black">27+</span>
                    <span class="block text-sm font-medium mt-1">Satisfied 5-Star Reviews</span>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="p-6 bg-white text-slate-900 rounded-2xl shadow-md border border-slate-100">
                    <span class="block text-3xl font-black text-amber-600">24/7</span>
                    <span class="block text-sm font-medium text-slate-600 mt-1">Available Everyday</span>
                  </div>
                  <img 
                    v-if="business.images && business.images[1]" 
                    :src="business.images[1].image" 
                    alt="Electrician Work 2"
                    class="w-full h-64 object-cover rounded-2xl shadow-lg border border-slate-200"
                    loading="lazy"
                  />
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold tracking-wide uppercase">
              Our Expertise
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Professional Electrical Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Reliable, safe, and efficient residential electrical solutions tailored to your home needs.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, index) in servicesList" 
              :key="index"
              class="bg-slate-50 p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md hover:border-amber-200 transition-all flex flex-col justify-between group"
            >
              <div>
                <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center mb-6 group-hover:bg-amber-500 group-hover:text-slate-950 transition-colors">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold text-amber-700 uppercase tracking-wider">Available Onsite</span>
                <a :href="`tel:${business.phone}`" class="text-xs font-bold text-slate-900 hover:text-amber-600 flex items-center gap-1">
                  Book Now <UIcon name="i-lucide-arrow-right" class="w-3.5 h-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Image Gallery Section -->
      <section id="gallery" v-if="business.images && business.images.length > 0" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold tracking-wide uppercase">
              Photo Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Work & Service Gallery
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              A glimpse of our professional electrical work and onsite service delivery in Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in business.images" 
              :key="idx"
              class="group relative overflow-hidden rounded-2xl bg-white shadow-md border border-slate-200 aspect-[9/16] sm:aspect-[4/5]"
            >
              <img 
                :src="img.image" 
                :alt="img.title || 'Electrician work'" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/70 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <span class="text-white font-medium text-sm bg-slate-900/60 backdrop-blur-md px-3 py-1.5 rounded-lg border border-white/10">
                  {{ img.title || 'Electrical Service' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold tracking-wide uppercase">
                Why Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Quality Work & Reliable Speed
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                When you face electrical issues at home, you need someone who arrives quickly, analyses the fault accurately, and fixes it safely without hassle. Here is why homeowners across Islamabad trust Khan Home Electrician:
              </p>
              
              <div class="space-y-4">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <div class="w-8 h-8 rounded-lg bg-amber-500 text-slate-950 flex items-center justify-center shrink-0 font-bold mt-0.5">
                    ✓
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-base">Quick Arrival & Fault Analysis</h4>
                    <p class="text-sm text-slate-600 mt-0.5">Prompt response to your call with thorough and correct troubleshooting.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <div class="w-8 h-8 rounded-lg bg-amber-500 text-slate-950 flex items-center justify-center shrink-0 font-bold mt-0.5">
                    ✓
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-base">Superb Quality Workmanship</h4>
                    <p class="text-sm text-slate-600 mt-0.5">From fan installations to dimmer replacements, every job is done with precision.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-100">
                  <div class="w-8 h-8 rounded-lg bg-amber-500 text-slate-950 flex items-center justify-center shrink-0 font-bold mt-0.5">
                    ✓
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-base">24/7 Round-the-Clock Service</h4>
                    <p class="text-sm text-slate-600 mt-0.5">Electrical emergencies don't wait for business hours. Neither do we.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-amber-500/10 p-8 sm:p-12 rounded-3xl border border-amber-200">
              <div class="space-y-6">
                <div class="flex items-center gap-2 text-amber-600">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-6 h-6 fill-current" />
                </div>
                <blockquote class="text-xl sm:text-2xl font-bold text-slate-900 leading-snug">
                  "Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended."
                </blockquote>
                <div class="flex items-center gap-4 pt-4 border-t border-amber-200">
                  <div class="w-12 h-12 rounded-full bg-amber-500 text-slate-950 font-bold text-lg flex items-center justify-center">
                    HW
                  </div>
                  <div>
                    <span class="block font-bold text-slate-900">Hashir Waheed</span>
                    <span class="block text-xs text-slate-600">Google Reviewer • 2 months ago</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials Section -->
      <section id="reviews" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold tracking-wide uppercase">
                Customer Reviews
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                What Our Clients Say
              </h2>
              <p class="text-slate-600 text-base">
                Read genuine reviews from homeowners in Islamabad who experienced our electrical services.
              </p>
            </div>
            
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-6 shrink-0">
              <div class="text-center">
                <span class="block text-4xl font-black text-slate-900">5.0</span>
                <div class="flex items-center text-amber-500 gap-0.5 mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
              </div>
              <div class="border-l border-slate-200 pl-6">
                <span class="block text-sm font-bold text-slate-900">27 Verified Reviews</span>
                <span class="block text-xs text-slate-500 mt-0.5">100% 5-Star Rating on Google</span>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(review, index) in business.user_reviews" 
              :key="index"
              class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500 gap-0.5">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ review.When }}</span>
                </div>
                <p class="text-slate-700 text-base leading-relaxed italic">
                  "{{ review.Description }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-amber-500/20 text-amber-700 font-bold flex items-center justify-center text-sm">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <h4 class="font-bold text-slate-900 text-sm">{{ review.Name }}</h4>
                  <span class="text-xs text-slate-500">Google Local Reviewer</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="contact" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold tracking-wide uppercase">
              Visit Us & Hours
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Hours & Location
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              We are available round the clock to serve you across Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            
            <!-- Opening Hours Card -->
            <div class="lg:col-span-6 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-12 h-12 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center font-bold">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-2xl font-bold text-slate-900">Opening Hours</h3>
                    <span class="text-sm font-medium text-amber-700">Open 24 Hours Every Day</span>
                  </div>
                </div>

                <div class="space-y-3">
                  <div 
                    v-for="(hours, day) in business.open_hours" 
                    :key="day"
                    class="flex items-center justify-between py-3 border-b border-slate-200/80 text-sm"
                  >
                    <span class="font-bold text-slate-800">{{ day }}</span>
                    <span class="font-semibold text-amber-700 bg-amber-100 px-3 py-1 rounded-full text-xs">
                      {{ hours[0] }}
                    </span>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-slate-200">
                <a :href="`tel:${business.phone}`" class="block">
                  <UButton icon="i-lucide-phone-call" color="amber" block size="xl" class="font-bold">
                    Call {{ business.phone }}
                  </UButton>
                </a>
              </div>
            </div>

            <!-- Location & Map Preview Card -->
            <div class="lg:col-span-6 bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200 flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-12 h-12 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center font-bold">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-2xl font-bold text-slate-900">Our Location</h3>
                    <span class="text-sm font-medium text-slate-600">Islamabad, Pakistan</span>
                  </div>
                </div>

                <div class="space-y-4">
                  <div class="p-4 bg-white rounded-2xl border border-slate-200 shadow-sm flex items-start gap-3">
                    <UIcon name="i-lucide-navigation" class="w-5 h-5 text-amber-600 mt-1 shrink-0" />
                    <div>
                      <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Complete Address</span>
                      <p class="text-slate-800 font-medium text-base mt-1">{{ business.address }}</p>
                    </div>
                  </div>

                  <div class="p-4 bg-white rounded-2xl border border-slate-200 shadow-sm flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-amber-600 shrink-0" />
                    <div>
                      <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Phone Number</span>
                      <a :href="`tel:${business.phone}`" class="text-slate-800 font-bold text-base hover:text-amber-600 transition-colors mt-0.5 block">
                        {{ business.phone }}
                      </a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-slate-200">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${business.latitude},${business.longitude}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="block"
                >
                  <UButton icon="i-lucide-map" color="neutral" variant="solid" block size="xl" class="font-bold">
                    Get Directions on Google Maps
                  </UButton>
                </a>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Contact / Final CTA Section -->
      <section class="py-20 bg-slate-900 text-white relative overflow-hidden">
        <div class="absolute inset-0 bg-[radial-gradient(#f59e0b_1px,transparent_1px)] [background-size:16px_16px] opacity-10"></div>
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10 space-y-8">
          
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-500/20 text-amber-400 text-xs sm:text-sm font-semibold border border-amber-500/30">
            <UIcon name="i-lucide-zap" class="w-4 h-4" />
            <span>24/7 Onsite Electrical Services</span>
          </div>

          <h2 class="text-3xl sm:text-5xl font-black tracking-tight leading-tight">
            Need an Electrician Right Now in Islamabad?
          </h2>

          <p class="text-slate-300 text-lg sm:text-xl max-w-2xl mx-auto">
            Fast response, reliable fault analysis, and expert repairs across Soan Gardens and surrounding areas. Call us anytime!
          </p>

          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
            <a :href="`tel:${business.phone}`" class="w-full sm:w-auto">
              <UButton 
                icon="i-lucide-phone-call" 
                color="amber" 
                size="xl" 
                class="w-full sm:w-auto justify-center font-bold px-10 text-slate-950 shadow-lg shadow-amber-500/30 hover:scale-105 transition-transform"
              >
                Call {{ business.phone }}
              </UButton>
            </a>
            <a 
              :href="`https://www.google.com/maps/search/?api=1&query=${business.latitude},${business.longitude}`" 
              target="_blank" 
              rel="noopener noreferrer"
              class="w-full sm:w-auto"
            >
              <UButton 
                icon="i-lucide-map-pin" 
                color="neutral" 
                variant="subtle" 
                size="xl" 
                class="w-full sm:w-auto justify-center font-semibold px-8 bg-slate-800 text-white hover:bg-slate-700 border border-slate-700"
              >
                View Location
              </UButton>
            </a>
          </div>

        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-slate-800/80">
            
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-amber-500 text-slate-950 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-zap" class="w-5 h-5" />
                </div>
                <span class="font-bold text-lg text-white tracking-tight">Khan Home Electrician</span>
              </div>
              <p class="text-sm text-slate-400 leading-relaxed">
                Professional 24/7 residential electrician services in Soan Gardens CBR Town, Islamabad. Fast fault diagnosis and quality work.
              </p>
            </div>

            <div class="space-y-4">
              <h4 class="font-bold text-white text-base">Quick Links</h4>
              <ul class="space-y-2 text-sm">
                <li><a href="#about" class="hover:text-amber-400 transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-amber-400 transition-colors">Services</a></li>
                <li><a href="#gallery" class="hover:text-amber-400 transition-colors">Gallery</a></li>
                <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Customer Reviews</a></li>
                <li><a href="#contact" class="hover:text-amber-400 transition-colors">Contact & Hours</a></li>
              </ul>
            </div>

            <div class="space-y-4">
              <h4 class="font-bold text-white text-base">Contact Information</h4>
              <ul class="space-y-3 text-sm">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-amber-500 shrink-0 mt-1" />
                  <span>{{ business.address }}</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-amber-500 shrink-0" />
                  <a :href="`tel:${business.phone}`" class="hover:text-amber-400 transition-colors font-semibold">{{ business.phone }}</a>
                </li>
              </ul>
            </div>

            <div class="space-y-4">
              <h4 class="font-bold text-white text-base">Working Hours</h4>
              <p class="text-sm text-slate-300">Open 24 hours daily, including weekends and holidays for emergency electrical needs.</p>
              <div class="pt-2">
                <a :href="`tel:${business.phone}`">
                  <UButton icon="i-lucide-phone-call" color="amber" size="md" block class="font-bold text-slate-950">
                    Call {{ business.phone }}
                  </UButton>
                </a>
              </div>
            </div>

          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
            <p>© {{ new Date().getFullYear() }} Khan Home Electrician Services. All rights reserved.</p>
            <p>Designed with professional standards for Islamabad homeowners.</p>
          </div>
        </div>
      </footer>

    </div>
  </UApp>
</template>
