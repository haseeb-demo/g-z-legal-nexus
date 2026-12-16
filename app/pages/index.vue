<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source with fallback
const b = computed(() => live.value || {
  title: "G&Z Legal Nexus",
  category: "Law firm",
  categories: ["Law firm"],
  address: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  phone: "+92 345 4219927",
  latitude: 31.5452682,
  longitude: 74.3798302,
  timezone: "Asia/Karachi",
  open_hours: {
    Friday: ["8 AM–3 PM"],
    Monday: ["8 AM–3 PM"],
    Saturday: ["8 AM–3 PM"],
    Sunday: ["Closed"],
    Thursday: ["8 AM–3 PM"],
    Tuesday: ["8 AM–3 PM"],
    Wednesday: ["8 AM–3 PM"]
  },
  complete_address: {
    borough: "Cantt",
    street: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts",
    city: "Lahore",
    postal_code: "54810",
    country: "PK"
  }
})

// SEO & Meta
const siteTitle = computed(() => {
  const name = b.value?.title || 'G&Z Legal Nexus'
  const city = b.value?.complete_address?.city || 'Lahore'
  return `${name} | Legal Advocacy in ${city}`
})

const siteDesc = computed(() => {
  return `Professional law firm located in Cantt, Lahore, offering strategic legal representation and expert advocacy near Cantt Courts. Contact G&Z Legal Nexus for trusted legal counsel.`
})

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'G&Z Legal Nexus',
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: b.value?.phone,
    priceRange: '$$',
  })
])

// State & UI
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Contact Form Logic
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContact = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@gzlegalnexus.example'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'N/A'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Helpers
const cleanStr = (s: any) => typeof s === 'string' ? s.trim() : ''
const mapsUrl = computed(() => {
  const addr = encodeURIComponent(b.value?.address || '')
  return `https://www.google.com/maps/dir/?api=1&destination=${addr}`
})

const services = [
  { 
    title: 'Litigation & Advocacy', 
    desc: 'Strategic courtroom representation and legal defense across civil and criminal matters.',
    icon: 'i-lucide-gavel'
  },
  { 
    title: 'Corporate Advisory', 
    desc: 'Expert legal guidance for businesses, from formation to contract disputes and compliance.',
    icon: 'i-lucide-briefcase'
  },
  { 
    title: 'Family & Civil Law', 
    desc: 'Compassionate handling of sensitive domestic matters and civil rights advocacy.',
    icon: 'i-lucide-users'
  },
  { 
    title: 'Property & Real Estate', 
    desc: 'Legal assistance with property documentation, transfers, and real estate litigation.',
    icon: 'i-lucide-home'
  }
]

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Hours', to: '#hours' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

// Stock Images fallback
const stockHero = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200'
const stockAbout = 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=800'
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group outline-hidden">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white font-bold text-xl shadow-sm group-hover:scale-105 transition-transform">
            G&Z
          </div>
          <span class="font-bold text-xl tracking-tight hidden sm:block">{{ b?.title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark)">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button class="md:hidden p-2 text-slate-600 outline-hidden" 
                @click="mobileMenuOpen = !mobileMenuOpen"
                aria-label="Toggle Menu"
                :aria-expanded="mobileMenuOpen">
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="mobileMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" 
             @click="mobileMenuOpen = false"
             class="text-lg font-medium text-slate-700 py-2 border-b border-slate-50 last:border-0">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${b?.phone}`" size="lg" block class="bg-(--brand) hover:bg-(--brand-dark) mt-2">
            Call Office
          </UButton>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 sm:pt-20 sm:pb-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 relative z-10 grid lg:grid-cols-2 gap-12 items-center">
          <div class="text-center lg:text-left">
            <UBadge color="blue" variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink) font-semibold px-3 py-1">
              {{ b?.category || 'Law Firm' }} in Lahore
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6 text-balance">
              Expert Legal Counsel & Strategic Advocacy
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0 leading-relaxed">
              Based in the heart of Cantt, Lahore, G&Z Legal Nexus provides professional legal representation tailored to your needs. Located strategically opposite Cantt Courts for prompt and efficient legal service.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
              <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8 shadow-md">
                Consult With Us
              </UButton>
              <UButton href="#contact" variant="outline" size="xl" class="border-slate-300 text-slate-700 hover:bg-slate-50 px-8">
                Send Message
              </UButton>
            </div>
          </div>
          <div class="relative hidden lg:block">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2"></div>
            <img :src="b?.images?.[0] || stockHero" 
                 alt="G&Z Legal Nexus Office" 
                 class="relative rounded-2xl shadow-2xl object-cover aspect-4/3 w-full"
                 loading="eager"
                 fetchpriority="high"
                 referrerpolicy="no-referrer">
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <img :src="stockAbout" alt="Professional legal office environment" class="rounded-2xl shadow-lg border border-slate-100">
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8">Strategic Defense Near Lahore Cantt Courts</h2>
              <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
                <p>
                  G&Z Legal Nexus is a distinguished law firm situated in Chamber 15 of Tufail Market. Our prime location directly opposite the Cantt Courts in Lahore allows us to maintain a pulse on the judicial environment and represent our clients with unmatched efficiency.
                </p>
                <p>
                  We pride ourselves on a results-oriented approach, ensuring that every case—no matter how complex—receives the strategic attention it deserves. Whether you are seeking litigation support or corporate advisory, our team is committed to upholding the highest standards of legal integrity.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-6">
                <div class="p-4 bg-slate-50 rounded-xl">
                  <div class="text-3xl font-bold text-(--brand-ink) mb-1">Local</div>
                  <div class="text-sm text-slate-500 uppercase tracking-wide font-semibold">Lahore Experts</div>
                </div>
                <div class="p-4 bg-slate-50 rounded-xl">
                  <div class="text-3xl font-bold text-(--brand-ink) mb-1">Central</div>
                  <div class="text-sm text-slate-500 uppercase tracking-wide font-semibold">Near Courts</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-32 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Our Legal Expertise</h2>
            <p class="text-slate-600 max-w-2xl mx-auto text-lg">Comprehensive legal services delivered with precision and a commitment to client success.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-20 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div id="hours" class="scroll-mt-24 bg-white p-8 sm:p-10 rounded-2xl border border-slate-100 shadow-sm">
              <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                Office Hours
              </h2>
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex items-center justify-between py-3 border-b border-slate-50 last:border-0"
                     :class="{ 'font-bold text-(--brand-ink)': todayDay === day }">
                  <span class="flex items-center gap-2">
                    {{ day }}
                    <UBadge v-if="todayDay === day" size="xs" variant="soft" color="blue" class="ml-2">Today</UBadge>
                  </span>
                  <span class="text-slate-600">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                </div>
              </div>
              <p class="mt-8 text-sm text-slate-500 italic">
                Office timings are subject to court schedules. Please call to confirm an appointment.
              </p>
            </div>

            <!-- Location Details -->
            <div id="location" class="scroll-mt-24 space-y-8">
              <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 mb-2">Visit Our Chamber</h2>
              <p class="text-slate-600 text-lg">We are located in the business hub of Lahore Cantt, accessible for all legal consultation.</p>
              
              <div class="flex gap-4 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                <div>
                  <h3 class="font-bold text-slate-900 text-lg mb-1">Office Address</h3>
                  <p class="text-slate-600 leading-relaxed">{{ b?.address }}</p>
                </div>
              </div>

              <div class="flex gap-4 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                <div>
                  <h3 class="font-bold text-slate-900 text-lg mb-1">Direct Line</h3>
                  <a :href="`tel:${b?.phone}`" class="text-xl font-bold text-(--brand-ink) hover:underline">{{ b?.phone }}</a>
                  <p class="text-sm text-slate-500 mt-1">Available during office hours (PKT)</p>
                </div>
              </div>

              <UButton :href="mapsUrl" target="_blank" size="lg" block class="bg-(--brand) hover:bg-(--brand-dark) shadow-lg h-14">
                Get Directions on Google Maps
              </UButton>
            </div>
          </div>

          <!-- Map Embed -->
          <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="mt-16 rounded-3xl overflow-hidden border border-slate-200 shadow-xl h-[400px]">
            <iframe
              width="100%"
              height="100%"
              frameborder="0"
              style="border:0"
              :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${b?.latitude},${b?.longitude || b?.longtitude}`"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              v-if="false"
            ></iframe>
            <!-- Fallback image as API key isn't provided -->
            <div class="w-full h-full bg-slate-100 flex flex-col items-center justify-center p-8 text-center">
              <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
              <h3 class="text-xl font-bold text-slate-800 mb-2">Location Visual</h3>
              <p class="text-slate-500 mb-6 max-w-sm">Chamber 15, Tufail Market, Lahore Cantt (Opposite Cantt Courts)</p>
              <UButton :href="mapsUrl" target="_blank" color="white" class="px-6">View Full Map</UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-32 bg-(--brand-ink) text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold mb-6">Schedule a Legal Consultation</h2>
              <p class="text-blue-100 text-lg mb-10 leading-relaxed max-w-lg">
                Your legal matters deserve professional attention. Fill out the form below or reach us directly via phone. Our chamber staff will coordinate your appointment.
              </p>
              
              <div class="space-y-6">
                <div class="flex items-center gap-4">
                  <div class="size-10 rounded-full bg-white/10 flex items-center justify-center">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <span>{{ b?.emails?.[0] || 'info@gzlegalnexus.example' }}</span>
                </div>
                <div class="flex items-center gap-4">
                  <div class="size-10 rounded-full bg-white/10 flex items-center justify-center">
                    <UIcon name="i-lucide-navigation" class="size-5" />
                  </div>
                  <span>Lahore, Pakistan</span>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 sm:p-10 text-slate-900 shadow-2xl">
              <form @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" aria-hidden="true" tabindex="-1">

                <div class="grid sm:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" required type="text" placeholder="John Doe"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" placeholder="john@example.com"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" placeholder="+92 ..."
                         class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="form.message" required rows="4" placeholder="How can we help you?"
                            class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"></textarea>
                </div>

                <p class="text-xs text-slate-500">
                  This form prepares an email in your default application.
                </p>

                <UButton type="submit" size="xl" block :loading="formStatus === 'sending'" 
                         class="bg-(--brand) hover:bg-(--brand-dark) h-14 text-lg">
                  {{ formStatus === 'success' ? 'Ready to Send' : 'Prepare Message' }}
                </UButton>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl text-center font-medium">
                  Your email app should have opened. If not, contact us at 
                  <span class="font-bold underline">{{ b?.emails?.[0] || b?.phone }}</span>.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 sm:py-32 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm p-2 transition-all">
              <summary class="flex items-center justify-between p-4 cursor-pointer font-bold text-slate-800 list-none outline-hidden">
                Where is G&Z Legal Nexus located?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-4 pb-4 pt-2 text-slate-600 leading-relaxed">
                We are located at Chamber 15, Tufail Market, Lahore Cantt. Our office is conveniently situated directly opposite the Cantt Courts for easy access.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm p-2 transition-all">
              <summary class="flex items-center justify-between p-4 cursor-pointer font-bold text-slate-800 list-none outline-hidden">
                Do I need an appointment for a consultation?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-4 pb-4 pt-2 text-slate-600 leading-relaxed">
                Yes, we recommend scheduling an appointment to ensure that the appropriate legal advisor is available. You can call us at {{ b?.phone }} to book a time.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm p-2 transition-all">
              <summary class="flex items-center justify-between p-4 cursor-pointer font-bold text-slate-800 list-none outline-hidden">
                What are your office timings?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-4 pb-4 pt-2 text-slate-600 leading-relaxed">
                Our standard office hours are Monday to Saturday, from 8:00 AM to 3:00 PM. We remain closed on Sundays.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm p-2 transition-all">
              <summary class="flex items-center justify-between p-4 cursor-pointer font-bold text-slate-800 list-none outline-hidden">
                What types of cases do you handle?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-4 pb-4 pt-2 text-slate-600 leading-relaxed">
                As a versatile law firm, we handle civil litigation, criminal defense, family law, property disputes, and corporate advisory matters.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 sm:py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-full lg:col-span-1">
            <div class="text-2xl font-bold text-white mb-6">G&Z Legal Nexus</div>
            <p class="text-sm leading-relaxed mb-6">
              Strategic legal advocacy and representation near Cantt Courts, Lahore. Committed to excellence in every case.
            </p>
            <div class="flex gap-4">
              <a :href="`tel:${b?.phone}`" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a :href="mapsUrl" target="_blank" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Location</h4>
            <p class="text-sm leading-relaxed mb-4">
              {{ b?.address }}
            </p>
            <p class="text-sm">Lahore, Punjab, PK</p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Contact</h4>
            <div class="space-y-4">
              <a :href="`tel:${b?.phone}`" class="block text-lg font-bold text-white hover:text-blue-400 transition-colors">
                {{ b?.phone }}
              </a>
              <p class="text-xs uppercase tracking-widest text-slate-500 font-bold">Available Mon-Sat</p>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/5 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All Rights Reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Legal Disclaimer</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 shadow-[0_-10px_30px_rgba(0,0,0,0.1)] px-4 py-3 flex gap-3 z-40 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" size="lg" class="grow bg-(--brand) hover:bg-(--brand-dark) h-12">
        <template #leading>
          <UIcon name="i-lucide-phone" />
        </template>
        Call Office
      </UButton>
      <UButton :href="mapsUrl" target="_blank" size="lg" color="white" class="grow h-12">
        <template #leading>
          <UIcon name="i-lucide-map" />
        </template>
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

@layer base {
  html {
    -webkit-tap-highlight-color: transparent;
  }
}

.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}
</style>
