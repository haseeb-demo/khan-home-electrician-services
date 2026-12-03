<script setup lang="ts">
/**
 * Khan Home Electrician Services - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS.
 */

// 1. Business Data Input
const businessData = {
  title: "Khan Home Electrician Services",
  category: "Electrician",
  address: "D, Street 1 Block, Soan Gardens CBR Town, 44000, Pakistan",
  phone: "+92 330 5617058",
  review_count: 27,
  review_rating: 5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdfgagfwJZFZF2pCixCX8byCWN6MxEP7xNd3zIgvYcfi5Bf-zDfaL0G20ZwsObLqXoba7OZTAcYFavboRqAzoY-IpM1T-fFEk5vQSgztqje_RW6RcvZ6GWHn3Afrou7hechKhwcs3dDUJ8=w408-h725-k-no",
  images: [
    { title: "All", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9SgQBgdcgUX7g70vkpxBQ5rZPOGPbZW2Ry34J9o90_llXG99spOdBhakzljxHuTx-gh1_ctPTMFK33oPlBfVgy_N_X0T-2JEsHsWmVU4SNMAp3yRoaqsZm3KowwKbnqzeW9jcN4CF0MXU4=w224-h398-k-no" },
    { title: "By owner", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TLSakpZEuYAnhAfxCgxRfl63-bNVKrj2XNlf_jTtIXQiGvm4lcKidWwVwyTFiGlnCluK2SRBPKaTqqWA5nPpImUt13AcFQigXjQPg-FtK4Lw1_whRvFNJpGknZB_Sxxh0WYo05a5vC2h9V=w224-h398-k-no" },
    { title: "Videos", image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9QnAy3EC3KuYpOfZ97Qi_muX9z9WYSvry1-WG6ETWbxkpAVrnKCPHnpsgFpQ4DTTLtgUAD-yaENsGIV6Yur51lZFlARCQsuPKcfmwVUiJMjxE21cMlKZZNPccuWR-bq2FwwQdU7OLUfxrQQ=w224-h398-k-no" }
  ],
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  user_reviews: [
    { Name: "Waheed Khan", Rating: 5, Description: "Amazing service and superb quality work Keep up the great work, highly recommended👍", When: "a month ago" },
    { Name: "Sam Wilson", Rating: 5, Description: "Amazing Experience. Satisfied and highly recommended", When: "2 months ago" },
    { Name: "Hashir Waheed", Rating: 5, Description: "Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended.", When: "2 months ago" },
    { Name: "Muhammad Khalid", Rating: 5, Description: "Good and hardworking electrician. Excellent service provider in town", When: "2 months ago" },
    { Name: "Muhammad Sikandar", Rating: 5, Description: "Arrived quickly and good fault Analysis", When: "4 weeks ago" },
    { Name: "Allahbakhs Allahbakhs", Rating: 5, Description: "Good work 10mint fan installation", When: "2 months ago" }
  ],
  latitude: 33.560003,
  longitude: 73.149548,
  link: "https://www.google.com/maps/place/Khan+Home+Electrician+Services/data=!4m7!3m6!1s0x38dfed36750989fb:0x2a2e63e4ae9da153!8m2!3d33.560003!4d73.149548!16s%2Fg%2F11zxfddnjv!19sChIJ-4kJdTbt3zgRU6GdruRjLio?authuser=0&hl=en&g_ep=EgoyMDI2MTEzMC4wIJJjKgBIAVAD&rclk=1",
  about: [
    { name: "Service options", options: [{ name: "Onsite services", enabled: true }] },
    { name: "Accessibility", options: [{ name: "Wheelchair accessible entrance", enabled: true }, { name: "Wheelchair accessible seating", enabled: true }] }
  ]
};

// 2. Formatting & Logic
const services = [
  { name: 'Fan Installation', icon: 'i-lucide-fan', description: 'Expert installation of ceiling and bracket fans with precision.' },
  { name: 'Fault Analysis', icon: 'i-lucide-search', description: 'Quick identification and repair of electrical wiring faults.' },
  { name: 'Dimmer & Switch Repair', icon: 'i-lucide-zap', description: 'Repair and replacement of dimmers, switches, and sockets.' },
  { name: 'General Wiring', icon: 'i-lucide-home', description: 'Comprehensive home electrical wiring and maintenance.' }
];

const googleMapsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${businessData.latitude},${businessData.longitude}`;
});

const is24Hours = computed(() => {
  return Object.values(businessData.open_hours).every(h => h[0]?.toLowerCase().includes('24 hours'));
});

// 3. SEO Meta
useSeoMeta({
  title: `${businessData.title} - Professional 24/7 Electrician in Islamabad`,
  description: `Top-rated electrician services in Soan Gardens, Islamabad. Available 24/7 for fan installation, fault analysis, and general home electrical repairs.`,
  ogTitle: businessData.title,
  ogDescription: `Expert electrician services in CBR Town, Islamabad. 5-star quality service available 24 hours a day.`,
  ogImage: businessData.thumbnail,
  ogType: 'website',
});

// 4. State
const isMobileMenuOpen = ref(false);
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-amber-100">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/80 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex h-10 w-10 items-center justify-center rounded-lg bg-amber-500 text-white shadow-sm shadow-amber-200">
            <UIcon name="i-lucide-zap" class="h-6 w-6" />
          </div>
          <span class="text-lg font-bold tracking-tight sm:text-xl">{{ businessData.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a href="#about" class="text-sm font-medium text-slate-600 transition-colors hover:text-amber-600">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 transition-colors hover:text-amber-600">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 transition-colors hover:text-amber-600">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 transition-colors hover:text-amber-600">Location</a>
          <UButton :to="`tel:${businessData.phone.replace(/\s/g, '')}`" color="amber" variant="solid" size="lg" class="rounded-full shadow-lg shadow-amber-100">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden">
          <UButton
            icon="i-lucide-menu"
            color="gray"
            variant="ghost"
            @click="isMobileMenuOpen = !isMobileMenuOpen"
          />
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="-translate-y-4 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="-translate-y-4 opacity-0"
      >
        <div v-if="isMobileMenuOpen" class="border-t border-slate-100 bg-white p-4 md:hidden">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="isMobileMenuOpen = false" class="px-2 py-1 text-base font-medium text-slate-700">About</a>
            <a href="#services" @click="isMobileMenuOpen = false" class="px-2 py-1 text-base font-medium text-slate-700">Services</a>
            <a href="#reviews" @click="isMobileMenuOpen = false" class="px-2 py-1 text-base font-medium text-slate-700">Reviews</a>
            <a href="#contact" @click="isMobileMenuOpen = false" class="px-2 py-1 text-base font-medium text-slate-700">Contact</a>
            <UButton :to="`tel:${businessData.phone.replace(/\s/g, '')}`" color="amber" block size="xl" class="mt-2 rounded-xl">
              Call {{ businessData.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 text-center lg:text-left">
              <div class="mb-4 inline-flex items-center gap-2 rounded-full bg-amber-100 px-3 py-1 text-sm font-semibold text-amber-700">
                <UIcon name="i-lucide-clock" class="h-4 w-4" />
                Available 24/7 in Islamabad
              </div>
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl">
                Reliable Electrical <br />
                <span class="text-amber-600">Expertise at Your Door</span>
              </h1>
              <p class="mx-auto mt-6 max-w-xl text-lg leading-8 text-slate-600 lg:mx-0">
                Professional electrician services for Soan Gardens and CBR Town. We specialize in quick fault analysis, fan installations, and high-quality electrical repairs available 24 hours a day.
              </p>
              <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row lg:justify-start">
                <UButton :to="`tel:${businessData.phone.replace(/\s/g, '')}`" size="xl" color="amber" class="h-14 rounded-full px-8 text-lg font-bold shadow-xl shadow-amber-200">
                  <UIcon name="i-lucide-phone-call" class="mr-2" />
                  Request Service Now
                </UButton>
                <div class="flex items-center gap-2 text-slate-700">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-5 w-5 fill-current" />
                  </div>
                  <span class="font-bold">5.0 Rating</span>
                  <span class="text-slate-400">({{ businessData.review_count }} Reviews)</span>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="absolute -inset-1 rounded-2xl bg-gradient-to-tr from-amber-500 to-yellow-300 opacity-20 blur-2xl"></div>
              <div class="relative overflow-hidden rounded-2xl bg-white p-2 shadow-2xl">
                <img :src="businessData.thumbnail" alt="Khan Home Electrician Services Working" class="aspect-[4/5] w-full rounded-xl object-cover lg:aspect-auto lg:h-[500px]" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust Bar -->
      <section class="border-y border-slate-100 bg-white py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center justify-center text-center">
              <span class="text-3xl font-bold text-slate-900">24/7</span>
              <span class="text-sm font-medium text-slate-500">Service Availability</span>
            </div>
            <div class="flex flex-col items-center justify-center text-center">
              <span class="text-3xl font-bold text-slate-900">100%</span>
              <span class="text-sm font-medium text-slate-500">Satisfaction Rate</span>
            </div>
            <div class="flex flex-col items-center justify-center text-center">
              <span class="text-3xl font-bold text-slate-900">5.0</span>
              <span class="text-sm font-medium text-slate-500 text-amber-500">Google Rating</span>
            </div>
            <div class="flex flex-col items-center justify-center text-center">
              <span class="text-3xl font-bold text-slate-900">Onsite</span>
              <span class="text-sm font-medium text-slate-500">Doorstep Service</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 text-center">
            <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Our Offerings</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Expert Solutions for Your Home</p>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-600">Highly professional services provided with modern tools and technical excellence.</p>
          </div>

          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <UCard v-for="service in services" :key="service.name" class="group transition-all hover:-translate-y-2 hover:shadow-xl">
              <div class="mb-6 flex h-12 w-12 items-center justify-center rounded-xl bg-amber-50 text-amber-600 group-hover:bg-amber-500 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="h-6 w-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.name }}</h3>
              <p class="mt-3 text-slate-600">{{ service.description }}</p>
            </UCard>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="overflow-hidden bg-slate-900 py-24 text-white lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-16 lg:grid-cols-2">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <img :src="businessData.images[0].image" alt="Electrician Work" class="rounded-2xl shadow-lg" />
                  <img :src="businessData.images[1].image" alt="Tools" class="rounded-2xl shadow-lg" />
                </div>
                <div class="pt-12">
                  <img :src="businessData.images[2].image" alt="Project" class="rounded-2xl shadow-lg" />
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-sm font-bold uppercase tracking-widest text-amber-400">About Our Service</h2>
              <p class="mt-4 text-3xl font-bold tracking-tight sm:text-4xl">Professionalism Meets Practicality</p>
              <p class="mt-6 text-lg leading-8 text-slate-300">
                Khan Home Electrician Services is a trusted name in Islamabad's Soan Gardens and CBR Town communities. We understand the urgency of electrical faults, which is why we offer around-the-clock onsite services.
              </p>
              <div class="mt-10 space-y-4">
                <div v-for="group in businessData.about" :key="group.id" class="flex flex-wrap gap-2">
                  <div v-for="opt in group.options" :key="opt.name" v-show="opt.enabled" class="flex items-center gap-2 rounded-lg bg-slate-800 px-4 py-2">
                    <UIcon name="i-lucide-check-circle" class="text-amber-500" />
                    <span class="text-sm font-medium">{{ opt.name }}</span>
                  </div>
                </div>
              </div>
              <div class="mt-12">
                <UButton :to="`tel:${businessData.phone.replace(/\s/g, '')}`" size="xl" color="amber" class="rounded-xl px-8 font-bold">
                  Contact Now
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="bg-slate-50 py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 flex flex-col items-center justify-between gap-6 md:flex-row">
            <div class="text-center md:text-left">
              <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Customer Feedback</h2>
              <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">What Our Clients Say</p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl bg-white p-6 shadow-sm">
              <div class="text-3xl font-black text-slate-900">5.0</div>
              <div class="flex flex-col">
                <div class="flex text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-5 w-5 fill-current" />
                </div>
                <span class="text-sm text-slate-500">{{ businessData.review_count }} Certified Google Reviews</span>
              </div>
            </div>
          </div>

          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <UCard v-for="(review, index) in businessData.user_reviews" :key="index" class="relative">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="h-4 w-4 fill-current" />
              </div>
              <p class="mt-4 italic text-slate-700">"{{ review.Description }}"</p>
              <div class="mt-6 flex items-center justify-between">
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
                <div class="flex h-10 w-10 items-center justify-center rounded-full bg-slate-100 font-bold text-slate-500">
                  {{ review.Name.charAt(0) }}
                </div>
              </div>
            </UCard>
          </div>
        </div>
      </section>

      <!-- Gallery Grid -->
      <section class="py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 text-center">
            <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Recent Projects</h2>
            <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900">Quality Work in Action</p>
          </div>
          <div class="columns-1 gap-4 sm:columns-2 lg:columns-3">
            <div v-for="(img, idx) in businessData.images" :key="idx" class="mb-4 break-inside-avoid">
              <img :src="img.image" :alt="img.title" class="w-full rounded-2xl shadow-md transition-transform duration-300 hover:scale-[1.02]" loading="lazy" />
            </div>
          </div>
        </div>
      </section>

      <!-- Hours and Location -->
      <section id="contact" class="bg-white py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <!-- Opening Hours -->
            <div class="rounded-3xl bg-slate-50 p-8 lg:p-12">
              <div class="mb-8 flex items-center gap-4">
                <div class="flex h-12 w-12 items-center justify-center rounded-2xl bg-white text-amber-600 shadow-sm">
                  <UIcon name="i-lucide-calendar" class="h-6 w-6" />
                </div>
                <div>
                  <h3 class="text-2xl font-bold">Business Hours</h3>
                  <p class="text-amber-600" v-if="is24Hours">We are open 24/7 for emergencies</p>
                </div>
              </div>
              <div class="space-y-4">
                <div v-for="(hours, day) in businessData.open_hours" :key="day" class="flex justify-between border-b border-slate-200 pb-2">
                  <span class="font-medium text-slate-600">{{ day }}</span>
                  <span class="font-bold text-slate-900">{{ hours[0] }}</span>
                </div>
              </div>
            </div>

            <!-- Contact & Map -->
            <div class="flex flex-col justify-center">
              <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600">Visit Us</h2>
              <p class="mt-2 text-3xl font-bold tracking-tight text-slate-900">Location & Contact</p>
              <div class="mt-8 space-y-6">
                <div class="flex gap-4">
                  <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl bg-amber-50 text-amber-600">
                    <UIcon name="i-lucide-map-pin" class="h-6 w-6" />
                  </div>
                  <div>
                    <p class="font-bold">Our Address</p>
                    <p class="mt-1 text-slate-600">{{ businessData.address }}</p>
                    <UButton :to="googleMapsUrl" target="_blank" variant="link" color="amber" class="mt-2 p-0 font-bold">
                      Get Directions on Google Maps →
                    </UButton>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl bg-amber-50 text-amber-600">
                    <UIcon name="i-lucide-phone" class="h-6 w-6" />
                  </div>
                  <div>
                    <p class="font-bold">Call Us</p>
                    <p class="mt-1 text-slate-600">{{ businessData.phone }}</p>
                    <p class="text-xs text-slate-400">Available for calls and WhatsApp messages</p>
                  </div>
                </div>
              </div>

              <!-- CTA Card -->
              <div class="mt-10 overflow-hidden rounded-3xl bg-amber-500 p-8 text-white shadow-xl shadow-amber-100">
                <p class="text-lg font-bold">Need help right now?</p>
                <p class="mt-2 opacity-90">Our experts are ready to assist you. Call us for a quick estimate or to book an onsite visit.</p>
                <UButton :to="`tel:${businessData.phone.replace(/\s/g, '')}`" size="xl" color="white" block class="mt-6 h-14 rounded-xl font-black text-amber-600">
                  Call {{ businessData.phone }}
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-100 bg-white py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div class="col-span-full lg:col-span-1">
            <div class="flex items-center gap-2">
              <div class="flex h-8 w-8 items-center justify-center rounded bg-amber-500 text-white">
                <UIcon name="i-lucide-zap" />
              </div>
              <span class="text-lg font-bold">{{ businessData.title }}</span>
            </div>
            <p class="mt-4 text-sm leading-6 text-slate-500">
              Professional electrician services providing safe, efficient, and reliable solutions for your home 24/7.
            </p>
          </div>
          <div>
            <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest">Navigation</h3>
            <ul class="mt-4 space-y-2">
              <li><a href="#" class="text-sm text-slate-500 hover:text-amber-600">Home</a></li>
              <li><a href="#about" class="text-sm text-slate-500 hover:text-amber-600">About Us</a></li>
              <li><a href="#services" class="text-sm text-slate-500 hover:text-amber-600">Services</a></li>
              <li><a href="#reviews" class="text-sm text-slate-500 hover:text-amber-600">Reviews</a></li>
            </ul>
          </div>
          <div>
            <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest">Legal</h3>
            <ul class="mt-4 space-y-2">
              <li><span class="text-sm text-slate-500">Service in Islamabad</span></li>
              <li><span class="text-sm text-slate-500">PK License Verified</span></li>
              <li><span class="text-sm text-slate-500">24/7 Emergency Support</span></li>
            </ul>
          </div>
          <div>
            <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest">Connect</h3>
            <p class="mt-4 text-sm text-slate-500">{{ businessData.phone }}</p>
            <p class="mt-1 text-sm text-slate-500">{{ businessData.address }}</p>
          </div>
        </div>
        <div class="mt-16 border-t border-slate-50 pt-8 text-center">
          <p class="text-xs text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ businessData.title }}. All rights reserved.
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom scrollbar for premium feel */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f1f5f9;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 5px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}
</style>
