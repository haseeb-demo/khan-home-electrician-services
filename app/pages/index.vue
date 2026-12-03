<script setup lang="ts">
/**
 * Khan Home Electrician Services - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS.
 */

import { computed, ref } from 'vue'

// --- Business Data ---
const businessData = {
  title: "Khan Home Electrician Services",
  category: "Electrician",
  phone: "+92 330 5617058",
  address: "D, Street 1 Block, Soan Gardens CBR Town, 44000, Pakistan",
  city: "Islamabad",
  rating: 5,
  reviewCount: 27,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdfgagfwJZFZF2pCixCX8byCWN6MxEP7xNd3zIgvYcfi5Bf-zDfaL0G20ZwsObLqXoba7OZTAcYFavboRqAzoY-IpM1T-fFEk5vQSgztqje_RW6RcvZ6GWHn3Afrou7hechKhwcs3dDUJ8=w408-h725-k-no",
  images: [
    "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9SgQBgdcgUX7g70vkpxBQ5rZPOGPbZW2Ry34J9o90_llXG99spOdBhakzljxHuTx-gh1_ctPTMFK33oPlBfVgy_N_X0T-2JEsHsWmVU4SNMAp3yRoaqsZm3KowwKbnqzeW9jcN4CF0MXU4=w800-h600-k-no",
    "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TLSakpZEuYAnhAfxCgxRfl63-bNVKrj2XNlf_jTtIXQiGvm4lcKidWwVwyTFiGlnCluK2SRBPKaTqqWA5nPpImUt13AcFQigXjQPg-FtK4Lw1_whRvFNJpGknZB_Sxxh0WYo05a5vC2h9V=w800-h600-k-no",
    "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9QnAy3EC3KuYpOfZ97Qi_muX9z9WYSvry1-WG6ETWbxkpAVrnKCPHnpsgFpQ4DTTLtgUAD-yaENsGIV6Yur51lZFlARCQsuPKcfmwVUiJMjxE21cMlKZZNPccuWR-bq2FwwQdU7OLUfxrQQ=w800-h600-k-no"
  ],
  hours: {
    Friday: "Open 24 hours",
    Monday: "Open 24 hours",
    Saturday: "Open 24 hours",
    Sunday: "Open 24 hours",
    Thursday: "Open 24 hours",
    Tuesday: "Open 24 hours",
    Wednesday: "Open 24 hours"
  },
  coords: { lat: 33.560003, lng: 73.149548 },
  mapsLink: "https://www.google.com/maps/place/Khan+Home+Electrician+Services/data=!4m7!3m6!1s0x38dfed36750989fb:0x2a2e63e4ae9da153!8m2!3d33.560003!4d73.149548",
  reviews: [
    { name: "Waheed Khan", rating: 5, text: "Amazing service and superb quality work. Keep up the great work, highly recommended👍", date: "a month ago", avatar: "https://lh3.googleusercontent.com/a/ACg8ocJs-p4mwzKGMhN85GJMrZGsHZnEm7konhkeHBnt0WzvbYx2zA=s120-c-rp-mo-br100" },
    { name: "Hashir Waheed", rating: 5, text: "Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended.", date: "2 months ago", avatar: "https://lh3.googleusercontent.com/a/ACg8ocJF7jYg-ENYNx19dGQ5-b_vX8URfW1YLCG3EfHR115WdFUeHg=s120-c-rp-mo-br100" },
    { name: "Muhammad Khalid", rating: 5, text: "Good and hardworking electrician. Excellent service provider in town", date: "2 months ago", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjVdMGAEbihz3EwUoX6aSRlAXQQNXOYIoPe_40K_s2jmGyDaca0=s120-c-rp-mo-br100" },
    { name: "Muhammad Sikandar", rating: 5, text: "Arrived quickly and good fault Analysis", date: "4 weeks ago", avatar: "https://lh3.googleusercontent.com/a-/ALV-UjUukcJW4yHcjYcBzT9yBbIaWGkHqT5UAC-F3TgbqjUeynuZecSw=s120-c-rp-mo-br100" }
  ],
  attributes: ["Onsite services", "Wheelchair accessible entrance", "24/7 Emergency Service", "Professional Installation"]
}

// --- Logic & Helpers ---
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }

const services = [
  { title: "Residential Wiring", desc: "Complete home wiring solutions, from new builds to renovations.", icon: "i-lucide-zap" },
  { title: "Fan & Fixture Installation", desc: "Expert installation of ceiling fans, dimmers, and light fixtures.", icon: "i-lucide-fan" },
  { title: "Fault Analysis & Repair", desc: "Quick identification and fixing of electrical shorts and faults.", icon: "i-lucide-search" },
  { title: "Emergency Repairs", desc: "24/7 support for urgent electrical issues to keep your home safe.", icon: "i-lucide-alert-triangle" },
  { title: "Circuit Breaker Services", desc: "Upgrading and repairing main boards and circuit breakers.", icon: "i-lucide-shield-check" },
  { title: "Switch & Socket Repair", desc: "Fixing or replacing faulty switches and sockets efficiently.", icon: "i-lucide-toggle-right" }
]

const currentYear = new Date().getFullYear()

useSeoMeta({
  title: `${businessData.title} | Professional Electrician in Islamabad`,
  description: `Top-rated 24/7 electrician services in Soan Gardens, Islamabad. Specializing in home repairs, installations, and fault analysis. Call ${businessData.phone} for quick onsite service.`,
  ogTitle: businessData.title,
  ogDescription: `Expert electrician services in Islamabad. 5.0 Rating with 24/7 availability.`,
  ogImage: businessData.thumbnail,
  twitterCard: 'summary_large_image'
})

const scrollTo = (id: string) => {
  isMenuOpen.value = false
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-amber-100 selection:text-amber-900">
    <!-- Header -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2 cursor-pointer" @click="scrollTo('hero')">
          <div class="bg-amber-500 p-2 rounded-lg text-white">
            <UIcon name="i-lucide-zap" class="w-6 h-6" />
          </div>
          <span class="font-bold text-xl tracking-tight hidden sm:block">{{ businessData.title }}</span>
          <span class="font-bold text-xl tracking-tight sm:hidden">Khan Electric</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <button @click="scrollTo('about')" class="hover:text-amber-600 transition-colors">About</button>
          <button @click="scrollTo('services')" class="hover:text-amber-600 transition-colors">Services</button>
          <button @click="scrollTo('reviews')" class="hover:text-amber-600 transition-colors">Reviews</button>
          <button @click="scrollTo('contact')" class="hover:text-amber-600 transition-colors">Contact</button>
          <UButton 
            :to="`tel:${businessData.phone.replace(/\s+/g, '')}`" 
            color="amber" 
            variant="solid" 
            size="lg" 
            class="rounded-full font-bold shadow-lg shadow-amber-200"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <UButton
          color="gray"
          variant="ghost"
          icon="i-lucide-menu"
          class="md:hidden"
          @click="toggleMenu"
        />
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute top-20 left-0 right-0 px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <button @click="scrollTo('about')" class="text-left py-2 font-medium">About</button>
            <button @click="scrollTo('services')" class="text-left py-2 font-medium">Services</button>
            <button @click="scrollTo('reviews')" class="text-left py-2 font-medium">Reviews</button>
            <button @click="scrollTo('contact')" class="text-left py-2 font-medium">Contact</button>
            <UButton 
              :to="`tel:${businessData.phone.replace(/\s+/g, '')}`" 
              color="amber" 
              block 
              size="xl" 
              class="rounded-xl mt-2"
            >
              Call {{ businessData.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section id="hero" class="pt-32 pb-16 md:pt-48 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10">
              <UBadge color="amber" variant="subtle" size="lg" class="mb-6 rounded-full px-4 py-1">
                Professional Electrician Services
              </UBadge>
              <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 tracking-tight leading-[1.1] mb-6">
                Expert Electrical <span class="text-amber-500">Solutions</span> for Your Home.
              </h1>
              <p class="text-lg md:text-xl text-slate-600 mb-8 max-w-xl leading-relaxed">
                Fast, reliable, and 24/7 electrician services in Islamabad. From fault analysis to complete home wiring, we handle it all with precision.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton
                  size="xl"
                  color="amber"
                  class="rounded-full px-8 py-4 font-bold text-lg shadow-xl shadow-amber-200"
                  :to="`tel:${businessData.phone.replace(/\s+/g, '')}`"
                >
                  <template #leading>
                    <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
                  </template>
                  Call Now
                </UButton>
                <UButton
                  size="xl"
                  color="white"
                  variant="solid"
                  class="rounded-full px-8 py-4 font-bold text-lg border border-slate-200 shadow-sm"
                  @click="scrollTo('services')"
                >
                  View Services
                </UButton>
              </div>

              <div class="mt-10 flex items-center gap-6">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-700">
                  5.0 Rating ({{ businessData.reviewCount }} Google Reviews)
                </span>
              </div>
            </div>

            <div class="relative">
              <div class="absolute -top-12 -right-12 w-64 h-64 bg-amber-100 rounded-full blur-3xl opacity-50"></div>
              <div class="relative aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl border-8 border-white">
                <img 
                  :src="businessData.thumbnail" 
                  alt="Khan Home Electrician Service Thumbnail" 
                  class="w-full h-full object-cover"
                />
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-50 max-w-xs hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="bg-green-100 text-green-600 p-3 rounded-full">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Always Available</p>
                    <p class="text-xs text-slate-500">24/7 Emergency Repairs</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="py-12 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-extrabold text-slate-900">24/7</p>
              <p class="text-sm text-slate-500 font-medium">Emergency Support</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-slate-900">5.0</p>
              <p class="text-sm text-slate-500 font-medium">Average Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-slate-900">100%</p>
              <p class="text-sm text-slate-500 font-medium">Satisfaction Rate</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-extrabold text-slate-900">Quick</p>
              <p class="text-sm text-slate-500 font-medium">Onsite Arrival</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="order-2 md:order-1">
              <div class="grid grid-cols-2 gap-4">
                <img :src="businessData.images[0]" class="rounded-2xl shadow-md w-full h-64 object-cover" alt="Service Photo 1" />
                <img :src="businessData.images[1]" class="rounded-2xl shadow-md w-full h-64 object-cover mt-8" alt="Service Photo 2" />
              </div>
            </div>
            <div class="order-1 md:order-2">
              <h2 class="text-sm font-bold text-amber-600 tracking-wider uppercase mb-4">Who We Are</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-6">Trusted Home Electrical Experts in Islamabad</h3>
              <p class="text-slate-600 mb-6 leading-relaxed">
                Khan Home Electrician Services is a dedicated team of professionals committed to providing high-quality electrical solutions to residents of Soan Gardens and surrounding areas in Islamabad. 
              </p>
              <p class="text-slate-600 mb-8 leading-relaxed">
                We believe in transparency, safety, and efficiency. Whether it's a minor switch repair or major home wiring project, our onsite services ensure that your home's electrical system is safe, reliable, and up to code.
              </p>
              <ul class="space-y-4">
                <li v-for="attr in businessData.attributes" :key="attr" class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="text-green-500 w-5 h-5" />
                  {{ attr }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-amber-500 font-bold tracking-widest uppercase mb-4">Our Services</h2>
            <h3 class="text-4xl font-bold mb-6">Comprehensive Electrical Solutions</h3>
            <p class="text-slate-400">We offer a wide range of electrical services tailored to your specific home needs, available 24 hours a day, 7 days a week.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.title" class="p-8 rounded-2xl bg-slate-800 border border-slate-700 hover:border-amber-500/50 transition-all group">
              <div class="bg-amber-500/10 text-amber-500 p-4 rounded-xl w-fit mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="w-8 h-8" />
              </div>
              <h4 class="text-xl font-bold mb-3">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Review Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-amber-600 font-bold tracking-widest uppercase mb-4">Testimonials</h2>
              <h3 class="text-4xl font-bold text-slate-900">What Our Customers Say</h3>
            </div>
            <div class="flex flex-col items-center md:items-end">
              <div class="flex items-center gap-2 mb-2">
                <span class="text-3xl font-bold text-slate-900">{{ businessData.rating }}.0</span>
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-6 h-6 fill-current" />
                </div>
              </div>
              <p class="text-slate-500 font-medium">Based on {{ businessData.reviewCount }} Google Reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <UCard v-for="review in businessData.reviews" :key="review.name" class="shadow-sm hover:shadow-md transition-shadow border-slate-100">
              <div class="flex flex-col gap-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.avatar" :alt="review.name" size="md" />
                    <div>
                      <p class="font-bold text-slate-900 leading-tight">{{ review.name }}</p>
                      <p class="text-xs text-slate-500">{{ review.date }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>
                <p class="text-slate-600 italic leading-relaxed">"{{ review.text }}"</p>
              </div>
            </UCard>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold text-slate-900 mb-4">Our Work in Action</h2>
            <p class="text-slate-600">Visual glimpses of our professional electrical installations and repairs.</p>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
            <div v-for="(img, idx) in businessData.images" :key="idx" class="relative group aspect-video rounded-2xl overflow-hidden shadow-lg">
              <img :src="img" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" :alt="`Gallery Image ${idx + 1}`" />
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <p class="text-white font-bold">{{ businessData.title }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Hours -->
      <section id="contact" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-5 gap-12">
            <!-- Info -->
            <div class="lg:col-span-2">
              <h2 class="text-4xl font-bold text-slate-900 mb-8">Get In Touch</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="bg-amber-100 text-amber-600 p-3 rounded-xl h-fit">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Our Location</h4>
                    <p class="text-slate-600">{{ businessData.address }}</p>
                    <UButton 
                      :to="businessData.mapsLink" 
                      target="_blank" 
                      color="amber" 
                      variant="link" 
                      class="px-0 font-bold"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="bg-amber-100 text-amber-600 p-3 rounded-xl h-fit">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Phone Number</h4>
                    <p class="text-slate-600 font-medium">{{ businessData.phone }}</p>
                    <p class="text-sm text-slate-400">Available 24/7 for support</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="bg-amber-100 text-amber-600 p-3 rounded-xl h-fit">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div class="w-full">
                    <h4 class="font-bold text-slate-900 mb-3">Opening Hours</h4>
                    <div class="grid grid-cols-2 gap-y-2">
                      <template v-for="(val, key) in businessData.hours" :key="key">
                        <p class="text-sm font-semibold text-slate-700">{{ key }}</p>
                        <p class="text-sm text-slate-500 text-right">{{ val }}</p>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Embed Simulation / CTA -->
            <div class="lg:col-span-3">
              <div class="bg-slate-50 rounded-3xl p-8 h-full flex flex-col items-center justify-center text-center border border-slate-100">
                <div class="bg-white p-10 rounded-full mb-8 shadow-inner">
                  <UIcon name="i-lucide-zap" class="w-20 h-20 text-amber-500 animate-pulse" />
                </div>
                <h3 class="text-3xl font-bold text-slate-900 mb-4">Need an Electrician Now?</h3>
                <p class="text-slate-600 mb-8 max-w-sm">We are ready to assist you. Call us directly for a quick quote and onsite arrival.</p>
                <UButton 
                  :to="`tel:${businessData.phone.replace(/\s+/g, '')}`" 
                  color="amber" 
                  size="xl" 
                  class="rounded-full px-12 py-5 font-bold text-xl shadow-2xl shadow-amber-200"
                >
                  Call {{ businessData.phone }}
                </UButton>
                <p class="mt-6 text-sm font-medium text-green-600 flex items-center gap-2">
                  <span class="w-2 h-2 bg-green-500 rounded-full"></span>
                  Currently available for onsite services
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="bg-amber-500 p-2 rounded-lg text-white">
                <UIcon name="i-lucide-zap" class="w-6 h-6" />
              </div>
              <span class="font-bold text-2xl tracking-tight">{{ businessData.title }}</span>
            </div>
            <p class="text-slate-400 max-w-md leading-relaxed mb-8">
              Professional home electrician services in Islamabad. 24/7 emergency support, wiring, fault analysis, and fixture installations. Quality work guaranteed.
            </p>
            <div class="flex gap-4">
              <UButton color="gray" variant="ghost" icon="i-lucide-facebook" class="text-white hover:text-amber-500" />
              <UButton color="gray" variant="ghost" icon="i-lucide-instagram" class="text-white hover:text-amber-500" />
              <UButton color="gray" variant="ghost" icon="i-lucide-twitter" class="text-white hover:text-amber-500" />
            </div>
          </div>
          
          <div>
            <h4 class="font-bold text-lg mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400">
              <li><button @click="scrollTo('hero')" class="hover:text-amber-500 transition-colors">Home</button></li>
              <li><button @click="scrollTo('about')" class="hover:text-amber-500 transition-colors">About Us</button></li>
              <li><button @click="scrollTo('services')" class="hover:text-amber-500 transition-colors">Our Services</button></li>
              <li><button @click="scrollTo('reviews')" class="hover:text-amber-500 transition-colors">Reviews</button></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-lg mb-6">Contact Info</h4>
            <ul class="space-y-4 text-slate-400">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-amber-500" />
                <span>{{ businessData.city }}, Pakistan</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="w-5 h-5 text-amber-500" />
                <span>{{ businessData.phone }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-clock" class="w-5 h-5 text-amber-500" />
                <span>Open 24/7</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="border-t border-slate-800 pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ currentYear }} {{ businessData.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Smooth scroll behavior */
html {
  scroll-behavior: smooth;
}

/* Base styles to ensure light mode consistency if system is dark */
:root {
  color-scheme: light;
}

/* Custom transitions for icons */
.group:hover .group-hover\:scale-110 {
  transform: scale(1.1);
}

/* Typography polish */
h1, h2, h3, h4 {
  text-wrap: balance;
}
</style>
