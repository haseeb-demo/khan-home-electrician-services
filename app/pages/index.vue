<script setup>
import { ref } from 'vue'

const business = {
  longitude: 73.149548,
  latitude: 33.560003,
  title: "Khan Home Electrician Services",
  category: "Electrician",
  categories: ["Electrician"],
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
  owner: {
    name: "Khan Home Electrician Services (Owner)",
    link: "https://www.google.com/maps/contrib/117742329965265522461"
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
  user_reviews: [
    {
      Name: "Waheed Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJs-p4mwzKGMhN85GJMrZGsHZnEm7konhkeHBnt0WzvbYx2zA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing service and superb quality work\nKeep up the great work, highly recommended👍",
      When: "a month ago"
    },
    {
      Name: "Sam Wilson",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJvyjKzv1aR4jERgqXfkAK5wdKiUxed2FMqzVCPILAxqqoeIw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing Experience. Satisfied and highly recommended",
      When: "2 months ago"
    },
    {
      Name: "Hashir Waheed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJF7jYg-ENYNx19dGQ5-b_vX8URfW1YLCG3EfHR115WdFUeHg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended.",
      When: "2 months ago"
    },
    {
      Name: "Muhammad Khalid",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVdMGAEbihz3EwUoX6aSRlAXQQNXOYIoPe_40K_s2jmGyDaca0=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good and hardworking electrician. Excellent service provider in town",
      When: "2 months ago"
    },
    {
      Name: "Muhammad Sikandar",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUukcJW4yHcjYcBzT9yBbIaWGkHqT5UAC-F3TgbqjUeynuZecSw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Arrived quickly and good fault Analysis",
      When: "4 weeks ago"
    },
    {
      Name: "Allahbakhs Allahbakhs",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKpXN8XeCaIIBayOvQvZB6mvNblnWgck7a438QUARYVjRgMFQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good work 10mint fan installation",
      When: "2 months ago"
    }
  ]
}

const mobileMenuOpen = ref(false)

const servicesList = [
  {
    title: "Fault Diagnosis & Repairs",
    description: "Rapid troubleshooting and expert electrical fault analysis for home circuits, switches, and distribution boards.",
    icon: "i-lucide-zap"
  },
  {
    title: "Fan & Fixture Installation",
    description: "Fast, precise ceiling fan setup, dimmer replacements, lighting fixtures, and decorative installations.",
    icon: "i-lucide-fan"
  },
  {
    title: "Onsite Electrical Services",
    description: "Professional doorstep electrical support across Soan Gardens and Islamabad with prompt arrival times.",
    icon: "i-lucide-wrench"
  },
  {
    title: "General Maintenance",
    description: "Routine checkups, wiring adjustments, and preventative care to keep your household safe and powered.",
    icon: "i-lucide-shield-check"
  }
]

const highlights = [
  { title: "24/7 Availability", description: "Open 24 hours every day of the week for your emergency needs.", icon: "i-lucide-clock" },
  { title: "Top Rated Experts", description: "5.0 star average rating from 27+ verified local customer reviews.", icon: "i-lucide-star" },
  { title: "Rapid Response", description: "Prompt arrival and efficient troubleshooting right at your doorstep.", icon: "i-lucide-timer" },
  { title: "Onsite Professionalism", description: "Certified doorstep services ensuring safety, quality, and durability.", icon: "i-lucide-home" }
]

useSeoMeta({
  title: `${business.title} — Professional ${business.category} in Islamabad`,
  description: `Professional electrician services in Soan Gardens, Islamabad. Available 24 hours for repairs, installations, and maintenance. Call +92 330 5617058.`,
  ogTitle: `${business.title} — Professional ${business.category}`,
  ogDescription: `Reliable 24/7 electrician services in Islamabad. Rated 5.0 stars by local clients.`,
  ogImage: business.thumbnail,
  canonical: 'https://www.google.com/maps/place/Khan+Home+Electrician+Services/data=!4m7!3m6!1s0x38dfed36750989fb:0x2a2e63e4ae9da153!8m2!3d33.560003!4d73.149548'
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-neutral-50 text-neutral-900 font-sans selection:bg-amber-500 selection:text-white">
      
      <!-- Sticky Navigation -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <a href="#" class="flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-xl bg-amber-500 text-white flex items-center justify-center shadow-md shadow-amber-500/20 group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-zap" class="w-6 h-6" />
            </div>
            <div>
              <span class="font-bold text-lg tracking-tight text-neutral-900 block leading-none">Khan Home</span>
              <span class="text-xs font-medium text-amber-600 tracking-wider uppercase">Electrician Services</span>
            </div>
          </a>

          <!-- Desktop Nav Links -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
            <a href="#about" class="hover:text-amber-600 transition-colors">About</a>
            <a href="#services" class="hover:text-amber-600 transition-colors">Services</a>
            <a href="#highlights" class="hover:text-amber-600 transition-colors">Why Us</a>
            <a href="#reviews" class="hover:text-amber-600 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-amber-600 transition-colors">Hours</a>
            <a href="#contact" class="hover:text-amber-600 transition-colors">Contact</a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center gap-4">
            <UButton
              :to="`tel:${business.phone}`"
              icon="i-lucide-phone-call"
              color="amber"
              variant="solid"
              size="lg"
              class="font-semibold shadow-sm hover:shadow-amber-500/20"
            >
              {{ business.phone }}
            </UButton>
          </div>

          <!-- Mobile Menu Toggle -->
          <button 
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 transition-colors"
            aria-label="Toggle Navigation Menu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu Drawer -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-neutral-200 px-4 pt-2 pb-6 space-y-3 shadow-lg">
          <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-neutral-700 hover:text-amber-600">About</a>
          <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-neutral-700 hover:text-amber-600">Services</a>
          <a @click="mobileMenuOpen = false" href="#highlights" class="block py-2 text-base font-medium text-neutral-700 hover:text-amber-600">Why Us</a>
          <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-neutral-700 hover:text-amber-600">Reviews</a>
          <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-neutral-700 hover:text-amber-600">Hours</a>
          <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-neutral-700 hover:text-amber-600">Contact</a>
          <div class="pt-2">
            <UButton
              :to="`tel:${business.phone}`"
              icon="i-lucide-phone-call"
              color="amber"
              block
              size="lg"
            >
              Call {{ business.phone }}
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32 bg-gradient-to-b from-amber-50/50 to-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-100/80 text-amber-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4 text-amber-600" />
                Verified Local Electrician • Open 24 Hours
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-neutral-900 leading-[1.1]">
                Professional <span class="text-amber-600">Electrician Services</span> in Islamabad
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                Expert fault analysis, wiring repairs, fan installations, and prompt onsite electrical solutions across Soan Gardens & CBR Town. Fast, reliable, and professional workmanship.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone-call"
                  color="amber"
                  size="xl"
                  class="w-full sm:w-auto font-semibold shadow-lg shadow-amber-500/20"
                >
                  Call Now: {{ business.phone }}
                </UButton>
                <UButton
                  to="#contact"
                  variant="outline"
                  color="neutral"
                  size="xl"
                  class="w-full sm:w-auto font-medium"
                >
                  Get Directions & Hours
                </UButton>
              </div>

              <!-- Rating Badge -->
              <div class="pt-6 flex items-center justify-center lg:justify-start gap-4 border-t border-neutral-200/60">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
                </div>
                <div class="text-sm font-medium text-neutral-700">
                  <span class="font-bold text-neutral-900">5.0</span> Rating across <span class="font-bold text-neutral-900">{{ business.review_count }}</span> Verified Google Reviews
                </div>
              </div>
            </div>

            <!-- Hero Image Preview -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-amber-500 to-amber-300 rounded-3xl blur-xl opacity-20"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl border-4 border-white bg-white aspect-[4/5]">
                  <img 
                    :src="business.thumbnail" 
                    :alt="business.title"
                    class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                  />
                  <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-neutral-900/80 via-neutral-900/40 to-transparent p-6 text-white">
                    <p class="text-xs uppercase tracking-wider font-semibold text-amber-400">Onsite Expert</p>
                    <p class="text-lg font-bold">Soan Gardens, Islamabad</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Trust / Highlights Section -->
      <section id="highlights" class="py-16 bg-white border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-12">
            <h2 class="text-xs font-bold uppercase tracking-wider text-amber-600 mb-3">Why Homeowners Trust Us</h2>
            <p class="text-3xl font-bold tracking-tight text-neutral-900">Dedicated to Quality & Reliability</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(item, idx) in highlights" :key="idx" class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200 hover:border-amber-500/50 hover:shadow-lg transition-all group">
              <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center mb-5 group-hover:bg-amber-500 group-hover:text-white transition-colors">
                <UIcon :name="item.icon" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-neutral-900 mb-2">{{ item.title }}</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">{{ item.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div v-for="(img, idx) in business.images" :key="idx" class="rounded-2xl overflow-hidden shadow-md aspect-[3/4] bg-neutral-200">
                <img :src="img.image" :alt="img.title" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" />
              </div>
            </div>

            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-semibold uppercase tracking-wide">
                About Our Business
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
                Reliable Electrician Services Right at Your Doorstep
              </h2>
              <p class="text-base sm:text-lg text-neutral-600 leading-relaxed">
                Khan Home Electrician Services provides professional electrical troubleshooting, maintenance, and installations. Operating out of Soan Gardens Block B, Islamabad, we take pride in delivering prompt, accurate fault analysis and durable solutions for all residential electrical needs.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="mt-1 w-6 h-6 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-neutral-900">Onsite Services Available</h4>
                    <p class="text-sm text-neutral-600">Quick dispatch to your home for urgent repairs and routine setups.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="mt-1 w-6 h-6 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-neutral-900">Wheelchair Accessible Location</h4>
                    <p class="text-sm text-neutral-600">Our office features wheelchair accessible entrance and seating options.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone-call"
                  color="amber"
                  size="lg"
                >
                  Speak With Electrician
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-white border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs font-bold uppercase tracking-wider text-amber-600 mb-3">Our Expertise</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">Professional Electrical Offerings</p>
            <p class="text-base text-neutral-600 mt-4">From minor dimmer replacements to complete circuit fault analysis, we handle your home electrical needs with professional care.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(service, idx) in servicesList" :key="idx" class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200 hover:border-amber-500 hover:shadow-xl transition-all duration-300 flex flex-col justify-between group">
              <div>
                <div class="w-14 h-14 rounded-2xl bg-amber-100 text-amber-600 flex items-center justify-center mb-6 group-hover:bg-amber-500 group-hover:text-white transition-colors shadow-sm">
                  <UIcon :name="service.icon" class="w-7 h-7" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ service.title }}</h3>
                <p class="text-sm text-neutral-600 leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-neutral-200 flex items-center justify-between">
                <span class="text-xs font-semibold text-amber-600 uppercase tracking-wider">Available Onsite</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4 text-amber-600 group-hover:translate-x-1 transition-transform" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs font-bold uppercase tracking-wider text-amber-600 mb-3">Customer Testimonials</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">Trusted by Homeowners in Islamabad</p>
            <div class="flex items-center justify-center gap-2 mt-4">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
              </div>
              <span class="font-bold text-neutral-900 text-lg">5.0 / 5.0</span>
              <span class="text-neutral-500">({{ business.review_count }} Google Reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, idx) in business.user_reviews" :key="idx" class="p-8 rounded-2xl bg-white border border-neutral-200 shadow-sm flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img :src="review.ProfilePicture" :alt="review.Name" class="w-11 h-11 rounded-full object-cover border border-neutral-200" />
                    <div>
                      <h4 class="font-bold text-neutral-900 text-sm">{{ review.Name }}</h4>
                      <p class="text-xs text-neutral-500">{{ review.When }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                  </div>
                </div>
                <p class="text-sm text-neutral-700 whitespace-pre-line leading-relaxed italic">"{{ review.Description }}"</p>
              </div>
              <div class="pt-4 mt-6 border-t border-neutral-100 flex items-center justify-between text-xs text-neutral-400 font-medium">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check-circle-2" class="w-4 h-4 text-emerald-600" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours Card -->
            <div class="lg:col-span-6 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200 flex flex-col justify-between">
              <div>
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-semibold uppercase tracking-wide mb-4">
                  Schedule
                </div>
                <h3 class="text-2xl font-bold text-neutral-900 mb-2">Opening Hours</h3>
                <p class="text-sm text-neutral-600 mb-8">We are available around the clock for all your electrical emergencies and scheduled installations.</p>

                <div class="space-y-3">
                  <div v-for="(hours, day) in business.open_hours" :key="day" class="flex items-center justify-between py-3 border-b border-neutral-200 text-sm">
                    <span class="font-semibold text-neutral-900">{{ day }}</span>
                    <span class="px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 font-medium text-xs">{{ hours[0] }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-neutral-200 flex items-center gap-3 text-neutral-600 text-sm">
                <UIcon name="i-lucide-clock" class="w-5 h-5 text-amber-600 shrink-0" />
                <span>Timezone: <strong>Asia/Karachi</strong> (24/7 Support)</span>
              </div>
            </div>

            <!-- Location & Contact Card -->
            <div id="contact" class="lg:col-span-6 bg-neutral-900 text-white p-8 sm:p-10 rounded-3xl shadow-xl flex flex-col justify-between">
              <div>
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/20 text-amber-400 text-xs font-semibold uppercase tracking-wide mb-4">
                  Location & Contact
                </div>
                <h3 class="text-2xl font-bold text-white mb-2">Visit Or Call Us</h3>
                <p class="text-sm text-neutral-400 mb-8">Get in touch immediately for prompt electrician dispatch in Islamabad.</p>

                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-white text-sm">Complete Address</h4>
                      <p class="text-sm text-neutral-300 mt-0.5">{{ business.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-white text-sm">Phone Number</h4>
                      <a :href="`tel:${business.phone}`" class="text-sm text-amber-400 hover:underline mt-0.5 block font-semibold">{{ business.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-user-check" class="w-5 h-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-white text-sm">Owner / Management</h4>
                      <a :href="business.owner.link" target="_blank" rel="noopener" class="text-sm text-neutral-300 hover:text-amber-400 transition-colors mt-0.5 block">{{ business.owner.name }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center gap-4">
                <UButton
                  :to="`tel:${business.phone}`"
                  icon="i-lucide-phone-call"
                  color="amber"
                  size="xl"
                  block
                  class="font-semibold"
                >
                  Call Now
                </UButton>
                <UButton
                  :to="business.link"
                  target="_blank"
                  rel="noopener"
                  icon="i-lucide-external-link"
                  variant="outline"
                  color="neutral"
                  size="xl"
                  block
                  class="text-white border-neutral-700 hover:bg-neutral-800"
                >
                  Google Maps
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-neutral-950 text-neutral-400 py-16 border-t border-neutral-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
            
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-amber-500 text-white flex items-center justify-center shadow-md">
                  <UIcon name="i-lucide-zap" class="w-5 h-5" />
                </div>
                <span class="font-bold text-lg text-white tracking-tight">Khan Home Electrician</span>
              </div>
              <p class="text-sm text-neutral-400 leading-relaxed">
                Professional 24/7 electrician services in Soan Gardens, Islamabad. Reliable fault analysis, installations, and maintenance.
              </p>
            </div>

            <div>
              <h4 class="text-white font-bold text-sm uppercase tracking-wider mb-4">Quick Links</h4>
              <ul class="space-y-2 text-sm">
                <li><a href="#about" class="hover:text-amber-400 transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-amber-400 transition-colors">Our Services</a></li>
                <li><a href="#highlights" class="hover:text-amber-400 transition-colors">Why Choose Us</a></li>
                <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Customer Reviews</a></li>
                <li><a href="#contact" class="hover:text-amber-400 transition-colors">Contact & Location</a></li>
              </ul>
            </div>

            <div>
              <h4 class="text-white font-bold text-sm uppercase tracking-wider mb-4">Services</h4>
              <ul class="space-y-2 text-sm">
                <li><span class="text-neutral-400">Onsite Services</span></li>
                <li><span class="text-neutral-400">Fault Troubleshooting</span></li>
                <li><span class="text-neutral-400">Fan & Fixture Setup</span></li>
                <li><span class="text-neutral-400">Emergency Electrical Support</span></li>
              </ul>
            </div>

            <div>
              <h4 class="text-white font-bold text-sm uppercase tracking-wider mb-4">Contact Info</h4>
              <ul class="space-y-3 text-sm">
                <li class="flex items-start gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-amber-500 shrink-0 mt-1" />
                  <span>{{ business.address }}</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-amber-500 shrink-0" />
                  <a :href="`tel:${business.phone}`" class="hover:text-amber-400">{{ business.phone }}</a>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-amber-500 shrink-0" />
                  <span>Open 24 Hours (Daily)</span>
                </li>
              </ul>
            </div>

          </div>

          <div class="pt-8 border-t border-neutral-900 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
            <p>Serving Islamabad & CBR Town with excellence.</p>
          </div>
        </div>
      </footer>

    </div>
  </UApp>
</template>
