<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Types for Defensive Programming
interface Address {
  street?: string
  city?: string
  state?: string
  postal_code?: string
  country?: string
  borough?: string
}

interface OpenHours {
  [key: string]: string[] | string
}

interface BusinessInfo {
  title?: string
  category?: string
  categories?: string[]
  address?: string
  complete_address?: Address
  phone?: string
  web_site?: string
  open_hours?: OpenHours
  latitude?: number
  longitude?: number
  longtitude?: number
  timezone?: string
  link?: string
  images?: string[]
  thumbnail?: string
}

// Data Fetching
const { data: live } = await useFetch<BusinessInfo>('/api/info.json', {
  default: () => null
})

// Fallback / Hardcoded Data from prompt
const initialData: BusinessInfo = {
  title: "G&Z Legal Nexus",
  category: "Law firm",
  categories: ["Law firm"],
  address: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  phone: "+92 345 4219927",
  open_hours: {
    "Friday": ["8 AM–3 PM"],
    "Monday": ["8 AM–3 PM"],
    "Saturday": ["8 AM–3 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["8 AM–3 PM"],
    "Tuesday": ["8 AM–3 PM"],
    "Wednesday": ["8 AM–3 PM"]
  },
  complete_address: {
    borough: "Cantt",
    street: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts",
    city: "Lahore",
    postal_code: "54810",
    country: "PK"
  },
  latitude: 31.5452682,
  longitude: 74.3798302,
  timezone: "Asia/Karachi"
}

const b = computed(() => live.value || initialData)

// Helpers
const clean = (val: any): string => typeof val === 'string' ? val.trim() : ''
const isFull = (val: any): boolean => !!clean(val)

const businessName = computed(() => clean(b.value?.title) || 'G&Z Legal Nexus')
const businessCategory = computed(() => clean(b.value?.category) || 'Law Firm')
const phoneNumber = computed(() => clean(b.value?.phone))
const displayAddress = computed(() => clean(b.value?.address))

const mapsUrl = computed(() => {
  const lat = b.value?.latitude || 31.5452682
  const lng = b.value?.longitude || b.value?.longtitude || 74.3798302
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  if (displayAddress.value) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(displayAddress.value)}`
  return '#'
})

// SEO
useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in Lahore Cantt`,
  description: `Professional legal services at G&Z Legal Nexus, Lahore. Located opposite Cantt courts, providing expert legal advice and advocacy in Pakistan.`,
  ogTitle: `${businessName.value} | Legal Advocacy in Lahore`,
  ogDescription: `Reliable legal representation and consultation at G&Z Legal Nexus. Conveniently located near the Cantt courts in Lahore.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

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

useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    "@type": "LegalService",
    name: businessName.value,
    address: {
      "@type": "PostalAddress",
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    telephone: phoneNumber.value,
    geo: {
      "@type": "GeoCoordinates",
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    }
  })
])

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// UI State
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Hours', href: '#hours' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' },
]

// Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContact = () => {
  formStatus.value = 'sending'
  formError.value = ''

  if (form.website) {
    // Honeypot triggered
    setTimeout(() => { formStatus.value = 'success' }, 800)
    return
  }

  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    formError.value = 'Please fill in all required fields.'
    return
  }

  const subject = encodeURIComponent(`Legal Inquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:?to=&subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formError.value = 'Could not open your email application. Please contact us directly.'
  }
}

// Brand Styles
const brandStyles = {
  '--brand': '#1e3a8a', // Deep Navy
  '--brand-dark': '#172554',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e3a8a'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900" :style="brandStyles">
    
    <!-- Accessibility: Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 h-16 md:h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex-shrink-0 flex items-center gap-2">
          <div class="size-8 md:size-10 bg-(--brand) text-white rounded flex items-center justify-center font-bold text-lg md:text-xl shrink-0">
            GZ
          </div>
          <span class="font-bold text-lg md:text-xl tracking-tight text-slate-900 leading-none">
            G&Z Legal Nexus
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton 
            v-if="phoneNumber"
            :to="`tel:${phoneNumber}`"
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-lg px-5 py-2 font-semibold shadow-sm transition-all active:scale-95"
          >
            Call Office
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl overflow-hidden z-50">
          <div class="p-4 flex flex-col gap-1">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click="isMenuOpen = false"
              class="px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-lg transition-colors"
            >
              {{ link.name }}
            </a>
            <div class="mt-2 p-2 pt-4 border-t border-slate-100">
              <UButton 
                v-if="phoneNumber"
                :to="`tel:${phoneNumber}`"
                block
                class="bg-(--brand) text-white py-3 rounded-xl font-bold flex justify-center items-center gap-2"
              >
                <UIcon name="i-lucide-phone" /> Call Now
              </UButton>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-16 md:pt-24 md:pb-32 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="z-10 text-center md:text-left space-y-6 md:space-y-8">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs md:text-sm font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-scale" /> {{ businessCategory }}
            </div>
            <h1 class="text-4xl md:text-6xl font-bold text-slate-900 leading-[1.1] text-pretty">
              Comprehensive Legal Solutions in the Heart of <span class="text-(--brand-ink)">Lahore</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 leading-relaxed text-pretty max-w-2xl mx-auto md:mx-0">
              G&Z Legal Nexus provides professional legal advocacy and strategic consultation. Located opposite the Cantt Courts, we offer accessible and dedicated legal support for your professional and personal needs.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start pt-4">
              <UButton 
                href="#contact"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl text-lg font-bold shadow-lg shadow-blue-900/10 transition-all hover:-translate-y-0.5 active:translate-y-0"
              >
                Send an Enquiry
              </UButton>
              <UButton 
                v-if="phoneNumber"
                :to="`tel:${phoneNumber}`"
                variant="outline"
                class="border-slate-300 text-slate-700 hover:bg-white hover:border-(--brand) px-8 py-4 rounded-xl text-lg font-bold bg-white transition-all"
              >
                Book Consultation
              </UButton>
            </div>
            
            <!-- Quick Info -->
            <div class="flex flex-wrap justify-center md:justify-start gap-x-8 gap-y-4 pt-8 border-t border-slate-200">
              <div v-if="b.complete_address?.city" class="flex items-center gap-2 text-slate-500">
                <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                <span class="text-sm font-medium">{{ b.complete_address.city }}, {{ b.complete_address.borough || 'Cantt' }}</span>
              </div>
              <div class="flex items-center gap-2 text-slate-500">
                <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                <span class="text-sm font-medium">Open Mon - Sat</span>
              </div>
            </div>
          </div>

          <!-- Hero Image -->
          <div class="relative group">
            <div class="absolute -inset-1 bg-linear-to-tr from-blue-600 to-indigo-400 rounded-3xl blur-2xl opacity-10 group-hover:opacity-20 transition-opacity"></div>
            <div class="relative bg-white p-2 rounded-3xl shadow-2xl overflow-hidden aspect-4/3 md:aspect-square">
              <img 
                src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1200&auto=format&fit=crop"
                alt="Law library and legal scales representing professional legal advocacy"
                class="w-full h-full object-cover rounded-2xl"
                loading="eager"
                fetchpriority="high"
                width="800"
                height="800"
                referrerpolicy="no-referrer"
              >
              <div class="absolute bottom-6 right-6 bg-white/90 backdrop-blur-md p-4 rounded-2xl shadow-xl border border-white/20 hidden lg:block">
                <div class="flex items-center gap-3">
                  <div class="size-10 bg-blue-100 rounded-full flex items-center justify-center text-blue-700">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-bold uppercase tracking-tighter">Office Status</p>
                    <p class="text-sm font-bold text-slate-900">Registered Law Firm</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-3xl md:text-4xl font-bold text-slate-900 leading-tight">
                  Strategic Legal Counsel Located at the Core of <span class="text-(--brand-ink)">Lahore Cantt</span>
                </h2>
                <div class="h-1.5 w-20 bg-(--brand) rounded-full"></div>
              </div>
              
              <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
                <p>
                  G&Z Legal Nexus is a established law firm dedicated to providing high-quality legal representation and advisory services. Based in the Tufail Market area of Lahore, our office is strategically positioned opposite the Cantt Courts to ensure maximum accessibility for clients requiring litigation support.
                </p>
                <p>
                  Our practice is built on a foundation of integrity, expertise, and a deep understanding of the Pakistani legal system. Whether you require professional consultation or strategic advocacy, our team is committed to navigating complex legal landscapes on your behalf.
                </p>
              </div>

              <div class="grid sm:grid-cols-2 gap-6 pt-4">
                <div class="flex gap-4">
                  <div class="shrink-0 size-10 rounded-lg bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pinned" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Prime Location</h4>
                    <p class="text-sm text-slate-500">Opposite Cantt courts for easy access to judicial proceedings.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 size-10 rounded-lg bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-message-square" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Expert Advice</h4>
                    <p class="text-sm text-slate-500">Dedicated legal consultation tailored to your specific requirements.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl">
              <img 
                src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=1000&auto=format&fit=crop"
                alt="Professional legal consultation taking place in a modern office"
                class="w-full h-full object-cover"
                loading="lazy"
                width="600"
                height="600"
                referrerpolicy="no-referrer"
              >
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 to-transparent"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-32 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16 md:mb-24">
            <h2 class="text-3xl md:text-5xl font-bold leading-tight">Professional Legal Offerings</h2>
            <p class="text-slate-400 text-lg">Providing specialized services across multiple legal domains to ensure comprehensive protection for our clients.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors group">
              <div class="size-14 rounded-2xl bg-blue-500/20 text-blue-400 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-gavel" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-3">Litigation Support</h3>
              <p class="text-slate-400 leading-relaxed">Expert representation in various courts of law. Our proximity to Cantt Courts allows for seamless management of your legal cases and judicial appearances.</p>
            </div>
            
            <!-- Service 2 -->
            <div class="p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors group">
              <div class="size-14 rounded-2xl bg-indigo-500/20 text-indigo-400 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-briefcase" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-3">Corporate Advisory</h3>
              <p class="text-slate-400 leading-relaxed">Strategic legal advice for businesses and organizations. From contract drafting to compliance and regulatory matters in the local business environment.</p>
            </div>

            <!-- Service 3 -->
            <div class="p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 transition-colors group">
              <div class="size-14 rounded-2xl bg-teal-500/20 text-teal-400 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-users" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-3">Legal Consultation</h3>
              <p class="text-slate-400 leading-relaxed">One-on-one sessions to discuss your legal concerns. We provide clear, honest, and actionable advice to help you make informed decisions about your legal matters.</p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <p class="text-slate-500 text-sm italic">Note: Services are provided during office hours and by appointment.</p>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          
          <!-- Opening Hours -->
          <div class="space-y-8">
            <div class="space-y-4">
              <h2 class="text-3xl font-bold text-slate-900">Office Hours</h2>
              <p class="text-slate-600">Plan your visit during our regular operating hours. We recommend calling ahead to schedule a session with our legal team.</p>
            </div>
            
            <div class="bg-slate-50 rounded-3xl p-8 space-y-4 border border-slate-100">
              <div v-for="(hours, day) in b.open_hours" :key="day" 
                class="flex items-center justify-between py-3 border-b border-slate-200 last:border-0"
                :class="{ 'text-(--brand-ink) font-bold bg-white -mx-4 px-4 rounded-xl shadow-sm': currentDay === day }"
              >
                <div class="flex items-center gap-3">
                  <UIcon v-if="currentDay === day" name="i-lucide-calendar-check" />
                  <span class="font-medium">{{ day }}</span>
                </div>
                <span :class="hours[0] === 'Closed' ? 'text-slate-400' : 'text-slate-700'">
                  {{ hours[0] }}
                </span>
              </div>
            </div>
            <p v-if="phoneNumber" class="text-sm text-slate-500 flex items-center gap-2">
              <UIcon name="i-lucide-info" /> For urgent legal matters outside these hours, please contact {{ phoneNumber }}.
            </p>
          </div>

          <!-- Location Detail -->
          <div id="location" class="space-y-8 scroll-mt-20">
            <div class="space-y-4">
              <h2 class="text-3xl font-bold text-slate-900">Our Location</h2>
              <p class="text-slate-600">Conveniently situated in the Cantt area of Lahore, right across from the judicial center.</p>
            </div>

            <div class="space-y-6">
              <div class="flex gap-4 p-6 rounded-2xl bg-white shadow-md border border-slate-100">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900">Address</h4>
                  <p class="text-slate-600">{{ displayAddress }}</p>
                  <UButton 
                    :href="mapsUrl" 
                    target="_blank"
                    variant="link"
                    class="p-0 text-(--brand-ink) font-bold mt-2 flex items-center gap-1 group"
                  >
                    Get Directions <UIcon name="i-lucide-arrow-up-right" class="group-hover:translate-x-0.5 group-hover:-translate-y-0.5 transition-transform" />
                  </UButton>
                </div>
              </div>

              <!-- Map Placeholder / Embed -->
              <div class="h-[300px] rounded-3xl overflow-hidden border border-slate-200 bg-slate-100 relative group">
                <iframe
                  v-if="b.latitude && (b.longitude || b.longtitude)"
                  :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.latitude},${b.longitude || b.longtitude}&zoom=15&maptype=roadmap`"
                  class="w-full h-full grayscale hover:grayscale-0 transition-all duration-500"
                  frameborder="0"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center space-y-4">
                   <UIcon name="i-lucide-map" class="size-12 text-slate-300" />
                   <p class="text-slate-400 font-medium">Map view not available. Use the direct link for directions.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 md:py-32 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl font-bold text-slate-900">Frequently Asked Questions</h2>
            <p class="text-slate-600">Common questions about visiting G&Z Legal Nexus and our services.</p>
          </div>

          <div class="space-y-4">
            <UAccordion
              variant="ghost"
              :items="[
                { 
                  label: 'Where is G&Z Legal Nexus located?', 
                  content: `We are located at Chamber 15, Tufail Market, Tufail Road in Lahore Cantt, directly opposite the Cantt Courts. Our central location makes it convenient for court-related matters.`,
                  defaultOpen: true
                },
                { 
                  label: 'Do I need an appointment for a consultation?', 
                  content: 'While we welcome walk-ins during office hours, we highly recommend scheduling an appointment to ensure a dedicated legal professional is available to discuss your case in detail.' 
                },
                { 
                  label: 'What are your office hours?', 
                  content: 'Our office is open from Monday to Saturday, 8:00 AM to 3:00 PM. We are closed on Sundays.' 
                },
                { 
                  label: 'How can I contact the firm for legal help?', 
                  content: 'You can reach us by calling +92 345 4219927 or by using the contact form below to send an enquiry. We aim to respond to all website enquiries promptly.' 
                }
              ]"
              :ui="{ 
                wrapper: 'bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm',
                item: { padding: 'px-6 py-4', base: 'text-slate-600 leading-relaxed' },
                button: { base: 'px-6 py-5 text-slate-900 font-bold hover:bg-slate-50 transition-colors', label: 'text-lg' }
              }"
            />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-5 gap-16">
            
            <div class="lg:col-span-2 space-y-10">
              <div class="space-y-4">
                <h2 class="text-4xl font-bold text-slate-900">Let's Discuss Your Legal Matter</h2>
                <p class="text-slate-600 text-lg">Reach out to us today for a professional consultation. Our legal team is ready to assist you with dedicated advocacy and clear strategic advice.</p>
              </div>

              <div class="space-y-6">
                <div v-if="phoneNumber" class="flex gap-4 p-6 rounded-2xl bg-white shadow-md border border-slate-100 group transition-all hover:shadow-lg">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 group-hover:scale-110 transition-transform">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-bold uppercase">Phone Number</p>
                    <a :href="`tel:${phoneNumber}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ phoneNumber }}</a>
                  </div>
                </div>

                <div class="flex gap-4 p-6 rounded-2xl bg-white shadow-md border border-slate-100 group transition-all hover:shadow-lg">
                  <div class="size-12 rounded-xl bg-slate-100 text-slate-500 flex items-center justify-center shrink-0 group-hover:scale-110 transition-transform">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-bold uppercase">Business Hours</p>
                    <p class="text-lg font-bold text-slate-900">Mon - Sat: 8 AM - 3 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-3">
              <div class="bg-white p-8 md:p-12 rounded-3xl shadow-2xl border border-slate-100 relative overflow-hidden">
                <div class="absolute top-0 left-0 w-full h-1.5 bg-(--brand)"></div>
                
                <div v-if="formStatus === 'success'" class="text-center py-12 space-y-6 animate-in fade-in zoom-in duration-300" aria-live="polite">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <div class="space-y-2">
                    <h3 class="text-2xl font-bold text-slate-900">Message Prepared</h3>
                    <p class="text-slate-600 max-w-sm mx-auto">Your email application should have opened. If it didn't, please send your message directly to our phone number or visit our office.</p>
                  </div>
                  <UButton @click="formStatus = 'idle'" variant="soft" class="text-(--brand-ink) font-bold">Send Another Message</UButton>
                </div>

                <form v-else @submit.prevent="handleContact" class="space-y-6">
                  <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        v-model="form.name"
                        id="name" 
                        type="text" 
                        required
                        maxlength="100"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand)/5 transition-all outline-hidden"
                        placeholder="Your name"
                        autocomplete="name"
                      >
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        v-model="form.email"
                        id="email" 
                        type="email" 
                        required
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand)/5 transition-all outline-hidden"
                        placeholder="email@example.com"
                        autocomplete="email"
                      >
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone_field" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      v-model="form.phone"
                      id="phone_field" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand)/5 transition-all outline-hidden"
                      placeholder="+92 XXX XXXXXXX"
                      autocomplete="tel"
                    >
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                    <textarea 
                      v-model="form.message"
                      id="message" 
                      rows="4" 
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand)/5 transition-all outline-hidden resize-none"
                      placeholder="Briefly describe your legal inquiry..."
                    ></textarea>
                  </div>

                  <div v-if="formError" class="p-4 bg-red-50 text-red-700 rounded-xl text-sm font-medium flex items-center gap-2" aria-live="assertive">
                    <UIcon name="i-lucide-alert-circle" /> {{ formError }}
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit"
                      block
                      :loading="formStatus === 'sending'"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 rounded-xl text-lg font-bold shadow-lg shadow-blue-900/10 transition-all"
                    >
                      Open Email App to Send
                    </UButton>
                    <p class="text-center text-xs text-slate-400 mt-4">
                      Note: This form prepares an email in your default application. You must press "Send" in your email app.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16 md:py-24 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-white/10 text-white rounded flex items-center justify-center font-bold">GZ</div>
              <span class="text-white font-bold text-xl tracking-tight">G&Z Legal Nexus</span>
            </div>
            <p class="text-sm leading-relaxed">
              Professional legal advocacy and consulting firm based in Lahore. Committed to providing strategic legal solutions with a focus on integrity and expertise.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Office Details</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="shrink-0 text-white/40" />
                <span>{{ displayAddress }}</span>
              </li>
              <li v-if="phoneNumber" class="flex gap-3">
                <UIcon name="i-lucide-phone" class="shrink-0 text-white/40" />
                <span>{{ phoneNumber }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Practice Status</h4>
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/5 border border-white/10 text-xs font-medium text-white mb-4">
              <span class="size-2 rounded-full bg-green-500"></span> Registered Office
            </div>
            <p class="text-xs">Providing legal advocacy across various courts in Lahore and strategic counsel for diverse legal matters.</p>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:row items-center justify-between gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Legal Disclaimer</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 p-4 pb-[env(safe-area-inset-bottom,16px)] bg-linear-to-t from-white via-white/95 to-transparent pointer-events-none">
      <div class="flex gap-3 pointer-events-auto">
        <UButton 
          v-if="phoneNumber"
          :to="`tel:${phoneNumber}`"
          class="flex-1 bg-(--brand) text-white h-12 rounded-xl font-bold flex items-center justify-center gap-2 shadow-xl shadow-blue-900/20"
        >
          <UIcon name="i-lucide-phone" /> Call Office
        </UButton>
        <UButton 
          :href="mapsUrl"
          target="_blank"
          variant="outline"
          class="flex-1 bg-white border-slate-200 text-slate-700 h-12 rounded-xl font-bold flex items-center justify-center gap-2 shadow-xl"
        >
          <UIcon name="i-lucide-map" /> Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Integration */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
