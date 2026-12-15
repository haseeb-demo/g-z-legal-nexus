<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Defensive Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single Source of Truth
const b = computed(() => {
  const data = live.value || {
    title: "G&Z Legal Nexus",
    category: "Law firm",
    categories: ["Law firm"],
    address: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
    phone: "+92 345 4219927",
    latitude: 31.5452682,
    longitude: 74.3798302,
    longtitude: 74.3798302,
    timezone: "Asia/Karachi",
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
    }
  }
  return data
})

// State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  try {
    const options: Intl.DateTimeFormatOptions = { weekday: 'long' }
    const tz = b.value?.timezone || 'UTC'
    todayDay.value = new Intl.DateTimeFormat('en-US', { ...options, timeZone: tz }).format(new Date())
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Computed SEO & Links
const businessTitle = computed(() => cleanString(b.value?.title) || 'G&Z Legal Nexus')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law firm')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessEmail = computed(() => safeArray<string>(b.value?.emails)?.[0] || '')
const mapsUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? b.value?.longtitude)
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  const addr = encodeURIComponent(cleanString(b.value?.address))
  return addr ? `https://www.google.com/maps/dir/?api=1&destination=${addr}` : '#'
})

const isClosed = computed(() => b.value?.status?.toLowerCase().includes('closed'))

// SEO
useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional legal services at ${businessTitle.value} in ${businessCity.value}. Located near Cantt Courts, providing expert legal advocacy and consultation.`,
  ogTitle: `${businessTitle.value} | Legal Advocacy in ${businessCity.value}`,
  ogDescription: `Dedicated legal representation and counsel at ${businessTitle.value}. Conveniently located near Cantt Courts, Lahore.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// OG Images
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

// Schema
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    telephone: b.value?.phone,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude ?? b.value?.longtitude
    }
  })
])

// Form Handler
const handleSubmit = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailto = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`
  window.location.href = mailto
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

// Navigation
const navLinks = computed(() => {
  const links = [
    { label: 'About', to: '#about' },
    { label: 'Services', to: '#services' }
  ]
  if (b.value?.open_hours) links.push({ label: 'Hours', to: '#hours' })
  links.push({ label: 'Location', to: '#location' })
  links.push({ label: 'Contact', to: '#contact' })
  return links
})
</script>

<template>
  <div class="min-h-dvh font-sans text-slate-900 bg-white selection:bg-slate-200"
    style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    
    <!-- Header -->
    <header class="fixed top-0 z-50 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-slate-900">{{ businessTitle }}</a>
        
        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" 
             class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="businessPhone && !isClosed" :href="`tel:${businessPhone}`" color="neutral" size="lg" class="rounded-full bg-(--brand) hover:bg-(--brand-dark) text-white border-none">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button class="md:hidden p-2 text-slate-600" @click="isMenuOpen = !isMenuOpen" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="isMenuOpen = false"
               class="text-lg font-medium text-slate-700 py-2 border-b border-slate-50 last:border-0">
              {{ link.label }}
            </a>
            <UButton v-if="businessPhone && !isClosed" :href="`tel:${businessPhone}`" block color="neutral" size="xl" class="mt-4 bg-(--brand) text-white border-none">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main class="pt-20">
      <!-- Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1920" 
               alt="Legal Advocacy" 
               class="size-full object-cover brightness-[0.4]"
               width="1920" height="1080"
               fetchpriority="high" loading="eager"
               referrerpolicy="no-referrer" />
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 w-full py-20 text-center md:text-left">
          <div class="max-w-2xl">
            <UBadge color="neutral" variant="soft" class="mb-4 bg-white/10 text-white border-none backdrop-blur-md">
              Professional Legal Counsel
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-bold text-white mb-6 tracking-tight text-balance">
              {{ businessTitle }}
            </h1>
            <p class="text-xl text-slate-200 mb-10 leading-relaxed text-pretty">
              Providing expert legal advocacy and committed representation in {{ businessCity }}. Conveniently located near the Cantt Courts to serve your legal needs with integrity.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
              <UButton v-if="businessPhone && !isClosed" :href="`tel:${businessPhone}`" size="xl" class="px-8 bg-white text-slate-900 hover:bg-slate-100 border-none rounded-lg font-bold">
                Consult With Us
              </UButton>
              <UButton :href="mapsUrl" target="_blank" size="xl" variant="outline" class="px-8 border-white text-white hover:bg-white/10 rounded-lg">
                Find Our Office
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center md:items-start">
              <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Category</span>
              <span class="text-slate-900 font-semibold">{{ businessCategory }}</span>
            </div>
            <div class="flex flex-col items-center md:items-start">
              <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Location</span>
              <span class="text-slate-900 font-semibold">{{ businessCity }}, Pakistan</span>
            </div>
            <div v-if="b.open_hours?.[todayDay]" class="flex flex-col items-center md:items-start">
              <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Today's Hours</span>
              <span class="text-slate-900 font-semibold">{{ safeArray(b.open_hours[todayDay])[0] }}</span>
            </div>
            <div class="flex flex-col items-center md:items-start">
              <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Neighborhood</span>
              <span class="text-slate-900 font-semibold">{{ b.complete_address?.borough || 'Cantt' }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-6 tracking-tight">Legal Excellence in the Heart of Lahore</h2>
              <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
                <p>
                  {{ businessTitle }} is a premier legal firm situated in the Cantt district of Lahore. We pride ourselves on our strategic location opposite the Cantt Courts, allowing us to provide timely and effective legal support to our clients.
                </p>
                <p>
                  Our firm is built on the pillars of professional integrity, meticulous research, and aggressive advocacy. Whether you require consultation for personal matters or representation in complex litigation, we are dedicated to navigating the legal landscape on your behalf.
                </p>
              </div>
              <div class="mt-8 flex flex-wrap gap-4">
                <div v-for="attr in ['Litigation Support', 'Legal Consultation', 'Strategic Advocacy']" :key="attr" class="flex items-center gap-2 text-slate-700 bg-slate-50 px-4 py-2 rounded-lg border border-slate-100">
                  <UIcon name="i-lucide-check-circle" class="text-slate-500" />
                  <span class="text-sm font-medium">{{ attr }}</span>
                </div>
              </div>
            </div>
            <div class="relative rounded-2xl overflow-hidden shadow-2xl bg-slate-200 aspect-4/3">
              <img src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800" 
                   alt="Law Office Interior" 
                   class="size-full object-cover" 
                   width="800" height="600"
                   loading="lazy"
                   referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-6 tracking-tight">Our Areas of Practice</h2>
            <p class="text-slate-400 text-lg">
              Providing comprehensive legal support tailored to the specific needs of individuals and businesses in Lahore.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 bg-slate-800 rounded-2xl border border-slate-700 hover:border-slate-500 transition-colors">
              <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-scale" class="size-6 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4">Legal Advocacy</h3>
              <p class="text-slate-400 leading-relaxed">
                Expert representation in various legal forums, ensuring your voice is heard and your rights are protected with strategic counsel.
              </p>
            </div>
            <div class="p-8 bg-slate-800 rounded-2xl border border-slate-700 hover:border-slate-500 transition-colors">
              <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-gavel" class="size-6 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4">Litigation Support</h3>
              <p class="text-slate-400 leading-relaxed">
                Comprehensive support throughout the litigation process, from initial case preparation to final resolution in the courts.
              </p>
            </div>
            <div class="p-8 bg-slate-800 rounded-2xl border border-slate-700 hover:border-slate-500 transition-colors">
              <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-file-text" class="size-6 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4">Professional Consultation</h3>
              <p class="text-slate-400 leading-relaxed">
                Reliable advice and documentation services for personal and corporate legal matters, focused on clarity and precision.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row gap-16 items-start">
            <div class="md:w-1/3">
              <h2 class="text-3xl font-bold text-slate-900 mb-6 tracking-tight">Dedicated to Your Case</h2>
              <p class="text-slate-600 mb-8">
                Choosing the right legal partner is critical. We offer the experience and local knowledge necessary to achieve the best possible outcomes.
              </p>
              <UButton v-if="businessPhone" :href="`tel:${businessPhone}`" size="xl" class="bg-(--brand) text-white border-none rounded-lg">
                Book a Consultation
              </UButton>
            </div>
            <div class="md:w-2/3 grid sm:grid-cols-2 gap-x-12 gap-y-12">
              <div class="space-y-4">
                <h3 class="text-lg font-bold text-slate-900">Proximity to Courts</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Located directly opposite the Cantt Courts, we provide immediate accessibility for urgent legal matters and hearings.
                </p>
              </div>
              <div class="space-y-4">
                <h3 class="text-lg font-bold text-slate-900">Professional Integrity</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  We maintain the highest standards of ethics and confidentiality in every case we handle, ensuring your trust is well-placed.
                </p>
              </div>
              <div class="space-y-4">
                <h3 class="text-lg font-bold text-slate-900">Local Expertise</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Deep understanding of the local legal system in Lahore and the specific procedures of the Cantt district.
                </p>
              </div>
              <div class="space-y-4">
                <h3 class="text-lg font-bold text-slate-900">Client-Centric Focus</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Every legal strategy we develop is tailored to the unique goals and circumstances of our clients.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white p-8 md:p-12 rounded-3xl shadow-sm border border-slate-100">
            <div class="text-center mb-10">
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Consultation Hours</h2>
              <p class="text-slate-500">We are available for meetings and court appearances during the following times.</p>
            </div>
            
            <div class="space-y-4">
              <div v-for="(hours, day) in b.open_hours" :key="day" 
                   class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                   :class="{ 'font-bold text-slate-900': todayDay === day }">
                <span class="flex items-center gap-3">
                  <span v-if="todayDay === day" class="size-2 bg-blue-600 rounded-full animate-pulse"></span>
                  {{ day }}
                </span>
                <span class="text-slate-600">
                  <template v-if="hours[0] === 'Closed'">
                    <UBadge color="neutral" variant="soft" class="text-xs uppercase font-bold tracking-tighter">Closed</UBadge>
                  </template>
                  <template v-else>
                    {{ hours[0] }}
                  </template>
                </span>
              </div>
            </div>
            
            <div class="mt-10 p-4 bg-slate-50 rounded-xl flex items-start gap-3">
              <UIcon name="i-lucide-info" class="size-5 text-slate-400 mt-0.5" />
              <p class="text-xs text-slate-500 leading-relaxed">
                * Timings may vary based on court schedules and public holidays. We recommend scheduling an appointment via phone prior to visiting.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-5 gap-12 items-center">
            <div class="lg:col-span-2 order-2 lg:order-1">
              <h2 class="text-3xl font-bold text-slate-900 mb-6 tracking-tight">Visit Our Chambers</h2>
              <p class="text-slate-600 mb-8 text-lg">
                Our office is located in the Tufail Market, conveniently situated directly across from the Lahore Cantt Courts.
              </p>
              
              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 bg-slate-100 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-slate-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600 text-sm leading-relaxed">{{ b.address }}</p>
                  </div>
                </div>
                
                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="size-10 bg-slate-100 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-slate-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Direct Contact</h4>
                    <p class="text-slate-600 text-sm leading-relaxed">{{ businessPhone }}</p>
                  </div>
                </div>
              </div>
              
              <div class="mt-10">
                <UButton :href="mapsUrl" target="_blank" block size="xl" class="bg-slate-900 text-white border-none rounded-xl py-4">
                  <UIcon name="i-lucide-navigation" class="mr-2" />
                  Get Navigation Directions
                </UButton>
              </div>
            </div>
            
            <div class="lg:col-span-3 order-1 lg:order-2">
              <div class="aspect-video w-full rounded-3xl overflow-hidden shadow-lg border border-slate-200 bg-slate-100">
                <iframe
                  v-if="safeNumber(b.latitude) && safeNumber(b.longitude ?? b.longtitude)"
                  :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.latitude},${b.longitude ?? b.longtitude}&zoom=16`"
                  class="size-full border-0"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="size-full flex items-center justify-center text-slate-400">
                  <UIcon name="i-lucide-map" class="size-12 mb-2" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12 bg-white rounded-3xl overflow-hidden shadow-xl border border-slate-100">
            <div class="p-8 md:p-12 bg-slate-900 text-white">
              <h2 class="text-3xl font-bold mb-6">Schedule Your Consultation</h2>
              <p class="text-slate-400 mb-10 text-lg leading-relaxed">
                Contact us today to discuss your legal requirements. Our team is ready to provide the professional advocacy you deserve.
              </p>
              
              <div class="space-y-8">
                <div v-if="businessPhone" class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-white/10 flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 uppercase font-bold tracking-widest">Call Us</p>
                    <a :href="`tel:${businessPhone}`" class="text-xl font-medium hover:text-blue-400">{{ businessPhone }}</a>
                  </div>
                </div>
                
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-white/10 flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 uppercase font-bold tracking-widest">Consultation Hours</p>
                    <p class="text-xl font-medium">Mon - Sat, 8:00 AM - 3:00 PM</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="p-8 md:p-12">
              <form v-if="businessEmail" @submit.prevent="handleSubmit" class="space-y-5">
                <div>
                  <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name</label>
                  <input id="name" v-model="form.name" type="text" required maxlength="100" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-slate-900 focus:outline-hidden transition-all" placeholder="Enter your name" />
                </div>
                <div>
                  <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address</label>
                  <input id="email" v-model="form.email" type="email" required maxlength="254" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-slate-900 focus:outline-hidden transition-all" placeholder="your@email.com" />
                </div>
                <div>
                  <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-slate-900 focus:outline-hidden transition-all" placeholder="+92 ..." />
                </div>
                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Legal Inquiry</label>
                  <textarea id="message" v-model="form.message" required maxlength="2000" rows="4" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-slate-900 focus:outline-hidden transition-all resize-none" placeholder="How can we assist you?"></textarea>
                </div>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="contactStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium animate-pulse">
                  Your email application has been opened. Please complete the send action there.
                </div>
                <div v-else-if="contactStatus === 'error'" class="p-4 bg-red-50 text-red-700 rounded-xl text-sm">
                  Failed to open email app. Please contact us directly at {{ businessEmail }}.
                </div>

                <button type="submit" :disabled="contactStatus === 'sending'" class="w-full py-4 bg-slate-900 text-white font-bold rounded-xl hover:bg-black transition-colors disabled:opacity-50">
                  {{ contactStatus === 'sending' ? 'Preparing Email...' : 'Open Email App to Send' }}
                </button>
                <p class="text-center text-xs text-slate-400">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
              <div v-else class="h-full flex flex-col items-center justify-center text-center p-6 space-y-6">
                <UIcon name="i-lucide-info" class="size-16 text-slate-200" />
                <h3 class="text-xl font-bold text-slate-900">Direct Inquiries</h3>
                <p class="text-slate-500">
                  For all legal matters and consultations, please visit our chambers or contact us directly via telephone.
                </p>
                <UButton v-if="businessPhone" :href="`tel:${businessPhone}`" size="xl" class="bg-slate-900 text-white rounded-xl">
                  Call Now: {{ businessPhone }}
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <a href="#" class="text-2xl font-bold text-slate-900 mb-6 block">{{ businessTitle }}</a>
            <p class="text-slate-500 max-w-sm leading-relaxed">
              A dedicated law firm based in Lahore Cantt, providing expert legal counsel and representation across from the Cantt Courts. Committed to integrity and justice.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase text-xs tracking-widest">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-slate-500 hover:text-slate-900 transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase text-xs tracking-widest">Visit Us</h4>
            <p class="text-slate-500 text-sm leading-relaxed mb-4">{{ b.address }}</p>
            <p class="text-slate-900 font-bold">{{ businessPhone }}</p>
          </div>
        </div>
        <div class="border-t border-slate-50 pt-10 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-slate-400 text-sm">&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-slate-600 transition-colors">
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div v-if="!isClosed" class="md:hidden fixed bottom-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 flex gap-4 z-[100] pb-[calc(12px+env(safe-area-inset-bottom))]">
      <UButton v-if="businessPhone" :href="`tel:${businessPhone}`" block size="xl" class="flex-1 bg-(--brand) text-white border-none rounded-xl">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call Now
      </UButton>
      <UButton :href="mapsUrl" target="_blank" block size="xl" variant="outline" class="flex-1 border-slate-200 text-slate-900 rounded-xl">
        <UIcon name="i-lucide-map" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

/* Custom scrollbar for better visual quality */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}
</style>
