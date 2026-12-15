<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value || {
  title: "G&Z Legal Nexus",
  category: "Law firm",
  categories: ["Law firm"],
  address: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  phone: "+92 345 4219927",
  latitude: 31.5452682,
  longitude: 74.3798302,
  open_hours: {
    Friday: ["8 AM–3 PM"],
    Monday: ["8 AM–3 PM"],
    Saturday: ["8 AM–3 PM"],
    Sunday: ["Closed"],
    Thursday: ["8 AM–3 PM"],
    Tuesday: ["8 AM–3 PM"],
    Wednesday: ["8 AM–3 PM"]
  },
  complete_address: {
    borough: "Cantt",
    street: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts",
    city: "Lahore",
    postal_code: "54810",
    state: "",
    country: "PK"
  },
  timezone: "Asia/Karachi"
})

// Helper functions
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

// SEO & Metadata
const businessTitle = computed(() => cleanString(b.value?.title) || 'G&Z Legal Nexus')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law Firm')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Cantt')

const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${city.value}`)
const seoDescription = computed(() => {
  const loc = cleanString(b.value?.address)
  return `G&Z Legal Nexus is a professional ${businessCategory.value.toLowerCase()} located ${loc ? `at ${loc}` : `in ${city.value}`}. Providing expert legal counsel and representation.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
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
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || 31.5452682,
      longitude: b.value?.longitude || b.value?.longtitude || 74.3798302
    },
    telephone: b.value?.phone || '',
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[0] : '00:00',
      closes: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[1] : '00:00'
    }))
  })
])

// Component Logic
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const date = new Date()
  const options: Intl.DateTimeFormatOptions = { weekday: 'long' }
  const tz = b.value?.timezone || 'Asia/Karachi'
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { ...options, timeZone: tz }).format(date)
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', options).format(date)
  }
})

// Navigation
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Visual assets
const heroImage = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop"
const aboutImage = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop"
const serviceImage = "https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=2070&auto=format&fit=crop"

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}

// Contact Form Logic
const emailRecipients = safeArray<string>(b.value?.emails)
const businessEmail = emailRecipients.length > 0 ? emailRecipients[0] : null

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = ref<Record<string, string>>({})

const validateForm = () => {
  errors.value = {}
  if (!form.value.name.trim()) errors.value.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.value.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.value.message = 'Message is required'
  return Object.keys(errors.value).length === 0
}

const handleSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${businessEmail}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Map Logic
const coords = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude)
  return (lat !== null && lng !== null) ? { lat, lng } : null
})

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const mapUrl = computed(() => {
  if (coords.value) {
    return `https://www.google.com/maps?q=${coords.value.lat},${coords.value.lng}&z=15&output=embed`
  }
  if (b.value?.address) {
    return `https://www.google.com/maps?q=${encodeURIComponent(b.value.address)}&output=embed`
  }
  return null
})

const directionsUrl = computed(() => {
  if (coords.value) return `https://www.google.com/maps/dir/?api=1&destination=${coords.value.lat},${coords.value.lng}`
  if (b.value?.address) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
  return null
})

// Opening Hours Formatting
const formattedHours = computed(() => {
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const hours = b.value?.open_hours || {}
  return order.map(day => ({
    day,
    time: Array.isArray(hours[day]) ? hours[day][0] : 'Closed'
  }))
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" style="--brand: #1e3a8a; --brand-dark: #1e1b4b; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <div class="flex-shrink-0">
            <a href="#" class="text-2xl font-bold tracking-tight text-(--brand-ink)">
              {{ businessTitle }}
            </a>
          </div>
          
          <nav class="hidden md:flex space-x-10">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">
              {{ link.name }}
            </a>
          </nav>
          
          <div class="hidden md:flex items-center">
            <UButton 
              v-if="b?.phone" 
              :to="`tel:${b.phone}`" 
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-2.5 px-6 rounded-lg transition-all"
            >
              Call Now
            </UButton>
          </div>
          
          <div class="md:hidden">
            <button 
              @click="isMenuOpen = !isMenuOpen" 
              class="p-2 text-slate-600 hover:text-slate-900 focus:outline-hidden"
              aria-label="Toggle menu"
              :aria-expanded="isMenuOpen"
            >
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-lg transition-all duration-300">
        <div class="px-4 pt-2 pb-6 space-y-1">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">
            {{ link.name }}
          </a>
          <div class="pt-4 px-3">
            <UButton v-if="b?.phone" :to="`tel:${b.phone}`" block class="bg-(--brand) text-white py-3">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 py-24 sm:py-32 overflow-hidden min-h-[80vh] flex items-center">
        <div class="absolute inset-0 z-0">
          <img 
            :src="heroImage" 
            class="w-full h-full object-cover opacity-30" 
            alt="Law firm interior" 
            loading="eager"
            fetchpriority="high"
            @error="handleImageError"
          >
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60 to-transparent"></div>
        </div>
        
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center md:text-left">
          <div class="max-w-3xl">
            <UBadge v-if="businessCategory" class="mb-6 bg-blue-500/10 text-blue-400 border border-blue-500/20 px-3 py-1 text-sm font-medium">
              {{ businessCategory }}
            </UBadge>
            <h1 class="text-4xl sm:text-6xl font-extrabold text-white tracking-tight text-balance leading-tight">
              Strategic Legal Support <span class="text-blue-400">Opposite Cantt Courts</span>
            </h1>
            <p class="mt-6 text-xl text-slate-300 text-pretty leading-relaxed">
              {{ businessTitle }} provides dedicated legal representation in Lahore. We specialize in navigating the complexities of the legal system with professionalism and integrity.
            </p>
            <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
              <UButton 
                v-if="b?.phone" 
                :to="`tel:${b.phone}`" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl font-bold shadow-lg shadow-blue-900/20"
              >
                Immediate Consultation
              </UButton>
              <UButton 
                href="#services" 
                variant="outline" 
                size="xl" 
                class="text-white border-white/30 hover:bg-white/10 px-8 py-4 rounded-xl font-bold"
              >
                Our Expertise
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-8 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Location</p>
              <p class="text-sm font-bold text-slate-900">{{ borough }}, {{ city }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Primary Focus</p>
              <p class="text-sm font-bold text-slate-900">{{ businessCategory }}</p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Today's Hours</p>
              <p class="text-sm font-bold text-slate-900" v-if="mounted && todayDay">
                {{ b?.open_hours?.[todayDay]?.[0] || 'Closed' }}
              </p>
            </div>
            <div class="text-center md:text-left">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Consultation</p>
              <p class="text-sm font-bold text-slate-900">Available Mon-Sat</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl">
                <img :src="aboutImage" class="w-full h-full object-cover" alt="Professional law office" loading="lazy" @error="handleImageError">
              </div>
              <div class="absolute -bottom-6 -right-6 bg-(--brand) p-8 rounded-3xl shadow-xl hidden lg:block">
                <p class="text-white text-3xl font-bold">Chamber 15</p>
                <p class="text-blue-200 text-sm">Tufail Market Presence</p>
              </div>
            </div>
            
            <div class="space-y-8">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 leading-tight">
                Cornerstone Legal Support in Lahore's Cantt District
              </h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed text-pretty">
                <p>
                  Strategically located opposite the Cantt Courts, {{ businessTitle }} serves as a vital resource for individuals and businesses seeking reliable legal representation. Our proximity to the judicial heart of Lahore Cantt allows us to offer uniquely responsive services to our clients.
                </p>
                <p>
                  Whether you are dealing with a civil dispute, require criminal defense, or need precise legal documentation, our chamber at Tufail Market is equipped to handle your case with the gravity it deserves. We believe in transparency, ethics, and a client-first approach to litigation.
                </p>
              </div>
              
              <ul class="space-y-4">
                <li v-for="item in ['Convenient location opposite Cantt Courts', 'Specialized civil and criminal counsel', 'Professional documentation services']" :key="item" class="flex items-center gap-3">
                  <div class="flex-shrink-0 size-6 bg-green-100 text-green-600 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-semibold text-slate-700">{{ item }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold text-slate-900 sm:text-4xl">Legal Expertise You Can Depend On</h2>
            <p class="mt-4 text-lg text-slate-600">Our firm provides comprehensive legal solutions tailored to the specific needs of our clients within the Lahore jurisdiction.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in [
              { title: 'Court Representation', desc: 'Direct legal advocacy at Cantt Courts and surrounding jurisdictions for a variety of legal matters.', icon: 'i-lucide-gavel' },
              { title: 'Litigation & Disputes', desc: 'Providing professional counsel for civil disputes, property matters, and commercial litigation cases.', icon: 'i-lucide-scale' },
              { title: 'Criminal Defense', desc: 'Dedicated protection of your legal rights with rigorous defense strategies in criminal proceedings.', icon: 'i-lucide-shield-alert' },
              { title: 'Family Law', desc: 'Compassionate and professional handling of family-related legal issues, including marriage and succession.', icon: 'i-lucide-users' },
              { title: 'Legal Documentation', desc: 'Preparation of affidavits, contracts, and power of attorney with meticulous attention to detail.', icon: 'i-lucide-file-text' },
              { title: 'Legal Consultation', desc: 'In-depth advice to help you understand your legal standing and choose the best path forward.', icon: 'i-lucide-message-square' }
            ]" :key="service.title" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand) relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <img :src="serviceImage" class="w-full h-full object-cover" alt="Legal background" loading="lazy">
        </div>
        <div class="relative z-10 max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-3xl sm:text-4xl font-bold text-white mb-6">Need Immediate Legal Assistance?</h2>
          <p class="text-blue-100 text-lg mb-10 leading-relaxed">
            Our legal team is ready to discuss your case. Located opposite Cantt Courts, we offer timely consultations for urgent matters.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton v-if="b?.phone" :to="`tel:${b.phone}`" size="xl" class="bg-white text-(--brand-ink) hover:bg-blue-50 px-10 py-4 font-bold rounded-xl">
              Call {{ b.phone }}
            </UButton>
            <UButton href="#contact" variant="outline" size="xl" class="text-white border-white/30 hover:bg-white/10 px-10 py-4 font-bold rounded-xl">
              Send an Enquiry
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Where to Find Us</h2>
              <p class="text-lg text-slate-600 mb-10 text-pretty">
                Visit our chamber at Tufail Market. We are conveniently situated directly opposite the Cantt Courts, making it easy for clients to meet us before or after court hearings.
              </p>
              
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="flex-shrink-0 size-12 bg-slate-50 text-(--brand-ink) rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 mb-1">Our Address</h3>
                    <p class="text-slate-600 leading-relaxed">{{ b?.address }}</p>
                    <a v-if="directionsUrl" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-3 inline-flex items-center text-(--brand-ink) font-bold hover:underline">
                      Get Directions <UIcon name="i-lucide-arrow-right" class="ml-1 size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex-shrink-0 size-12 bg-slate-50 text-(--brand-ink) rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold text-slate-900 mb-4">Office Hours</h3>
                    <div class="grid grid-cols-2 gap-y-3 max-w-sm">
                      <template v-for="day in formattedHours" :key="day.day">
                        <span :class="['text-sm', day.day === todayDay ? 'font-bold text-blue-600' : 'text-slate-500']">{{ day.day }}</span>
                        <span :class="['text-sm text-right', day.day === todayDay ? 'font-bold text-blue-600' : 'text-slate-900']">{{ day.time }}</span>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="rounded-3xl overflow-hidden border border-slate-100 shadow-xl h-[400px] lg:h-full min-h-[400px]">
              <iframe 
                v-if="mapUrl" 
                :src="mapUrl" 
                class="w-full h-full border-0" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="G&Z Legal Nexus Location Map"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center p-8 text-center">
                <p class="text-slate-500 font-medium">Map information currently unavailable. Please use the address listed above.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Contact Our Chambers</h2>
              <p class="text-lg text-slate-600 mb-10 text-pretty">
                Take the first step towards resolving your legal matters. Reach out to us via phone or visit our office during working hours for a consultation.
              </p>
              
              <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 space-y-6">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="size-10 bg-blue-50 text-(--brand-ink) rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="businessEmail" class="flex items-center gap-4">
                  <div class="size-10 bg-blue-50 text-(--brand-ink) rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Email</p>
                    <a :href="`mailto:${businessEmail}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ businessEmail }}</a>
                  </div>
                </div>

                <div class="pt-6 border-t border-slate-100">
                  <h4 class="font-bold text-slate-900 mb-4">Why Consult with Us?</h4>
                  <ul class="space-y-3">
                    <li v-for="point in ['Professional Discretion', 'Transparent Advice', 'In-depth Jurisdiction Knowledge']" :key="point" class="flex items-center gap-2 text-slate-600">
                      <UIcon name="i-lucide-check-circle" class="size-4 text-blue-500" />
                      <span>{{ point }}</span>
                    </li>
                  </ul>
                </div>
              </div>
            </div>

            <div>
              <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-slate-100">
                <div v-if="formStatus === 'success'" class="py-12 text-center" aria-live="polite">
                  <div class="size-16 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                    <UIcon name="i-lucide-check" class="size-8" />
                  </div>
                  <h3 class="text-2xl font-bold text-slate-900 mb-4">Request Initiated</h3>
                  <p class="text-slate-600 mb-8">
                    Your email application should have opened with your message. If it did not, please contact us directly at <strong>{{ businessEmail || b?.phone }}</strong>.
                  </p>
                  <UButton @click="formStatus = 'idle'" variant="soft" class="text-blue-600">
                    Submit Another Request
                  </UButton>
                </div>

                <form v-else @submit.prevent="handleSubmit" class="space-y-6">
                  <h3 class="text-2xl font-bold text-slate-900 mb-6">Enquiry Form</h3>
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input type="text" v-model="form.website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        placeholder="Your Name"
                        :aria-invalid="!!errors.name"
                        :aria-describedby="errors.name ? 'name-error' : undefined"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      >
                      <p v-if="errors.name" id="name-error" class="text-xs text-red-500 font-medium">{{ errors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="your@email.com"
                        :aria-invalid="!!errors.email"
                        :aria-describedby="errors.email ? 'email-error' : undefined"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      >
                      <p v-if="errors.email" id="email-error" class="text-xs text-red-500 font-medium">{{ errors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="+92 XXX XXXXXXX"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-bold text-slate-700">How can we help? *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Briefly describe your legal requirement..."
                      :aria-invalid="!!errors.message"
                      :aria-describedby="errors.message ? 'message-error' : undefined"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    ></textarea>
                    <p v-if="errors.message" id="message-error" class="text-xs text-red-500 font-medium">{{ errors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit" 
                      block 
                      size="xl" 
                      :disabled="formStatus === 'sending'"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-transform active:scale-95"
                    >
                      <span v-if="formStatus === 'sending'">Preparing Email...</span>
                      <span v-else>Request Consultation</span>
                    </UButton>
                    <p class="mt-4 text-xs text-center text-slate-500">
                      This form prepares a message in your email application.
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
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <h2 class="text-2xl font-bold mb-6">{{ businessTitle }}</h2>
            <p class="text-slate-400 max-w-md text-pretty leading-relaxed">
              Serving the legal needs of Lahore from our chamber at Tufail Market. Dedicated to providing professional legal representation and accessible counsel for civil, criminal, and documentation matters.
            </p>
          </div>
          
          <div>
            <h3 class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-6">Quick Links</h3>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-300 hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h3 class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-6">Visit Our Chamber</h3>
            <p class="text-slate-300 mb-4">{{ b?.address }}</p>
            <p v-if="b?.phone" class="text-slate-300 font-bold">{{ b.phone }}</p>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-slate-500 text-sm">
            &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
          </p>
          <div class="flex items-center gap-6">
            <span class="text-slate-500 text-sm">{{ businessCategory }}</span>
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-500 hover:text-white text-sm">View on Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-2xl flex gap-3">
      <UButton v-if="b?.phone" :to="`tel:${b.phone}`" block size="xl" class="grow bg-(--brand) text-white font-bold rounded-xl">
        <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
      </UButton>
      <UButton v-if="directionsUrl" :to="directionsUrl" block size="xl" class="grow bg-slate-100 text-slate-900 font-bold rounded-xl">
        <UIcon name="i-lucide-map" class="mr-2" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #1e1b4b;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}
</style>

</template>
