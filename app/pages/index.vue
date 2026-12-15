<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const EMBEDDED_DATA = {
  title: "G&Z Legal Nexus",
  category: "Law firm",
  categories: ["Law firm"],
  address: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  phone: "+92 345 4219927",
  plus_code: "G9WH+4W Lahore, Pakistan",
  latitude: 31.5452682,
  longitude: 74.3798302,
  longtitude: 74.3798302,
  timezone: "Asia/Karachi",
  open_hours: {
    Monday: ["8 AM–3 PM"],
    Tuesday: ["8 AM–3 PM"],
    Wednesday: ["8 AM–3 PM"],
    Thursday: ["8 AM–3 PM"],
    Friday: ["8 AM–3 PM"],
    Saturday: ["8 AM–3 PM"],
    Sunday: ["Closed"]
  },
  complete_address: {
    street: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts",
    borough: "Cantt",
    city: "Lahore",
    postal_code: "54810",
    state: "",
    country: "PK"
  },
  link: "https://www.google.com/maps/place/G%26Z+Legal+Nexus/data=!4m7!3m6!1s0x3919059f0b1899f9:0x8c18ca419250829b!8m2!3d31.5452682!4d74.3798302!16s%2Fg%2F11fp3lsm_h!19sChIJ-ZkYC58FGTkRm4JQkkHKGIw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  review_count: 0,
  review_rating: 0,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 0 },
  user_reviews: [],
  images: [],
  thumbnail: "",
  description: "",
  web_site: "",
  emails: null
}

// Fetch runtime JSON with fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
}).catch(() => ({ data: ref(null) }))

// Single source of truth
const b = computed(() => liveData.value || EMBEDDED_DATA)

// Data Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived Business Properties
const businessName = computed(() => cleanString(b.value?.title) || 'G&Z Legal Nexus')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law Firm')
const fullAddress = computed(() => cleanString(b.value?.address) || 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan')
const phoneNumber = computed(() => cleanString(b.value?.phone) || '+92 345 4219927')
const phoneTelHref = computed(() => phoneNumber.value ? `tel:${phoneNumber.value.replace(/[^+\d]/g, '')}` : '')
const mapUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`)

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapEmbedSrc = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
})

// Hours Handling
const rawHours = computed(() => b.value?.open_hours || {})
const daysList = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const todayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const now = new Date()
    const dayStr = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz }).format(now)
    todayName.value = dayStr
  } catch {
    const now = new Date()
    todayName.value = daysList[(now.getDay() + 6) % 7]
  }
})

function getDayHours(day: string): string {
  const h = rawHours.value?.[day]
  if (Array.isArray(h) && h.length > 0) {
    return h.map(item => cleanString(item)).filter(Boolean).join(', ')
  }
  if (typeof h === 'string') return cleanString(h)
  return day === 'Sunday' ? 'Closed' : '8 AM–3 PM'
}

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Contact Form State & Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = cleanString(formState.value.name)
  if (!trimmedName) {
    formErrors.value.name = 'Full name is required.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must not exceed 100 characters.'
    valid = false
  }

  const trimmedEmail = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Email address is required.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email must not exceed 254 characters.'
    valid = false
  }

  const trimmedMessage = formState.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Message content is required.'
    valid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message must not exceed 2000 characters.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for your enquiry. Your mail client application has been prepared.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipient = cleanString(b.value?.emails?.[0]) || 'contact@gzlegalnexus.com'
  const subject = encodeURIComponent(`Legal Enquiry from ${cleanString(formState.value.name)} via Website`)
  const bodyText = `Name: ${cleanString(formState.value.name)}
Email: ${cleanString(formState.value.email)}
Phone: ${cleanString(formState.value.phone) || 'Not provided'}

Message:
${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application has been launched with your enquiry. If it did not open automatically, please reach us directly at ${phoneNumber.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch your mail application. Please call us directly at ${phoneNumber.value} or visit our chamber during office hours.`
  }
}

// Image Fallbacks with Error Handling
const loadedImages = ref<Record<string, boolean>>({
  hero: true,
  chamber: true,
  court: true,
  consultation: true,
  library: true
})

function handleImageError(key: string) {
  loadedImages.value[key] = false
}

// SEO & Metadata
const seoTitle = `${businessName.value} | ${businessCategory.value} in Lahore Cantt`
const seoDescription = `G&Z Legal Nexus is a distinguished law firm located at Chamber 15, Tufail Market, opposite Cantt Courts in Lahore. Dedicated legal consultation and advocacy services.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Lahore',
      addressRegion: 'Punjab',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '54810',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value ?? 31.5452682,
      longitude: lng.value ?? 74.3798302
    },
    telephone: phoneNumber.value,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '08:00',
        closes: '15:00'
      }
    ]
  })
])

// FAQ Items Data
const faqItems = [
  {
    q: 'Where is G&Z Legal Nexus located in Lahore?',
    a: `G&Z Legal Nexus is situated at Chamber 15, Tufail Market, Tufail Road, directly opposite the Cantt Courts in Lahore Cantt (Postal Code 54810), Pakistan.`
  },
  {
    q: 'What are the operating chamber hours?',
    a: 'Our chamber is open Monday through Saturday from 8:00 AM to 3:00 PM. We remain closed on Sundays and official public holidays.'
  },
  {
    q: 'How can I schedule a legal consultation?',
    a: `You can reach our chamber directly by calling ${phoneNumber.value} during working hours or by filling out the online contact enquiry form on this page to prepare your mail message.`
  },
  {
    q: 'What advantage does proximity to Cantt Courts provide?',
    a: 'Our chamber location directly opposite the Cantt Courts enables quick filing, timely court attendance, efficient case follow-ups, and convenient access for clients attending court proceedings.'
  },
  {
    q: 'What documents should I bring for a initial legal consultation?',
    a: 'It is recommended to bring all relevant legal notices, contracts, court orders, identity documents, and relevant correspondence related to your legal query.'
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-800 selection:text-white"
    style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #f0f4f8; --brand-ink: #1e3a8a;"
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-slate-900 text-white rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-amber-500"
    >
      Skip to main content
    </a>

    <!-- Header / Sticky Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-200 shadow-xs transition-colors">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Title & Tagline -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-slate-900 rounded-md p-1">
          <div class="size-10 rounded-sm bg-slate-900 text-amber-500 flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-slate-800 transition-colors">
            G&Z
          </div>
          <div>
            <span class="block text-xl font-serif font-bold text-slate-900 tracking-tight leading-none">
              {{ businessName }}
            </span>
            <span class="block text-xs text-slate-500 uppercase tracking-widest font-semibold mt-1">
              Law Firm · Lahore Cantt
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Practice Areas</a>
          <a href="#why-us" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Why Choose Us</a>
          <a href="#hours" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Hours</a>
          <a href="#location" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Location</a>
          <a href="#faq" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">FAQ</a>
          <a href="#contact" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Contact</a>
        </nav>

        <!-- Header Call CTA -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="phoneTelHref" 
            class="inline-flex items-center justify-center gap-2 px-5 py-2.5 text-sm font-semibold text-white bg-slate-900 hover:bg-slate-800 rounded-md shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
            <span>Call Chamber</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          type="button" 
          class="md:hidden inline-flex items-center justify-center p-2 rounded-md text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-show="isMobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          About Firm
        </a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Practice Areas
        </a>
        <a 
          href="#why-us" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a 
          href="#faq" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a 
          href="#contact" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-slate-900 border-b border-slate-100"
          @click="closeMobileMenu"
        >
          Contact Chamber
        </a>
        <div class="pt-2">
          <a 
            :href="phoneTelHref" 
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 text-base font-semibold text-white bg-slate-900 rounded-md shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 text-amber-400" />
            <span>Call {{ phoneNumber }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 sm:py-24 lg:py-32">
        <!-- Background Overlay Decorative Pattern -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Hero Text Column -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-slate-800/80 border border-slate-700/60 text-xs font-semibold text-amber-400 tracking-wide uppercase">
                <UIcon name="i-lucide-scale" class="size-4" />
                <span>Advocates & Legal Consultants</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-white tracking-tight leading-tight">
                {{ businessName }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-300 leading-relaxed font-light max-w-2xl">
                Dedicated legal counsel and advocate services located at Chamber 15, Tufail Market, directly opposite the Cantt Courts in Lahore. Professional, rigorous, and accessible legal representation.
              </p>

              <!-- Hero CTAs -->
              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a 
                  :href="phoneTelHref" 
                  class="inline-flex items-center justify-center gap-3 px-6 py-3.5 text-base font-semibold text-slate-900 bg-amber-400 hover:bg-amber-300 rounded-md shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-amber-400 focus:ring-offset-2 focus:ring-offset-slate-900"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call Chamber Now</span>
                </a>
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-white bg-slate-800 hover:bg-slate-700 border border-slate-700 rounded-md transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-400" />
                  <span>Send Legal Enquiry</span>
                </a>
              </div>

              <!-- Quick Info Badges -->
              <div class="pt-8 border-t border-slate-800 grid grid-cols-1 sm:grid-cols-2 gap-4 text-sm text-slate-300">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-400 shrink-0" />
                  <span>Opposite Cantt Courts, Lahore</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-amber-400 shrink-0" />
                  <span>Mon–Sat: 8:00 AM – 3:00 PM</span>
                </div>
              </div>
            </div>

            <!-- Right Hero Visual Column -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-xl overflow-hidden shadow-2xl border border-slate-800 bg-slate-800">
                <img 
                  v-if="loadedImages.hero"
                  src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1200&q=80" 
                  alt="Legal books and scale of justice illustrating legal counsel at G&Z Legal Nexus" 
                  width="1200" 
                  height="800" 
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 object-cover"
                  @error="handleImageError('hero')"
                />
                <div v-else class="w-full h-80 sm:h-96 bg-slate-800 flex items-center justify-center p-8 text-center">
                  <UIcon name="i-lucide-scale" class="size-20 text-slate-600 mb-2" />
                </div>
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent"></div>
                <div class="absolute bottom-0 left-0 right-0 p-6">
                  <span class="text-xs font-semibold uppercase tracking-wider text-amber-400 block mb-1">Chamber 15 · Tufail Market</span>
                  <p class="text-sm font-medium text-white">Positioned adjacent to Cantt Courts for swift legal representation.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-amber-50 border-y border-amber-200/80 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-center sm:text-left">
            <div class="flex items-center gap-4 justify-center sm:justify-start">
              <div class="size-12 rounded-lg bg-amber-100 text-amber-900 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-landmark" class="size-6" />
              </div>
              <div>
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Prime Location</h3>
                <p class="text-xs text-slate-600 mt-0.5">Opposite Cantt Courts, Lahore</p>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center sm:justify-start">
              <div class="size-12 rounded-lg bg-amber-100 text-amber-900 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-file-text" class="size-6" />
              </div>
              <div>
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Legal Advisory</h3>
                <p class="text-xs text-slate-600 mt-0.5">Comprehensive Advocacy</p>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center sm:justify-start">
              <div class="size-12 rounded-lg bg-amber-100 text-amber-900 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-calendar" class="size-6" />
              </div>
              <div>
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Chamber Hours</h3>
                <p class="text-xs text-slate-600 mt-0.5">Mon–Sat: 8:00 AM – 3:00 PM</p>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center sm:justify-start">
              <div class="size-12 rounded-lg bg-amber-100 text-amber-900 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone" class="size-6" />
              </div>
              <div>
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Direct Contact</h3>
                <p class="text-xs text-slate-600 mt-0.5">{{ phoneNumber }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Text Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-bold text-amber-700 uppercase tracking-widest block">About Our Practice</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                  Legal Representation Rooted in Professional Advocacy & Proximity
                </h2>
              </div>

              <p class="text-base sm:text-lg text-slate-700 leading-relaxed">
                G&Z Legal Nexus operates as a professional law firm located in Chamber 15 at Tufail Market on Tufail Road in Lahore Cantt. Situated directly opposite the Cantt Courts, our practice provides legal guidance, advocate consultation, and courtroom representation tailored to individual and organizational legal requirements.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                Navigating legal procedures requires diligent preparation, thorough documentation, and a clear understanding of procedural requirements. Our strategic location near the judicial complex enables efficient management of case filings, hearing attendances, and client legal consultations during active court hours.
              </p>

              <div class="bg-slate-50 border-l-4 border-slate-900 p-5 rounded-r-md">
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider mb-1">Office Location Highlights</h3>
                <p class="text-sm text-slate-600">
                  Located in the heart of Lahore Cantt at Chamber 15, Tufail Market (Postal Code 54810), providing convenient access for clients across Lahore requiring prompt legal advice.
                </p>
              </div>
            </div>

            <!-- Image Visual -->
            <div class="lg:col-span-5">
              <div class="relative rounded-xl overflow-hidden shadow-lg border border-slate-200">
                <img 
                  v-if="loadedImages.consultation"
                  src="https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=800&q=80" 
                  alt="Professional consultation room illustrating legal client services at G&Z Legal Nexus" 
                  width="800" 
                  height="600" 
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 object-cover"
                  @error="handleImageError('consultation')"
                />
                <div v-else class="w-full h-80 sm:h-96 bg-slate-100 flex items-center justify-center p-6 text-center">
                  <UIcon name="i-lucide-building-2" class="size-16 text-slate-400" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES / PRACTICE AREAS SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold text-amber-700 uppercase tracking-widest block">Legal Practice Focus</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Legal Advisory & Advocacy Services
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              G&Z Legal Nexus provides structured legal support, documentation, and court advocacy for clients navigating legal matters in Lahore.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Practice Card 1 -->
            <div class="bg-white rounded-lg p-8 shadow-xs border border-slate-200 space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-gavel" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900">Litigation & Court Advocacy</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Representation before local judicial forums and Cantt Courts. Handling legal filings, motion preparation, hearing arguments, and case proceedings with procedural rigor.
              </p>
            </div>

            <!-- Practice Card 2 -->
            <div class="bg-white rounded-lg p-8 shadow-xs border border-slate-200 space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-file-signature" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900">Legal Documentation & Drafting</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Drafting legal agreements, notices, petitions, affidavits, and formal instruments ensuring clarity, legal validity, and alignment with prevailing statutory regulations.
              </p>
            </div>

            <!-- Practice Card 3 -->
            <div class="bg-white rounded-lg p-8 shadow-xs border border-slate-200 space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-slate-900">Client Legal Consultation</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                In-person legal assessments at Chamber 15. Reviewing case merits, explaining legal rights, procedural remedies, and outlining strategic courses of action.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section class="py-16 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-10">
            <span class="text-xs font-bold text-amber-700 uppercase tracking-widest block">Visual Environment</span>
            <h2 class="text-2xl sm:text-3xl font-serif font-bold text-slate-900 mt-1">
              Chamber & Legal Practice Environment
            </h2>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div class="rounded-lg overflow-hidden border border-slate-200 shadow-xs h-64">
              <img 
                v-if="loadedImages.library"
                src="https://images.unsplash.com/photo-1453728013993-6d66e9c9123a?auto=format&fit=crop&w=800&q=80" 
                alt="Scale of justice symbolizing legal fairness" 
                width="800" 
                height="600" 
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                @error="handleImageError('library')"
              />
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center">
                <UIcon name="i-lucide-book-open" class="size-12 text-slate-400" />
              </div>
            </div>

            <div class="rounded-lg overflow-hidden border border-slate-200 shadow-xs h-64">
              <img 
                v-if="loadedImages.chamber"
                src="https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=800&q=80" 
                alt="Legal library volumes and case references" 
                width="800" 
                height="600" 
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                @error="handleImageError('chamber')"
              />
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center">
                <UIcon name="i-lucide-library" class="size-12 text-slate-400" />
              </div>
            </div>

            <div class="rounded-lg overflow-hidden border border-slate-200 shadow-xs h-64 sm:col-span-2 lg:col-span-1">
              <img 
                v-if="loadedImages.court"
                src="https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=800&q=80" 
                alt="Document preparation desk" 
                width="800" 
                height="600" 
                decoding="async"
                loading="lazy"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                @error="handleImageError('court')"
              />
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center">
                <UIcon name="i-lucide-file-check" class="size-12 text-slate-400" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-us" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold text-amber-400 uppercase tracking-widest block">Firm Strengths</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white tracking-tight">
              Why Consult G&Z Legal Nexus
            </h2>
            <p class="text-base text-slate-300">
              Clear commitments defined by court accessibility, structured consultation, and responsive communication.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-slate-800/80 border border-slate-700 p-8 rounded-lg space-y-4">
              <div class="size-12 rounded-lg bg-amber-400 text-slate-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-white">Direct Cantt Courts Proximity</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Located at Chamber 15 directly opposite Cantt Courts in Lahore, minimizing travel delays for court appearances and enabling efficient case updates.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 p-8 rounded-lg space-y-4">
              <div class="size-12 rounded-lg bg-amber-400 text-slate-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-white">Structured & Objective Advice</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Transparent evaluations of legal options, procedural risks, and required documentation before initiating legal steps.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 p-8 rounded-lg space-y-4">
              <div class="size-12 rounded-lg bg-amber-400 text-slate-900 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-clock-4" class="size-6" />
              </div>
              <h3 class="text-xl font-serif font-bold text-white">Consistent Working Hours</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Open Monday through Saturday from 8:00 AM to 3:00 PM, aligning with active court timings for client availability.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-amber-400 text-slate-900 py-12 sm:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight">
            Require Legal Counsel or Court Representation?
          </h2>
          <p class="text-base sm:text-lg max-w-2xl mx-auto font-medium text-slate-800">
            Visit our chamber at Tufail Market opposite Cantt Courts or call directly to discuss your legal requirements.
          </p>
          <div class="pt-2 flex flex-col sm:flex-row justify-center gap-4">
            <a 
              :href="phoneTelHref" 
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-white bg-slate-900 hover:bg-slate-800 rounded-md shadow-md transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-amber-400" />
              <span>Call {{ phoneNumber }}</span>
            </a>
            <a 
              :href="mapUrl" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-slate-900 bg-white hover:bg-slate-100 rounded-md shadow-xs transition-colors"
            >
              <UIcon name="i-lucide-navigation" class="size-5 text-slate-700" />
              <span>Get Directions to Chamber</span>
            </a>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-white scroll-mt-20 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <span class="text-xs font-bold text-amber-700 uppercase tracking-widest block">Working Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Chamber Hours
            </h2>
            <p class="text-base text-slate-600">
              Our chamber operates during regular judicial business hours from Monday to Saturday.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-slate-50 border border-slate-200 rounded-xl p-6 sm:p-8 shadow-xs">
            <div class="divide-y divide-slate-200">
              <div 
                v-for="day in daysList" 
                :key="day" 
                class="py-3.5 flex items-center justify-between text-sm sm:text-base"
                :class="todayName === day ? 'font-bold text-slate-900 bg-amber-50/80 -mx-4 px-4 rounded-md border border-amber-200/60' : 'text-slate-700'"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-full bg-amber-200 text-amber-900 font-bold uppercase tracking-wider">
                    Today
                  </span>
                </div>
                <span :class="getDayHours(day) === 'Closed' ? 'text-rose-600 font-semibold' : 'text-slate-900 font-medium'">
                  {{ getDayHours(day) }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Address Details -->
            <div class="lg:col-span-5 space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-bold text-amber-700 uppercase tracking-widest block">Find Our Chamber</span>
                <h2 class="text-3xl font-serif font-bold text-slate-900 tracking-tight">
                  Chamber Location & Access
                </h2>
              </div>

              <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                G&Z Legal Nexus is situated in Lahore Cantt at Chamber 15 in Tufail Market along Tufail Road, positioned directly opposite the Cantt Courts complex.
              </p>

              <div class="bg-white p-6 rounded-lg border border-slate-200 space-y-4 shadow-xs">
                <div class="flex items-start gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-amber-600 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase">Address</h3>
                    <p class="text-sm text-slate-700 mt-1 leading-relaxed">{{ fullAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 pt-4 border-t border-slate-100">
                  <UIcon name="i-lucide-phone" class="size-6 text-amber-600 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase">Telephone</h3>
                    <p class="text-sm text-slate-700 mt-1">
                      <a :href="phoneTelHref" class="text-slate-900 font-semibold hover:underline">
                        {{ phoneNumber }}
                      </a>
                    </p>
                  </div>
                </div>
              </div>

              <a 
                :href="mapUrl" 
                target="_blank" 
                rel="noopener noreferrer" 
                class="inline-flex items-center justify-center gap-2 w-full px-5 py-3 text-sm font-semibold text-white bg-slate-900 hover:bg-slate-800 rounded-md shadow-sm transition-colors"
              >
                <UIcon name="i-lucide-external-link" class="size-4 text-amber-400" />
                <span>Open in Google Maps</span>
              </a>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7">
              <div class="w-full h-96 sm:h-112 rounded-xl overflow-hidden border border-slate-300 shadow-md bg-slate-200">
                <iframe 
                  title="G&Z Legal Nexus Location Map"
                  :src="mapEmbedSrc" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <span class="text-xs font-bold text-amber-700 uppercase tracking-widest block">Client Information</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx" 
              class="group bg-slate-50 rounded-lg border border-slate-200 p-6 transition-colors [&[open]]:bg-amber-50/50 [&[open]]:border-amber-200"
            >
              <summary class="flex items-center justify-between font-serif font-bold text-slate-900 text-lg cursor-pointer list-none focus:outline-hidden">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform duration-200" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <span class="text-xs font-bold text-amber-400 uppercase tracking-widest block">Get in Touch</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white tracking-tight">
                  Contact G&Z Legal Nexus
                </h2>
                <p class="text-slate-300 text-base leading-relaxed">
                  For legal inquiries or consultation appointments, contact our chamber directly by phone or submit your query via the message form.
                </p>
              </div>

              <div class="space-y-4 text-sm text-slate-300">
                <div class="flex items-start gap-4 p-4 rounded-lg bg-slate-800 border border-slate-700">
                  <UIcon name="i-lucide-building-2" class="size-6 text-amber-400 shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-white font-medium mb-1">Chamber Address</strong>
                    <span>Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan</span>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-lg bg-slate-800 border border-slate-700">
                  <UIcon name="i-lucide-phone-call" class="size-6 text-amber-400 shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-white font-medium mb-1">Telephone</strong>
                    <a :href="phoneTelHref" class="text-white hover:text-amber-400 font-semibold transition-colors">
                      {{ phoneNumber }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-lg bg-slate-800 border border-slate-700">
                  <UIcon name="i-lucide-clock" class="size-6 text-amber-400 shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-white font-medium mb-1">Working Hours</strong>
                    <span>Monday – Saturday: 8:00 AM – 3:00 PM (Sunday Closed)</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7 bg-white text-slate-900 p-8 sm:p-10 rounded-xl shadow-xl border border-slate-200">
              <h3 class="text-2xl font-serif font-bold text-slate-900 mb-2">
                Send a Legal Enquiry
              </h3>
              <p class="text-sm text-slate-600 mb-6">
                Fill out the form below. Submitting this form prepares your message in your default email client application to send directly to our chamber.
              </p>

              <!-- Accessible Alert Feedback -->
              <div 
                v-if="formStatus === 'success' || formStatus === 'error'" 
                aria-live="polite" 
                class="mb-6 p-4 rounded-md text-sm font-medium"
                :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border border-emerald-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
              >
                {{ formFeedbackMessage }}
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <input 
                  type="text" 
                  name="website" 
                  v-model="formState.website" 
                  tabindex="-1" 
                  autocomplete="off" 
                  aria-hidden="true" 
                  class="sr-only" 
                />

                <!-- Full Name -->
                <div>
                  <label for="contact-name" class="block text-xs font-bold text-slate-900 uppercase tracking-wider mb-1">
                    Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    id="contact-name" 
                    type="text" 
                    v-model="formState.name" 
                    required 
                    maxlength="100" 
                    autocomplete="name"
                    class="w-full px-4 py-2.5 rounded-md border text-slate-900 bg-white shadow-xs focus:ring-2 focus:ring-slate-900 focus:outline-hidden"
                    :class="formErrors.name ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                  />
                  <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 mt-1">{{ formErrors.name }}</p>
                </div>

                <!-- Email Address -->
                <div>
                  <label for="contact-email" class="block text-xs font-bold text-slate-900 uppercase tracking-wider mb-1">
                    Email Address <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    id="contact-email" 
                    type="email" 
                    v-model="formState.email" 
                    required 
                    maxlength="254" 
                    autocomplete="email"
                    class="w-full px-4 py-2.5 rounded-md border text-slate-900 bg-white shadow-xs focus:ring-2 focus:ring-slate-900 focus:outline-hidden"
                    :class="formErrors.email ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'err-email' : undefined"
                  />
                  <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 mt-1">{{ formErrors.email }}</p>
                </div>

                <!-- Phone Number (Optional) -->
                <div>
                  <label for="contact-phone" class="block text-xs font-bold text-slate-900 uppercase tracking-wider mb-1">
                    Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                  </label>
                  <input 
                    id="contact-phone" 
                    type="tel" 
                    v-model="formState.phone" 
                    maxlength="30" 
                    autocomplete="tel"
                    class="w-full px-4 py-2.5 rounded-md border border-slate-300 text-slate-900 bg-white shadow-xs focus:ring-2 focus:ring-slate-900 focus:outline-hidden"
                  />
                </div>

                <!-- Message -->
                <div>
                  <label for="contact-message" class="block text-xs font-bold text-slate-900 uppercase tracking-wider mb-1">
                    Enquiry Message <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="contact-message" 
                    v-model="formState.message" 
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="w-full px-4 py-2.5 rounded-md border text-slate-900 bg-white shadow-xs focus:ring-2 focus:ring-slate-900 focus:outline-hidden resize-y"
                    :class="formErrors.message ? 'border-rose-500' : 'border-slate-300'"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-message' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="err-message" class="text-xs text-rose-600 mt-1">{{ formErrors.message }}</p>
                </div>

                <!-- Guidance note -->
                <p class="text-xs text-slate-500">
                  Note: Clicking submit launches your default mail application with your enquiry pre-filled to send directly to our office.
                </p>

                <!-- Submit Button -->
                <button 
                  type="submit" 
                  :disabled="formStatus === 'sending'"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-white bg-slate-900 hover:bg-slate-800 disabled:opacity-50 rounded-md shadow-md transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                >
                  <UIcon name="i-lucide-send" class="size-5 text-amber-400" />
                  <span>Prepare Email Message</span>
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-slate-900">
          <div class="md:col-span-6 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-xs bg-slate-800 text-amber-400 flex items-center justify-center font-serif font-bold text-base">
                G&Z
              </div>
              <span class="text-xl font-serif font-bold text-white tracking-tight">
                {{ businessName }}
              </span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed max-w-md">
              Chamber 15, Tufail Market, opposite Cantt Courts, Lahore Cantt, 54810, Pakistan. Professional law firm providing legal advice, documentation, and court advocacy.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h4 class="text-xs font-bold text-white uppercase tracking-widest">Navigation</h4>
            <ul class="space-y-1 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Chamber Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h4 class="text-xs font-bold text-white uppercase tracking-widest">Office Hours</h4>
            <p class="text-sm text-slate-400">Monday – Saturday</p>
            <p class="text-sm font-semibold text-white">8:00 AM – 3:00 PM</p>
            <p class="text-sm text-slate-500 pt-2">Sunday: Closed</p>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p>Law Firm · Lahore Cantt, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-slate-900 border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          :href="phoneTelHref" 
          class="inline-flex items-center justify-center gap-2 px-4 py-3 text-sm font-semibold text-slate-900 bg-amber-400 active:bg-amber-300 rounded-md shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Chamber</span>
        </a>
        <a 
          :href="mapUrl" 
          target="_blank" 
          rel="noopener noreferrer" 
          class="inline-flex items-center justify-center gap-2 px-4 py-3 text-sm font-semibold text-white bg-slate-800 border border-slate-700 active:bg-slate-700 rounded-md shadow-xs"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-amber-400" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
