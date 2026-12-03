<template>
  <UApp>
    <div class="min-h-screen bg-white text-slate-900 selection:bg-yellow-100 selection:text-yellow-900 font-sans">
      <!-- Navigation -->
      <header class="fixed top-0 w-full z-50 bg-white/80 backdrop-blur-md border-b border-slate-100">
        <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
          <div class="flex items-center gap-2">
            <div class="w-10 h-10 bg-yellow-400 rounded-lg flex items-center justify-center shadow-sm">
              <UIcon name="i-lucide-zap" class="w-6 h-6 text-slate-900" />
            </div>
            <span class="font-bold text-xl tracking-tight hidden sm:block">Khan Electrician</span>
          </div>
          
          <div class="flex items-center gap-4">
            <UButton
              color="neutral"
              variant="ghost"
              icon="i-lucide-phone"
              class="hidden sm:flex"
              to="tel:+923305617058"
            >
              +92 330 5617058
            </UButton>
            <UButton
              color="warning"
              icon="i-lucide-phone-call"
              to="tel:+923305617058"
              class="shadow-sm font-semibold"
            >
              Call 24/7
            </UButton>
          </div>
        </nav>
      </header>

      <main class="pt-16">
        <!-- Hero Section -->
        <section class="relative overflow-hidden py-20 sm:py-32">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
            <div class="relative z-10 space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-yellow-50 text-yellow-700 rounded-full text-sm font-medium border border-yellow-100">
                <span class="relative flex h-2 w-2">
                  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-yellow-400 opacity-75"></span>
                  <span class="relative inline-flex rounded-full h-2 w-2 bg-yellow-500"></span>
                </span>
                Available 24/7 in Soan Gardens & Islamabad
              </div>
              
              <h1 class="text-5xl sm:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.1]">
                Expert Home <span class="text-yellow-500">Electrician</span> Services
              </h1>
              
              <p class="text-lg text-slate-600 max-w-xl leading-relaxed">
                Fast, professional, and reliable electrical solutions at your doorstep. From fault analysis to complete fan installations, we handle it all with precision.
              </p>

              <div class="flex flex-wrap gap-4 pt-4">
                <UButton
                  size="xl"
                  color="neutral"
                  icon="i-lucide-phone-call"
                  class="px-8"
                  to="tel:+923305617058"
                >
                  Call Now
                </UButton>
                <UButton
                  size="xl"
                  variant="subtle"
                  icon="i-lucide-map-pin"
                  class="px-8"
                  to="https://www.google.com/maps/place/Khan+Home+Electrician+Services/data=!4m7!3m6!1s0x38dfed36750989fb:0x2a2e63e4ae9da153!8m2!3d33.560003!4d73.149548!16s%2Fg%2F11zxfddnjv"
                  target="_blank"
                >
                  Get Directions
                </UButton>
              </div>

              <div class="flex items-center gap-6 pt-8 border-t border-slate-100">
                <div class="flex -space-x-3 overflow-hidden">
                  <UAvatar src="https://lh3.googleusercontent.com/a/ACg8ocJs-p4mwzKGMhN85GJMrZGsHZnEm7konhkeHBnt0WzvbYx2zA=s120-c-rp-mo-br100" />
                  <UAvatar src="https://lh3.googleusercontent.com/a/ACg8ocJvyjKzv1aR4jERgqXfkAK5wdKiUxed2FMqzVCPILAxqqoeIw=s120-c-rp-mo-br100" />
                  <UAvatar src="https://lh3.googleusercontent.com/a/ACg8ocJF7jYg-ENYNx19dGQ5-b_vX8URfW1YLCG3EfHR115WdFUeHg=s120-c-rp-mo-br100" />
                </div>
                <div>
                  <div class="flex items-center gap-1 text-yellow-500">
                    <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="w-4 h-4 fill-current" />
                  </div>
                  <p class="text-sm font-medium text-slate-600">Rated 5.0 by 27+ Satisfied Customers</p>
                </div>
              </div>
            </div>

            <div class="relative lg:h-[600px] flex items-center justify-center">
              <div class="absolute inset-0 bg-yellow-400/10 rounded-full blur-3xl"></div>
              <img 
                src="https://lh3.googleusercontent.com/grass-cs/AABkmLdfgagfwJZFZF2pCixCX8byCWN6MxEP7xNd3zIgvYcfi5Bf-zDfaL0G20ZwsObLqXoba7OZTAcYFavboRqAzoY-IpM1T-fFEk5vQSgztqje_RW6RcvZ6GWHn3Afrou7hechKhwcs3dDUJ8=w408-h725-k-no" 
                alt="Khan Home Electrician Services Work"
                class="relative rounded-2xl shadow-2xl z-20 border-8 border-white object-cover h-[500px] w-auto rotate-2 hover:rotate-0 transition-transform duration-500"
              />
            </div>
          </div>
        </section>

        <!-- Services Grid -->
        <section class="py-24 bg-slate-50">
          <div class="max-w-7xl mx-auto px-4 sm:px-6">
            <div class="text-center mb-16 space-y-4">
              <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Our Specializations</h2>
              <p class="text-slate-600 max-w-2xl mx-auto">Providing a comprehensive range of electrical services for your home with a focus on safety and efficiency.</p>
            </div>

            <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
              <UCard v-for="service in services" :key="service.title" class="group hover:ring-2 hover:ring-yellow-400 transition-all">
                <template #header>
                  <div class="w-12 h-12 bg-yellow-100 rounded-lg flex items-center justify-center mb-4 group-hover:bg-yellow-400 transition-colors">
                    <UIcon :name="service.icon" class="w-6 h-6 text-yellow-700 group-hover:text-slate-900" />
                  </div>
                  <h3 class="font-bold text-lg text-slate-900">{{ service.title }}</h3>
                </template>
                <p class="text-sm text-slate-600">{{ service.description }}</p>
              </UCard>
            </div>
          </div>
        </section>

        <!-- Reviews Section -->
        <section class="py-24">
          <div class="max-w-7xl mx-auto px-4 sm:px-6">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
              <div class="space-y-4">
                <h2 class="text-3xl font-bold text-slate-900">What Our Clients Say</h2>
                <p class="text-slate-600">Real feedback from the Islamabad community.</p>
              </div>
              <UButton
                variant="link"
                color="neutral"
                icon="i-lucide-external-link"
                to="https://www.google.com/maps/place/Khan+Home+Electrician+Services"
                target="_blank"
              >
                View all Google Reviews
              </UButton>
            </div>

            <div class="grid md:grid-cols-3 gap-8">
              <UCard v-for="review in reviews" :key="review.review_id" variant="subtle" class="bg-white border border-slate-100 shadow-sm">
                <div class="space-y-4">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" size="lg" />
                    <div>
                      <div class="font-bold text-slate-900 text-sm">{{ review.Name }}</div>
                      <div class="flex items-center gap-0.5 text-yellow-400">
                        <UIcon name="i-lucide-star" v-for="i in review.Rating" :key="i" class="w-3 h-3 fill-current" />
                      </div>
                    </div>
                  </div>
                  <p class="text-slate-700 italic text-sm leading-relaxed">
                    "{{ review.Description }}"
                  </p>
                  <div class="text-xs text-slate-400 font-medium">Verified Customer • {{ review.When }}</div>
                </div>
              </UCard>
            </div>
          </div>
        </section>

        <!-- Contact/Location CTA -->
        <section class="py-24 bg-slate-900 text-white overflow-hidden relative">
          <div class="absolute inset-0 opacity-10">
            <div class="grid grid-cols-6 h-full w-full">
              <div v-for="i in 12" :key="i" class="border border-white/20 p-20"></div>
            </div>
          </div>
          
          <div class="max-w-7xl mx-auto px-4 sm:px-6 relative z-10">
            <div class="grid lg:grid-cols-2 gap-16 items-center">
              <div class="space-y-8">
                <h2 class="text-4xl font-bold tracking-tight">Ready to fix your <br/><span class="text-yellow-400">electrical issues?</span></h2>
                
                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="p-2 bg-white/10 rounded-lg">
                      <UIcon name="i-lucide-map-pin" class="w-6 h-6 text-yellow-400" />
                    </div>
                    <div>
                      <div class="font-bold">Our Location</div>
                      <p class="text-slate-400 text-sm">D, Street 1 Block, Soan Gardens CBR Town, 44000, Islamabad, Pakistan</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-2 bg-white/10 rounded-lg">
                      <UIcon name="i-lucide-phone" class="w-6 h-6 text-yellow-400" />
                    </div>
                    <div>
                      <div class="font-bold">Contact Number</div>
                      <p class="text-slate-400 text-sm">+92 330 5617058</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-2 bg-white/10 rounded-lg">
                      <UIcon name="i-lucide-clock" class="w-6 h-6 text-yellow-400" />
                    </div>
                    <div>
                      <div class="font-bold">Hours of Operation</div>
                      <p class="text-slate-400 text-sm">Open 24 Hours • 7 Days a Week</p>
                    </div>
                  </div>
                </div>
                
                <UButton
                  size="xl"
                  color="warning"
                  icon="i-lucide-phone-call"
                  class="w-full sm:w-auto"
                  to="tel:+923305617058"
                >
                  Emergency Call
                </UButton>
              </div>

              <div class="rounded-3xl overflow-hidden bg-slate-800 border-4 border-slate-700 h-[400px] shadow-2xl">
                <iframe 
                  src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3324.966453913702!2d73.14735932644265!3d33.56000297334586!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x38dfed36750989fb%3A0x2a2e63e4ae9da153!2sKhan%20Home%20Electrician%20Services!5e0!3m2!1sen!2spk!4v1731668200000!5m2!1sen!2spk" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </section>
      </main>

      <footer class="py-12 border-t border-slate-100 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 flex flex-col md:flex-row justify-between items-center gap-6">
          <div class="flex items-center gap-2">
            <UIcon name="i-lucide-zap" class="w-5 h-5 text-yellow-500" />
            <span class="font-bold text-slate-900">Khan Home Electrician Services</span>
          </div>
          <p class="text-sm text-slate-500">© 2024 Khan Home Electrician Services. Serving Soan Gardens & Phase 1 Islamabad.</p>
          <div class="flex gap-4">
            <UButton variant="ghost" color="neutral" icon="i-lucide-instagram" />
            <UButton variant="ghost" color="neutral" icon="i-lucide-facebook" />
          </div>
        </div>
      </footer>
    </div>
  </UApp>
</template>

<script setup>
const services = [
  {
    title: 'Fault Analysis',
    description: 'Expert identification and troubleshooting of electrical short circuits and faulty wiring.',
    icon: 'i-lucide-search'
  },
  {
    title: 'Fan Installation',
    description: 'Fast and secure installation of ceiling fans, bracket fans, and exhaust fans.',
    icon: 'i-lucide-wind'
  },
  {
    title: 'Lighting Setup',
    description: 'Complete home lighting solutions including chandeliers, LED panels, and exterior lighting.',
    icon: 'i-lucide-lightbulb'
  },
  {
    title: 'Maintenance',
    description: 'Regular checkups for switches, dimmers, DB boxes, and home appliances.',
    icon: 'i-lucide-settings'
  }
]

const reviews = [
  {
    Name: "Waheed Khan",
    ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJs-p4mwzKGMhN85GJMrZGsHZnEm7konhkeHBnt0WzvbYx2zA=s120-c-rp-mo-br100",
    Rating: 5,
    Description: "Amazing service and superb quality work. Keep up the great work, highly recommended👍",
    When: "a month ago",
    review_id: "1"
  },
  {
    Name: "Hashir Waheed",
    ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJF7jYg-ENYNx19dGQ5-b_vX8URfW1YLCG3EfHR115WdFUeHg=s120-c-rp-mo-br100",
    Rating: 5,
    Description: "Got fan’s dimmer changed. Arrived quickly and worked professionally. Definitely recommended.",
    When: "2 months ago",
    review_id: "2"
  },
  {
    Name: "Muhammad Sikandar",
    ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUukcJW4yHcjYcBzT9yBbIaWGkHqT5UAC-F3TgbqjUeynuZecSw=s120-c-rp-mo-br100",
    Rating: 5,
    Description: "Arrived quickly and good fault Analysis. Professional behavior throughout.",
    When: "4 weeks ago",
    review_id: "3"
  }
]
</script>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --ui-primary: var(--color-yellow-400);
}
</style>
