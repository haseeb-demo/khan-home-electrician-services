<script setup>
import { ref } from 'vue'

const business = {
  title: "Khan Home Electrician Services",
  category: "Electrician",
  phone: "+92 330 5617058",
  address: "D, Street 1 Block, Soan Gardens CBR Town, 44000, Pakistan",
  complete_address: {
    borough: "Soan Gardens Block B CBR Town",
    street: "D, Street 1 Block",
    city: "Islamabad",
    postal_code: "44000",
    country: "PK"
  },
  review_count: 27,
  review_rating: 5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdfgagfwJZFZF2pCixCX8byCWN6MxEP7xNd3zIgvYcfi5Bf-zDfaL0G20ZwsObLqXoba7OZTAcYFavboRqAzoY-IpM1T-fFEk5vQSgztqje_RW6RcvZ6GWHn3Afrou7hechKhwcs3dDUJ8=w408-h725-k-no",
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
  open_hours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  services: [
    { name: "Electrical Fault Analysis & Repair", description: "Quickly diagnosing and fixing power trips, faulty wiring, and short circuits." },
    { name: "Fan Installation & Repair", description: "Ceiling and wall fan installation, dimmer replacements, and maintenance." },
    { name: "Switch & Socket Services", description: "Replacing faulty switches, outlets, dimmers, and circuit breakers." },
    { name: "Onsite Emergency Support", description: "Prompt on-site troubleshooting and professional electrical services at your home." }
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

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} — Professional Electrician in Islamabad`,
  description: `Top-rated 24/7 electrician services in Soan Gardens CBR Town, Islamabad. Fast fault analysis, fan installation, wiring repairs, and professional onsite support.`,
  ogTitle: `${business.title}`,
  ogDescription: `Professional and reliable electrical services available 24 hours in Islamabad. Rated 5.0 stars by 27+ satisfied customers.`,
  ogImage: business.thumbnail,
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-slate-50 text-slate-900 font-sans selection:bg-amber-500 selection:text-white">
      
      <!-- Top Bar Notification / Quick Info -->
      <div class="bg-amber-600 text-white text-xs sm:text-sm py-2 px-4">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
          <div class="flex items-center gap-2 font-medium">
            <UIcon name="i-lucide-clock" class="w-4 h-4 shrink-0" />
            <span>Available 24 Hours, 7 Days a Week for Emergency & Scheduled Support</span>
          </div>
          <div class="flex items-center gap-4">
            <a :href="`tel:${business.phone}`" class="flex items-center gap-1.5 hover:underline font-semibold">
              <UIcon name="i-lucide-phone-call" class="w-4 h-4" />
              <span>{{ business.phone }}</span>
            </a>
          </div>
        </div>
      </div>

      <!-- Header / Navigation -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          
          <!-- Logo / Brand -->
          <a href="#" class="flex items-center gap-3 group">
            <div class="w-11 h-11 rounded-xl bg-amber-500 flex items-center justify-center text-white shadow-md shadow-amber-500/20 group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-zap" class="w-6 h-6 fill-white" />
            </div>
            <div>
              <span class="text-lg sm:text-xl font-bold text-slate-900 tracking-tight block leading-tight">Khan Home Electrician</span>
              <span class="text-xs font-semibold text-amber-600 uppercase tracking-widest">Professional Services</span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-amber-600 transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-amber-600 transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-amber-600 transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-amber-600 transition-colors">Contact</a>
          </nav>

          <!-- Header CTA -->
          <div class="hidden sm:flex items-center gap-4">
            <UButton
              :to="`tel:${business.phone}`"
              color="amber"
              variant="solid"
              size="lg"
              icon="i-lucide-phone"
              class="font-semibold shadow-sm"
            >
              Call Now
            </UButton>
          </div>

          <!-- Mobile Menu Toggle Button -->
          <div class="flex md:hidden items-center">
            <UButton
              color="neutral"
              variant="ghost"
              icon="i-lucide-menu"
              aria-label="Open Menu"
              @click="mobileMenuOpen = !mobileMenuOpen"
            />
          </div>

        </div>

        <!-- Mobile Dropdown Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3">
          <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-amber-600">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-amber-600">Services</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-amber-600">Reviews</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-slate-700 hover:text-amber-600">Contact</a>
          <div class="pt-2">
            <UButton
              :to="`tel:${business.phone}`"
              color="amber"
              block
              size="lg"
              icon="i-lucide-phone"
            >
              Call Now: {{ business.phone }}
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 lg:py-24 bg-gradient-to-b from-white to-amber-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 bg-amber-100 text-amber-800 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4 text-amber-600" />
                <span>Top-Rated Electrician in Islamabad</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.15]">
                Reliable & Expert <span class="text-amber-600">Electrician Services</span> in Soan Gardens
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed max-w-2xl mx-auto lg:mx-0">
                Prompt fault analysis, efficient switch & fan installations, and expert electrical maintenance delivered right to your doorstep. Available 24/7 for all your residential electrical needs.
              </p>

              <!-- Rating badge summary -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-1 bg-white px-4 py-2 rounded-xl shadow-sm border border-slate-200">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900 ml-1">5.0</span>
                  <span class="text-slate-500 text-sm ml-1">({+ business.review_count } verified reviews)</span>
                </div>

                <div class="flex items-center gap-2 text-sm font-medium text-slate-700 bg-amber-50 px-3 py-2 rounded-xl border border-amber-200">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-amber-600" />
                  <span>CBR Town, Islamabad</span>
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="amber"
                  variant="solid"
                  size="xl"
                  icon="i-lucide-phone-call"
                  class="w-full sm:w-auto font-semibold shadow-md shadow-amber-500/20 px-8"
                >
                  Call {{ business.phone }}
                </UButton>
                <UButton
                  to="#contact"
                  color="neutral"
                  variant="outline"
                  size="xl"
                  icon="i-lucide-map-pin"
                  class="w-full sm:w-auto font-semibold bg-white"
                >
                  Get Directions
                </UButton>
              </div>

            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative backdrop blob -->
                <div class="absolute -inset-2 bg-gradient-to-r from-amber-500 to-amber-300 rounded-3xl blur-xl opacity-30 animate-pulse"></div>
                
                <div class="relative rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-white aspect-[4/5]">
                  <img
                    :src="business.thumbnail"
                    :alt="business.title"
                    class="w-full h-full object-cover"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-slate-950/60 via-transparent to-transparent flex flex-col justify-end p-6 text-white">
                    <span class="text-xs uppercase tracking-widest text-amber-300 font-bold">Onsite Expert</span>
                    <span class="text-lg font-bold">Professional Tools & Prompt Arrival</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Trust & Highlights Section -->
      <section class="py-12 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 shadow-sm hover:border-amber-200 transition-colors">
              <div class="w-12 h-12 mx-auto mb-3 rounded-xl bg-amber-100 flex items-center justify-center text-amber-600">
                <UIcon name="i-lucide-star" class="w-6 h-6 fill-amber-500 text-amber-500" />
              </div>
              <h3 class="text-3xl font-extrabold text-slate-900">5.0 / 5</h3>
              <p class="text-sm font-medium text-slate-500 mt-1">Customer Rating</p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 shadow-sm hover:border-amber-200 transition-colors">
              <div class="w-12 h-12 mx-auto mb-3 rounded-xl bg-amber-100 flex items-center justify-center text-amber-600">
                <UIcon name="i-lucide-users" class="w-6 h-6" />
              </div>
              <h3 class="text-3xl font-extrabold text-slate-900">27+</h3>
              <p class="text-sm font-medium text-slate-500 mt-1">Verified Reviews</p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 shadow-sm hover:border-amber-200 transition-colors">
              <div class="w-12 h-12 mx-auto mb-3 rounded-xl bg-amber-100 flex items-center justify-center text-amber-600">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <h3 class="text-3xl font-extrabold text-slate-900">24/7</h3>
              <p class="text-sm font-medium text-slate-500 mt-1">Always Available</p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 shadow-sm hover:border-amber-200 transition-colors">
              <div class="w-12 h-12 mx-auto mb-3 rounded-xl bg-amber-100 flex items-center justify-center text-amber-600">
                <UIcon name="i-lucide-home" class="w-6 h-6" />
              </div>
              <h3 class="text-3xl font-extrabold text-slate-900">Onsite</h3>
              <p class="text-sm font-medium text-slate-500 mt-1">Doorstep Service</p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-amber-100 text-amber-800 px-3 py-1 rounded-md text-xs font-semibold uppercase tracking-wider">
                <span>About Khan Home Electrician</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Dedicated Electrical Professionals Providing Quality Workmanship
              </h2>

              <p class="text-slate-600 text-lg leading-relaxed">
                Based in Soan Gardens CBR Town, Islamabad, <strong class="text-slate-900">Khan Home Electrician Services</strong> delivers top-tier residential electrical troubleshooting, installations, and repairs. Whether you need a quick fan installation, fault analysis, or wiring replacement, our experienced electrician arrives promptly and works with precision.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                  <div class="w-8 h-8 rounded-lg bg-amber-100 text-amber-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Fast Response</h4>
                    <p class="text-xs text-slate-500 mt-0.5">Prompt arrival for urgent repairs.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
                  <div class="w-8 h-8 rounded-lg bg-amber-100 text-amber-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Wheelchair Accessible</h4>
                    <p class="text-xs text-slate-500 mt-0.5">Inclusive physical accessibility options.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="amber"
                  size="lg"
                  icon="i-lucide-phone-call"
                  class="font-semibold"
                >
                  Speak With Electrician
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div v-for="(img, idx) in business.images" :key="idx" class="rounded-2xl overflow-hidden shadow-lg border-2 border-white bg-white aspect-[9/16]">
                  <img :src="img.image" :alt="img.title" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" />
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold text-amber-600 uppercase tracking-widest bg-amber-50 px-3 py-1 rounded-full border border-amber-200">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Electrical Services We Offer</h2>
            <p class="text-slate-600 text-lg">Professional, safe, and efficient solutions for all your home electrical maintenance and installation requirements.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(service, idx) in business.services" :key="idx" class="bg-slate-50 rounded-2xl p-6 border border-slate-200 hover:border-amber-400 hover:shadow-xl transition-all duration-300 flex flex-col justify-between group">
              <div>
                <div class="w-12 h-12 rounded-xl bg-amber-500 text-white flex items-center justify-center mb-6 group-hover:scale-110 transition-transform shadow-md shadow-amber-500/20">
                  <UIcon name="i-lucide-zap" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-2">{{ service.name }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-200 flex items-center justify-between text-amber-600 font-semibold text-sm">
                <span>Available Onsite</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4 group-hover:translate-x-1 transition-transform" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 bg-amber-500 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-bold text-amber-950 uppercase tracking-widest bg-amber-400 px-3 py-1 rounded-md">Why Choose Khan Home Electrician</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white">
                Trusted by Homeowners Across Islamabad for Speed and Precision
              </h2>
              <p class="text-amber-100 text-lg leading-relaxed">
                From changing fan dimmers in minutes to accurate fault diagnosis and wiring setup, our customers consistently praise our professionalism, quick arrival times, and clean quality workmanship.
              </p>
              <div class="flex items-center gap-6 pt-2">
                <div>
                  <span class="text-4xl font-extrabold text-white block">27+</span>
                  <span class="text-amber-100 text-sm">5-Star Reviews</span>
                </div>
                <div class="h-10 w-px bg-amber-400"></div>
                <div>
                  <span class="text-4xl font-extrabold text-white block">24/7</span>
                  <span class="text-amber-100 text-sm">Always Ready</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-white rounded-3xl p-8 shadow-2xl text-slate-900 space-y-6">
              <h3 class="text-2xl font-bold text-slate-900">Service Highlights</h3>
              
              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-base">Quick Fault Analysis</h4>
                    <p class="text-sm text-slate-600">Accurately identify electrical issues without unnecessary delays.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-base">Rapid Response Time</h4>
                    <p class="text-sm text-slate-600">Arrives quickly when you need emergency electrical support.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-wrench" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-base">Professional Onsite Work</h4>
                    <p class="text-sm text-slate-600">Expert installation of fans, dimmers, switches, and fixtures.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="amber"
                  block
                  size="xl"
                  icon="i-lucide-phone-call"
                  class="font-semibold shadow-md"
                >
                  Call Now: {{ business.phone }}
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 lg:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold text-amber-600 uppercase tracking-widest bg-amber-100 px-3 py-1 rounded-full">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">What Our Customers Say</h2>
            <div class="flex items-center justify-center gap-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
              <span class="font-bold text-slate-900 text-lg">5.0 / 5.0</span>
              <span class="text-slate-500 text-sm">({{ business.review_count }} Google Reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, idx) in business.user_reviews" :key="idx" class="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400">{{ review.When }}</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed whitespace-pre-line">"{{ review.Description }}"</p>
              </div>
              
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-full bg-amber-500 text-white font-bold flex items-center justify-center text-sm shadow-inner">
                    {{ review.Name.charAt(0) }}
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">{{ review.Name }}</h4>
                    <span class="text-xs text-slate-500">Verified Google Reviewer</span>
                  </div>
                </div>
                <UIcon name="i-lucide-quote" class="w-6 h-6 text-slate-200" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-bold text-amber-600 uppercase tracking-widest bg-amber-50 px-3 py-1 rounded-md border border-amber-200">Schedule</span>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">Opening Hours</h2>
              <p class="text-slate-600">We are open 24 hours a day, 7 days a week for all emergency and scheduled electrical services.</p>

              <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200 space-y-3">
                <div v-for="(hours, day) in business.open_hours" :key="day" class="flex items-center justify-between py-2 border-b border-slate-200 last:border-b-0 text-sm">
                  <span class="font-semibold text-slate-900">{{ day }}</span>
                  <span class="font-medium text-amber-700 bg-amber-100 px-3 py-1 rounded-full text-xs">Open 24 hours</span>
                </div>
              </div>
            </div>

            <!-- Location & Contact info -->
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-bold text-amber-600 uppercase tracking-widest bg-amber-50 px-3 py-1 rounded-md border border-amber-200">Location</span>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">Visit & Contact Us</h2>
              <p class="text-slate-600">Get in touch directly or visit our office location in Islamabad.</p>

              <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200 space-y-6">
                
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Complete Address</h4>
                    <p class="text-slate-600 text-sm mt-1 leading-relaxed">{{ business.address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Phone Number</h4>
                    <a :href="`tel:${business.phone}`" class="text-amber-600 hover:underline font-semibold text-sm mt-1 block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-user" class="w-5 h-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Owner</h4>
                    <p class="text-slate-600 text-sm mt-1">{{ business.owner.name }}</p>
                  </div>
                </div>

                <div class="pt-4 flex flex-col sm:flex-row gap-4">
                  <UButton
                    :to="`tel:${business.phone}`"
                    color="amber"
                    block
                    size="lg"
                    icon="i-lucide-phone-call"
                    class="font-semibold"
                  >
                    Call Now
                  </UButton>
                  <UButton
                    :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.address)}`"
                    target="_blank"
                    color="neutral"
                    variant="outline"
                    block
                    size="lg"
                    icon="i-lucide-navigation"
                    class="font-semibold bg-white"
                  >
                    Get Directions
                  </UButton>
                </div>

              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
            
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-amber-500 flex items-center justify-center text-white shadow-md">
                  <UIcon name="i-lucide-zap" class="w-5 h-5 fill-white" />
                </div>
                <span class="text-lg font-bold text-white tracking-tight">Khan Home Electrician</span>
              </div>
              <p class="text-sm text-slate-400 leading-relaxed">
                Your trusted 24/7 residential electrical service provider in Soan Gardens CBR Town, Islamabad. Fast troubleshooting, fan installation, and wiring repair.
              </p>
            </div>

            <div class="space-y-4">
              <h4 class="text-white font-bold text-base">Quick Links</h4>
              <ul class="space-y-2 text-sm">
                <li><a href="#about" class="hover:text-amber-400 transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-amber-400 transition-colors">Services</a></li>
                <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Customer Reviews</a></li>
                <li><a href="#contact" class="hover:text-amber-400 transition-colors">Contact & Hours</a></li>
              </ul>
            </div>

            <div class="space-y-4">
              <h4 class="text-white font-bold text-base">Services Offered</h4>
              <ul class="space-y-2 text-sm">
                <li v-for="(service, idx) in business.services" :key="idx" class="text-slate-400">
                  {{ service.name }}
                </li>
              </ul>
            </div>

            <div class="space-y-4">
              <h4 class="text-white font-bold text-base">Contact Information</h4>
              <p class="text-sm text-slate-400">{{ business.address }}</p>
              <p class="text-sm font-semibold text-amber-400">
                <a :href="`tel:${business.phone}`" class="hover:underline">{{ business.phone }}</a>
              </p>
              <p class="text-xs text-slate-500">Available 24 Hours / 7 Days a Week</p>
            </div>

          </div>

          <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
            <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
            <p>Designed for professional excellence in Islamabad, Pakistan.</p>
          </div>
        </div>
      </footer>

    </div>
  </UApp>
</template>
