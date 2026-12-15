`<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded raw backup data for server/client consistency
const RAW_BUSINESS_DATA = {
  longitude: 74.3798302,
  latitude: 31.5452682,
  title: "G&Z Legal Nexus",
  category: "Law firm",
  categories: ["Law firm"],
  address: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  complete_address: {
    street: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts",
    borough: "Cantt",
    city: "Lahore",
    postal_code: "54810",
    state: "",
    country: "PK"
  },
  phone: "+92 345 4219927",
  link: "https://www.google.com/maps/place/G%26Z+Legal+Nexus/data=!4m7!3m6!1s0x3919059f0b1899f9:0x8c18ca419250829b!8m2!3d31.5452682!4d74.3798302!16s%2Fg%2F11fp3lsm_h!19sChIJ-ZkYC58FGTkRm4JQkkHKGIw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  timezone: "Asia/Karachi",
  open_hours: {
    Monday: ["8 AM–3 PM"],
    Tuesday: ["8 AM–3 PM"],
    Wednesday: ["8 AM–3 PM"],
    Thursday: ["8 AM–3 PM"],
    Friday: ["8 AM–3 PM"],
    Saturday: ["8 AM–3 PM"],
    Sunday: ["Closed"]
  },
  review_count: 0,
  review_rating: 0,
  images: [],
  user_reviews: []
}

// Data fetching with fallback
const { data: fetchedData } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business reference
const b = computed(() => {
  return fetchedData.value || RAW_BUSINESS_DATA
})

// Safe helper utilities
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business info computations
const businessTitle = computed(() => cleanString(b.value?.title) || 'G&Z Legal Nexus')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law Firm')
const phoneFormatted = computed(() => cleanString(b.value?.phone) || '+92 345 4219927')
const phoneTelLink = computed(() => `tel:${phoneFormatted.value.replace(/\s+/g, '')}`)

const streetAddress = computed(() => cleanString(b.value?.complete_address?.street) || 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts')
const cityAddress = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const boroughAddress = computed(() => cleanString(b.value?.complete_address?.borough) || 'Cantt')
const fullAddress = computed(() => cleanString(b.value?.address) || `${streetAddress.value}, ${boroughAddress.value}, ${cityAddress.value}, Pakistan`)

const mapsUrl = computed(() => {
  const rawLink = cleanString(b.value?.link)
  if (rawLink && (rawLink.startsWith('http://') || rawLink.startsWith('https://'))) {
    return rawLink
  }
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber((b.value as Record<string, unknown>)?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude) ?? 31.5452682
  const lng = safeNumber(b.value?.longitude) ?? safeNumber((b.value as Record<string, unknown>)?.longtitude) ?? 74.3798302
  return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
})

// Opening hours formatting
const hoursList = computed(() => {
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const rawHours = (b.value?.open_hours || {}) as Record<string, string[]>
  return days.map(day => {
    const times = safeArray<string>(rawHours[day])
    const timeStr = times.length > 0 ? times.join(', ') : 'Closed'
    return {
      day,
      time: timeStr,
      isClosed: timeStr.toLowerCase().includes('closed')
    }
  })
})

const currentDayName = ref<string>('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  currentDayName.value = days[now.getDay()] || ''
})

// Mobile menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Contact form reactive state
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  const errors: Record<string, string> = {}
  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const message = formState.value.message.trim()

  if (!name) {
    errors.name = 'Full name is required.'
  } else if (name.length > 100) {
    errors.name = 'Name must be 100 characters or less.'
  }

  if (!email) {
    errors.email = 'Email address is required.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.email = 'Please provide a valid email address.'
  } else if (email.length > 254) {
    errors.email = 'Email must be 254 characters or less.'
  }

  if (formState.value.phone && formState.value.phone.length > 30) {
    errors.phone = 'Phone number must be 30 characters or less.'
  }

  if (!message) {
    errors.message = 'Please enter your message or legal inquiry.'
  } else if (message.length > 2000) {
    errors.message = 'Message must be 2000 characters or less.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleContactSubmit() {
  formErrors.value = {}
  
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message draft has been prepared.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the errors in the form before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'legalnexus.lahore@example.com'
  const subject = encodeURIComponent(`Legal Inquiry from ${formState.value.name.trim()} via Website`)
  const bodyLines = [
    `Sender Name: ${formState.value.name.trim()}`,
    `Sender Email: ${formState.value.email.trim()}`,
    formState.value.phone ? `Sender Phone: ${formState.value.phone.trim()}` : '',
    '',
    'Message:',
    formState.value.message.trim()
  ].filter(Boolean).join('\n')

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyLines)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened with your message draft ready to send. If it did not open, please call us directly or email us.'
  } catch (err) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Unable to open email client automatically. Please use our direct phone number to contact our chamber.'
  }
}

// SEO Configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: 'G&Z Legal Nexus | Law Firm in Lahore Cantt',
  description: 'G&Z Legal Nexus is a law firm located at Chamber 15, Tufail Market, Lahore Cantt, opposite Cantt Courts. Providing legal advisory, consultation, and court representation services.',
  ogTitle: 'G&Z Legal Nexus | Law Firm in Lahore Cantt',
  ogDescription: 'Legal counsel & court representation in Lahore Cantt. Located opposite Cantt Courts at Chamber 15, Tufail Market.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'G&Z Legal Nexus | Law Firm in Lahore Cantt',
  twitterDescription: 'Professional legal advisory and judicial advocacy in Lahore Cantt.'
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
  {
    '@type': 'LegalService',
    name: businessTitle.value,
    description: 'Professional Law Firm located in Lahore Cantt, Pakistan, offering court representation, legal advocacy, and legal consultation services.',
    telephone: phoneFormatted.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: streetAddress.value,
      addressLocality: cityAddress.value,
      postalCode: '54810',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: 31.5452682,
      longitude: 74.3798302
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '08:00',
        closes: '15:00'
      }
    ],
    url: mapsUrl.value
  }
])

// Structured FAQ schema
const faqList = [
  {
    q: 'Where is G&Z Legal Nexus located in Lahore?',
    a: 'G&Z Legal Nexus is situated at Chamber 15, Tufail Market, Tufail Road, directly opposite the Cantt Courts in Lahore Cantt (Postal Code 54810), Pakistan.'
  },
  {
    q: 'What are the consultation and office hours for the chamber?',
    a: 'Our chamber is open Monday through Saturday from 8:00 AM to 3:00 PM. We are closed on Sundays.'
  },
  {
    q: 'How can I schedule a legal consultation or reach the chamber?',
    a: 'You can contact G&Z Legal Nexus directly by calling +92 345 4219927 during business hours or by visiting Chamber 15 in Tufail Market during open hours.'
  },
  {
    q: 'What legal services and areas of assistance are provided?',
    a: 'We offer professional legal advisory, document and contract drafting, court advocacy, dispute resolution counsel, and representation for judicial matters.'
  },
  {
    q: 'Do I need an advance appointment before visiting the chamber?',
    a: 'While walk-in visits are welcome during operational hours (8:00 AM – 3:00 PM), calling ahead at +92 345 4219927 ensures immediate availability for your legal matter.'
  }
]

useSchemaOrg([
  {
    '@type': 'FAQPage',
    mainEntity: faqList.map(item => ({
      '@type': 'Question',
      name: item.q,
      acceptedAnswer: {
        '@type': 'Answer',
        text: item.a
      }
    }))
  }
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased flex flex-col selection:bg-blue-900 selection:text-white"
    style="
      --brand: #1e3a8a;
      --brand-dark: #1e293b;
      --brand-soft: #eff6ff;
      --brand-ink: #1e40af;
    "
  >
    <!-- Accessibility Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-blue-900 text-white px-4 py-2 rounded-md shadow-md focus:outline-hidden ring-2 ring-blue-400"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-blue-900 rounded-lg p-1">
          <div class="size-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-slate-800 transition-colors">
            G&Z
          </div>
          <div>
            <span class="block font-serif font-bold text-lg sm:text-xl text-slate-900 tracking-tight leading-none">
              G&Z Legal Nexus
            </span>
            <span class="block text-xs font-medium text-slate-500 uppercase tracking-widest mt-1">
              Law Firm • Lahore Cantt
            </span>
          </div>
        </a>

        <!-- Desktop Nav Anchors -->
        <nav class="hidden md:flex items-center gap-6 lg:gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-blue-900 rounded-xs">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-blue-900 rounded-xs">Practice Areas</a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-blue-900 rounded-xs">Why Choose Us</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-blue-900 rounded-xs">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-blue-900 rounded-xs">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-blue-900 rounded-xs">FAQ</a>
          <a href="#contact" class="hover:text-(--brand-ink) transition-colors py-2 focus:outline-hidden focus:ring-2 focus:ring-blue-900 rounded-xs">Contact</a>
        </nav>

        <!-- Desktop Action CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            :href="phoneTelLink" 
            class="inline-flex items-center gap-2 bg-(--brand) hover:bg-slate-800 text-white font-medium text-sm px-4 py-2.5 rounded-lg shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-900"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call Chamber</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-blue-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-navigation" 
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <nav class="flex flex-col space-y-2 text-base font-medium text-slate-800">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">About Firm</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Practice Areas</a>
          <a href="#why-us" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Why Choose Us</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Chamber Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Location & Map</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Contact Form</a>
        </nav>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a 
            :href="phoneTelLink" 
            class="flex items-center justify-center gap-2 bg-(--brand) text-white font-medium py-3 rounded-lg text-center"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call +92 345 4219927</span>
          </a>
          <a 
            :href="mapsUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-2 bg-slate-100 text-slate-800 font-medium py-2.5 rounded-lg text-center text-sm"
          >
            <UIcon name="i-lucide-map-pin" class="size-4" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content" class="grow">
      <!-- HERO SECTION -->
      <section id="hero" class="scroll-mt-24 relative bg-slate-900 text-white overflow-hidden py-16 lg:py-24">
        <!-- Stock Hero Background Image with Overlay -->
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1600&q=80" 
            alt="Law scales and legal office illustration" 
            class="w-full h-full object-cover object-center opacity-25"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-r from-slate-950 via-slate-900/90 to-slate-900/75"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <!-- Location Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-blue-950/80 border border-blue-700/50 text-blue-200 text-xs sm:text-sm font-medium tracking-wide">
                <UIcon name="i-lucide-map-pin" class="size-4 text-blue-400 shrink-0" aria-hidden="true" />
                <span>Chamber 15, Tufail Market • Opposite Cantt Courts, Lahore</span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="font-serif text-3xl sm:text-4xl md:text-5xl font-bold text-white tracking-tight leading-tight text-balance">
                Professional Legal Counsel & Dedicated Representation in Lahore
              </h1>

              <!-- Hero Subtitle -->
              <p class="text-base sm:text-lg text-slate-300 leading-relaxed max-w-2xl text-pretty">
                G&Z Legal Nexus provides thorough legal advisory, document drafting, dispute resolution, and court representation. Conveniently located directly opposite Cantt Courts in Lahore.
              </p>

              <!-- Hero CTA Group -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a 
                  :href="phoneTelLink" 
                  class="inline-flex items-center justify-center gap-2.5 bg-blue-600 hover:bg-blue-500 text-white font-semibold px-6 py-3.5 rounded-xl shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-white text-base"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call Chamber Now</span>
                </a>

                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 bg-slate-800/90 hover:bg-slate-700 border border-slate-700 text-slate-100 font-medium px-6 py-3.5 rounded-xl transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-400 text-base"
                >
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Send Legal Inquiry</span>
                </a>
              </div>

              <!-- Quick Trust Indicators -->
              <div class="pt-6 border-t border-slate-800 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs sm:text-sm text-slate-400">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-blue-400 shrink-0" />
                  <span>Opposite Cantt Courts</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-4 text-blue-400 shrink-0" />
                  <span>Mon – Sat: 8 AM – 3 PM</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-blue-400 shrink-0" />
                  <span>Direct Advisory</span>
                </div>
              </div>
            </div>

            <!-- Hero Feature Card -->
            <div class="lg:col-span-5">
              <div class="bg-slate-800/80 backdrop-blur-md border border-slate-700/80 rounded-2xl p-6 sm:p-8 shadow-2xl space-y-6">
                <div class="flex items-center justify-between border-b border-slate-700 pb-4">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-lg bg-blue-900/60 border border-blue-700/60 flex items-center justify-center text-blue-300">
                      <UIcon name="i-lucide-scale" class="size-6" />
                    </div>
                    <div>
                      <h2 class="font-serif font-semibold text-white text-base sm:text-lg">Legal Chamber Info</h2>
                      <p class="text-xs text-slate-400">Lahore Cantt Judicial District</p>
                    </div>
                  </div>
                  <UBadge color="neutral" variant="subtle" size="sm">Active Chamber</UBadge>
                </div>

                <div class="space-y-4 text-sm text-slate-300">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-blue-400 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-medium text-slate-200">Address</span>
                      <span class="text-xs text-slate-400 leading-snug">Chamber 15, Tufail Market, Tufail Rd, opposite Cantt Courts, Lahore, 54810</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-blue-400 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-medium text-slate-200">Phone Contact</span>
                      <a :href="phoneTelLink" class="text-blue-400 hover:underline font-mono text-xs sm:text-sm">
                        +92 345 4219927
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-calendar-clock" class="size-5 text-blue-400 shrink-0 mt-0.5" />
                    <div>
                      <span class="block font-medium text-slate-200">Chamber Hours</span>
                      <span class="text-xs text-slate-400">Monday – Saturday: 8:00 AM – 3:00 PM</span>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a 
                    :href="mapsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 bg-slate-700 hover:bg-slate-600 text-white font-medium text-sm py-2.5 px-4 rounded-lg transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Open in Google Maps</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS BAR -->
      <section class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left divide-y md:divide-y-0 md:divide-x divide-slate-100">
            <div class="p-2">
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Practice Category</span>
              <span class="block text-lg font-serif font-bold text-slate-900 mt-1">Law Firm</span>
              <span class="block text-xs text-slate-500">Judicial Counsel</span>
            </div>

            <div class="p-2 pt-4 md:pt-2 md:pl-6">
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Location</span>
              <span class="block text-lg font-serif font-bold text-slate-900 mt-1">Lahore Cantt</span>
              <span class="block text-xs text-slate-500">Tufail Market</span>
            </div>

            <div class="p-2 pt-4 md:pt-2 md:pl-6">
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Courts Proximity</span>
              <span class="block text-lg font-serif font-bold text-slate-900 mt-1">Opposite Cantt Courts</span>
              <span class="block text-xs text-slate-500">Direct Access</span>
            </div>

            <div class="p-2 pt-4 md:pt-2 md:pl-6">
              <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Weekly Schedule</span>
              <span class="block text-lg font-serif font-bold text-slate-900 mt-1">8 AM – 3 PM</span>
              <span class="block text-xs text-slate-500">Mon to Sat</span>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <!-- Left Editorial Text -->
            <div class="lg:col-span-7 space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">About The Chamber</span>
                <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
                  Committed Legal Advocacy & Advisory at Chamber 15
                </h2>
              </div>

              <div class="prose prose-slate text-slate-600 leading-relaxed space-y-4">
                <p>
                  G&Z Legal Nexus operates as a professional law firm based in Chamber 15, Tufail Market, Lahore Cantt. Located right across from the Cantt Courts, our practice provides accessible legal guidance and representation for clients navigating local judicial proceedings, legal documentation, and dispute consultation.
                </p>
                <p>
                  Legal matters require careful preparation, clear communication, and informed strategy. Whether you require legal advice, assistance in drafting formal agreements, or representation before local judicial forums, our chamber maintains a focused standard of practice tailored to your specific situation.
                </p>
                <p>
                  With operational hours structured from 8:00 AM to 3:00 PM Monday through Saturday, we ensure clients can readily engage with legal counsel right in the heart of the Lahore Cantt judicial hub.
                </p>
              </div>

              <div class="pt-2 grid sm:grid-cols-2 gap-4">
                <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-xs flex items-start gap-3">
                  <UIcon name="i-lucide-building-2" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <h3 class="font-medium text-slate-900 text-sm">Strategic Location</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Situated directly opposite Cantt Courts for swift court filings and legal coordination.</p>
                  </div>
                </div>

                <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-xs flex items-start gap-3">
                  <UIcon name="i-lucide-file-text" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <h3 class="font-medium text-slate-900 text-sm">Document Advisory</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Thorough drafting and review of legal documents, notices, and agreements.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Image Card -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-slate-200 bg-white">
                <img 
                  src="https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=800&q=80" 
                  alt="Legal consultation session in office"
                  class="w-full h-80 sm:h-96 object-cover"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
                <div class="p-6 bg-slate-900 text-white space-y-2">
                  <div class="flex items-center justify-between">
                    <span class="font-serif font-bold text-lg">Chamber Consultation</span>
                    <UIcon name="i-lucide-scale" class="size-5 text-blue-400" />
                  </div>
                  <p class="text-xs text-slate-300 leading-normal">
                    Available for legal advice and client meetings at Tufail Market during standard daily office hours.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- PRACTICE AREAS / SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Core Offerings</span>
            <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
              Legal Services & Practice Areas
            </h2>
            <p class="text-sm sm:text-base text-slate-600 text-pretty">
              Comprehensive legal counsel tailored to meet the needs of individuals, businesses, and legal matters in Lahore.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200 hover:border-blue-300 transition-all shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-900 flex items-center justify-center">
                <UIcon name="i-lucide-gavel" class="size-6" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Court Representation & Advocacy</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Legal representation before local judicial bodies and courts. Preparing court submissions, pleadings, and procedural legal representation.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Case Preparation & Filings</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Judicial Forum Advocacy</span>
                </li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200 hover:border-blue-300 transition-all shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-900 flex items-center justify-center">
                <UIcon name="i-lucide-file-signature" class="size-6" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Contract & Document Drafting</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Drafting, reviewing, and vetting legal contracts, agreements, affidavits, and legal notices to ensure compliance and legal security.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Legal Notices & Deeds</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Agreement Review</span>
                </li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200 hover:border-blue-300 transition-all shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-900 flex items-center justify-center">
                <UIcon name="i-lucide-messages-square" class="size-6" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Legal Advisory & Consultation</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Direct legal consultation to assess rights, legal liabilities, potential dispute strategies, and statutory compliance.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Individual & Business Advice</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Risk Evaluation</span>
                </li>
              </ul>
            </div>

            <!-- Service 4 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200 hover:border-blue-300 transition-all shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-900 flex items-center justify-center">
                <UIcon name="i-lucide-shield-alert" class="size-6" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Dispute Resolution</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Guiding clients through dispute negotiation, legal correspondence, and out-of-court settlement evaluations.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Pre-litigation Settlement</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Formal Legal Correspondence</span>
                </li>
              </ul>
            </div>

            <!-- Service 5 -->
            <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200 hover:border-blue-300 transition-all shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-blue-100 text-blue-900 flex items-center justify-center">
                <UIcon name="i-lucide-landmark" class="size-6" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Local Judicial Matters</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Handling proceedings relevant to the local judicial jurisdiction in Cantt Lahore, providing direct access to court proceedings.
              </p>
              <ul class="text-xs text-slate-500 space-y-1.5 pt-2 border-t border-slate-200">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Cantt Jurisdiction Filing</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-3.5 text-blue-600" />
                  <span>Judicial Coordination</span>
                </li>
              </ul>
            </div>

            <!-- Service 6 / Action Card -->
            <div class="bg-blue-900 text-white rounded-2xl p-6 border border-blue-950 flex flex-col justify-between shadow-md">
              <div class="space-y-3">
                <UBadge color="primary" variant="solid" size="sm">Schedule Consultation</UBadge>
                <h3 class="font-serif font-bold text-xl">Need Immediate Legal Guidance?</h3>
                <p class="text-xs text-blue-200 leading-relaxed">
                  Connect directly with G&Z Legal Nexus to discuss your case requirements or schedule a chamber visit.
                </p>
              </div>
              <div class="pt-6">
                <a 
                  :href="phoneTelLink" 
                  class="w-full inline-flex items-center justify-center gap-2 bg-white text-blue-900 font-semibold py-2.5 px-4 rounded-xl hover:bg-blue-50 transition-colors text-sm"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call +92 345 4219927</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section class="py-16 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
          <div class="text-center max-w-2xl mx-auto space-y-2">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Professional Environment</span>
            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">Chamber & Legal Context</h2>
            <p class="text-xs sm:text-sm text-slate-600">Visual insight into legal practice, consultation environments, and local court proximity.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div class="rounded-xl overflow-hidden shadow-xs border border-slate-200 bg-white group">
              <img 
                src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&w=800&q=80" 
                alt="Law books and legal reference volumes"
                class="w-full h-56 object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="p-4">
                <h3 class="font-medium text-slate-900 text-sm">Legal References & Statutes</h3>
                <p class="text-xs text-slate-500 mt-0.5">Thorough legal research and statutory review for every case.</p>
              </div>
            </div>

            <div class="rounded-xl overflow-hidden shadow-xs border border-slate-200 bg-white group">
              <img 
                src="https://images.unsplash.com/photo-1521791136064-7986c2920216?auto=format&fit=crop&w=800&q=80" 
                alt="Client handshake during legal consultation"
                class="w-full h-56 object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="p-4">
                <h3 class="font-medium text-slate-900 text-sm">Client Engagement</h3>
                <p class="text-xs text-slate-500 mt-0.5">Professional legal advice built on clarity and trust.</p>
              </div>
            </div>

            <div class="rounded-xl overflow-hidden shadow-xs border border-slate-200 bg-white group sm:col-span-2 lg:col-span-1">
              <img 
                src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=800&q=80" 
                alt="Scales of justice symbolising judicial balance"
                class="w-full h-56 object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="p-4">
                <h3 class="font-medium text-slate-900 text-sm">Judicial Advocacy</h3>
                <p class="text-xs text-slate-500 mt-0.5">Dedicated representation opposite Cantt Courts in Lahore.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Why Work With Us</span>
            <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
              Reasons to Choose G&Z Legal Nexus
            </h2>
            <p class="text-sm sm:text-base text-slate-600">
              Key advantages of engaging our law firm for your legal matters in Lahore.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="space-y-3 p-6 bg-slate-50 rounded-2xl border border-slate-200">
              <div class="size-10 rounded-lg bg-blue-900 text-white flex items-center justify-center font-bold text-lg">
                1
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Direct Court Proximity</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Located at Chamber 15 in Tufail Market directly across from the Cantt Courts. This location enables rapid court appearances, immediate document submissions, and convenient access for clients during active hearings.
              </p>
            </div>

            <div class="space-y-3 p-6 bg-slate-50 rounded-2xl border border-slate-200">
              <div class="size-10 rounded-lg bg-blue-900 text-white flex items-center justify-center font-bold text-lg">
                2
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Focused & Direct Counseling</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                We focus on giving practical, clear, and objective legal assessments without legal jargon. Every matter is evaluated with thorough attention to details and statutory compliance.
              </p>
            </div>

            <div class="space-y-3 p-6 bg-slate-50 rounded-2xl border border-slate-200">
              <div class="size-10 rounded-lg bg-blue-900 text-white flex items-center justify-center font-bold text-lg">
                3
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Structured Daily Hours</h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                With reliable office hours from 8:00 AM to 3:00 PM Monday through Saturday, clients know exactly when legal counsel is available at the chamber for updates, drafting, and consultations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="bg-linear-to-r from-slate-900 via-blue-950 to-slate-900 text-white py-16">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold tracking-tight">
            Need Legal Advice or Assistance in Lahore Cantt?
          </h2>
          <p class="text-sm sm:text-base text-slate-300 max-w-2xl mx-auto">
            Contact G&Z Legal Nexus at Chamber 15, Tufail Market to discuss your legal queries or schedule an in-person meeting.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="phoneTelLink" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-blue-600 hover:bg-blue-500 text-white font-semibold py-3.5 px-8 rounded-xl shadow-md transition-colors"
            >
              <UIcon name="i-lucide-phone-call" class="size-5" />
              <span>Call +92 345 4219927</span>
            </a>
            <a 
              href="#contact" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-slate-800 hover:bg-slate-700 text-slate-200 font-medium py-3.5 px-8 rounded-xl border border-slate-700 transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Write To Chamber</span>
            </a>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-24 bg-white border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
          <div class="text-center space-y-2">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Weekly Schedule</span>
            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">Chamber Operational Hours</h2>
            <p class="text-xs sm:text-sm text-slate-600">Plan your visit or telephone inquiry during our active chamber hours.</p>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-2xl overflow-hidden shadow-xs">
            <div class="divide-y divide-slate-200">
              <div 
                v-for="item in hoursList" 
                :key="item.day"
                class="flex items-center justify-between px-6 py-4 text-sm transition-colors"
                :class="[
                  item.day === currentDayName ? 'bg-blue-50/80 font-semibold text-blue-950' : 'text-slate-700'
                ]"
              >
                <div class="flex items-center gap-3">
                  <span class="w-28 font-medium">{{ item.day }}</span>
                  <span 
                    v-if="item.day === currentDayName" 
                    class="inline-flex items-center gap-1 text-xs px-2 py-0.5 rounded-full bg-blue-200 text-blue-900 font-sans"
                  >
                    Today
                  </span>
                </div>
                <div class="text-right font-mono">
                  <span v-if="item.isClosed" class="text-slate-400 italic">Closed</span>
                  <span v-else class="text-slate-900">{{ item.time }}</span>
                </div>
              </div>
            </div>

            <div class="p-4 bg-slate-100 border-t border-slate-200 text-xs text-slate-600 flex items-center justify-between">
              <span class="flex items-center gap-1.5">
                <UIcon name="i-lucide-globe" class="size-4 text-slate-500" />
                <span>Timezone: Asia/Karachi (PKT)</span>
              </span>
              <span>Closed on Sundays & Gazetted Holidays</span>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Location & Directions</span>
            <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
              Find Our Law Chamber in Lahore Cantt
            </h2>
            <p class="text-sm text-slate-600">
              Conveniently located in Tufail Market on Tufail Road, opposite the Cantt Courts.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-start">
            <!-- Address details -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs space-y-6">
                <h3 class="font-serif font-bold text-lg text-slate-900 border-b border-slate-100 pb-3">
                  Chamber Address Details
                </h3>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-blue-800 shrink-0 mt-1" />
                    <div>
                      <span class="block font-semibold text-slate-900">Full Address</span>
                      <p class="text-xs sm:text-sm text-slate-600 mt-0.5 leading-relaxed">
                        Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-blue-800 shrink-0 mt-1" />
                    <div>
                      <span class="block font-semibold text-slate-900">Telephone Contact</span>
                      <a :href="phoneTelLink" class="text-blue-700 hover:underline font-mono text-sm">
                        +92 345 4219927
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-landmark" class="size-5 text-blue-800 shrink-0 mt-1" />
                    <div>
                      <span class="block font-semibold text-slate-900">Landmark</span>
                      <p class="text-xs text-slate-600 mt-0.5">
                        Directly opposite Cantt Courts building in Tufail Market.
                      </p>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a 
                    :href="mapsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-slate-800 text-white font-medium py-3 px-4 rounded-xl shadow-xs transition-colors text-sm"
                  >
                    <UIcon name="i-lucide-external-link" class="size-4" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-md h-96 sm:h-[420px] relative">
                <iframe
                  title="G&Z Legal Nexus Location Map"
                  :src="mapEmbedUrl"
                  class="w-full h-full border-0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-white border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
          <div class="text-center space-y-2">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Frequently Asked Questions</span>
            <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">Common Client Questions</h2>
            <p class="text-xs sm:text-sm text-slate-600">Clear answers regarding visits, appointments, and services at G&Z Legal Nexus.</p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx" 
              class="group bg-slate-50 rounded-xl border border-slate-200 p-5 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-slate-900 text-base sm:text-lg focus:outline-hidden focus:text-blue-900">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform shrink-0 ml-2" />
              </summary>
              <p class="mt-3 text-xs sm:text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-3">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Get In Touch</span>
            <h2 class="font-serif text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
              Contact G&Z Legal Nexus
            </h2>
            <p class="text-sm text-slate-600">
              Reach out to discuss your legal requirements or prepare a draft message to send to our chamber.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <!-- Left Column: Chamber Contact Methods -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
                <h3 class="font-serif font-bold text-xl text-slate-900 border-b border-slate-100 pb-4">
                  Chamber Direct Contacts
                </h3>

                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Call Us Directly</span>
                      <a :href="phoneTelLink" class="text-base sm:text-lg font-mono font-semibold text-blue-900 hover:underline mt-0.5 block">
                        +92 345 4219927
                      </a>
                      <p class="text-xs text-slate-500 mt-1">Available Mon–Sat: 8:00 AM – 3:00 PM PKT</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">Chamber Address</span>
                      <p class="text-xs sm:text-sm text-slate-800 font-medium mt-0.5 leading-relaxed">
                        Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs uppercase tracking-wider font-semibold text-slate-500">In-Person Consultation</span>
                      <p class="text-xs sm:text-sm text-slate-800 font-medium mt-0.5">
                        Monday – Saturday: 8 AM to 3 PM
                      </p>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-100">
                  <a 
                    :href="mapsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-800 font-medium text-sm py-3 px-4 rounded-xl transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Open Map Directions</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Right Column: Accessible Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
                <div>
                  <h3 class="font-serif font-bold text-xl text-slate-900">Prepare Legal Message Draft</h3>
                  <p class="text-xs sm:text-sm text-slate-500 mt-1">
                    Fill out the form below. Submitting will open your default email application with your inquiry prepared.
                  </p>
                </div>

                <!-- Form feedback alert -->
                <div 
                  v-if="formFeedbackMessage" 
                  class="p-4 rounded-xl text-sm"
                  :class="[
                    formStatus === 'success' ? 'bg-green-50 border border-green-200 text-green-800' : 'bg-red-50 border border-red-200 text-red-800'
                  ]"
                  aria-live="polite"
                >
                  {{ formFeedbackMessage }}
                </div>

                <form @submit.prevent="handleContactSubmit" class="space-y-4" novalidate>
                  <!-- Honeypot Field (Hidden) -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="honeypot-website">Do not fill this if human</label>
                    <input 
                      id="honeypot-website" 
                      type="text" 
                      v-model="formState.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="contact-name" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Full Name <span class="text-red-600">*</span>
                    </label>
                    <input
                      id="contact-name"
                      type="text"
                      v-model="formState.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Muhammad Ali"
                      class="w-full px-4 py-2.5 rounded-lg border text-sm text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-blue-900 focus:border-blue-900 transition-colors"
                      :class="[formErrors.name ? 'border-red-400 bg-red-50/30' : 'border-slate-300 bg-white']"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                    />
                    <p v-if="formErrors.name" id="err-name" class="text-xs text-red-600 mt-1">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="contact-email" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Email Address <span class="text-red-600">*</span>
                    </label>
                    <input
                      id="contact-email"
                      type="email"
                      v-model="formState.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. yourname@example.com"
                      class="w-full px-4 py-2.5 rounded-lg border text-sm text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-blue-900 focus:border-blue-900 transition-colors"
                      :class="[formErrors.email ? 'border-red-400 bg-red-50/30' : 'border-slate-300 bg-white']"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                    />
                    <p v-if="formErrors.email" id="err-email" class="text-xs text-red-600 mt-1">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Input (Optional) -->
                  <div>
                    <label for="contact-phone" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      type="tel"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="e.g. +92 300 1234567"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-sm text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-blue-900 focus:border-blue-900 transition-colors bg-white"
                      :aria-invalid="!!formErrors.phone"
                      :aria-describedby="formErrors.phone ? 'err-phone' : undefined"
                    />
                    <p v-if="formErrors.phone" id="err-phone" class="text-xs text-red-600 mt-1">
                      {{ formErrors.phone }}
                    </p>
                  </div>

                  <!-- Message Area -->
                  <div>
                    <label for="contact-message" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Message / Legal Brief <span class="text-red-600">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formState.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Briefly describe your legal query or requirement..."
                      class="w-full px-4 py-2.5 rounded-lg border text-sm text-slate-900 placeholder:text-slate-400 focus:outline-hidden focus:ring-2 focus:ring-blue-900 focus:border-blue-900 transition-colors"
                      :class="[formErrors.message ? 'border-red-400 bg-red-50/30' : 'border-slate-300 bg-white']"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-message' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="err-message" class="text-xs text-red-600 mt-1">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Honest Disclosure Note -->
                  <p class="text-xs text-slate-500 italic">
                    Note: Submitting this form opens your device's email application with your message pre-formatted to send.
                  </p>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full min-h-[44px] inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-slate-800 disabled:opacity-50 text-white font-semibold py-3 px-6 rounded-xl shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-blue-900 text-sm"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>{{ formStatus === 'sending' ? 'Preparing Email Draft...' : 'Open Email App with Draft' }}</span>
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 border-t border-slate-800 text-xs sm:text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 lg:py-16 space-y-10">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          <!-- Brand Info -->
          <div class="space-y-3">
            <div class="flex items-center gap-2 text-white">
              <div class="size-8 rounded-md bg-blue-600 text-white flex items-center justify-center font-serif font-bold text-sm">
                G&Z
              </div>
              <span class="font-serif font-bold text-base">G&Z Legal Nexus</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Professional law firm situated opposite Cantt Courts at Chamber 15, Tufail Market, Lahore Cantt, Pakistan. Providing legal consultation, drafting, and advocacy services.
            </p>
          </div>

          <!-- Quick Navigation Anchors -->
          <div class="space-y-3">
            <h4 class="font-serif font-semibold text-white text-sm">Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Operational Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Chamber Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <!-- Chamber Address -->
          <div class="space-y-3">
            <h4 class="font-serif font-semibold text-white text-sm">Chamber Address</h4>
            <p class="text-xs leading-relaxed text-slate-400">
              Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan
            </p>
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs text-blue-400 hover:underline">
              <UIcon name="i-lucide-map-pin" class="size-3.5" />
              <span>View Google Map</span>
            </a>
          </div>

          <!-- Direct Contact -->
          <div class="space-y-3">
            <h4 class="font-serif font-semibold text-white text-sm">Phone Contact</h4>
            <a :href="phoneTelLink" class="block font-mono text-sm font-semibold text-blue-400 hover:underline">
              +92 345 4219927
            </a>
            <p class="text-xs text-slate-400">
              Monday – Saturday<br />
              8:00 AM – 3:00 PM PKT
            </p>
          </div>
        </div>

        <!-- Copyright Line -->
        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} G&Z Legal Nexus. All rights reserved.</p>
          <p>Chamber 15, Tufail Market, Lahore Cantt, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        :href="phoneTelLink" 
        class="flex-1 inline-flex items-center justify-center gap-2 bg-(--brand) text-white font-semibold py-3 px-4 rounded-xl text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone-call" class="size-4" />
        <span>Call Now</span>
      </a>

      <a 
        :href="mapsUrl" 
        target="_blank" 
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 bg-slate-100 text-slate-800 font-medium py-3 px-4 rounded-xl text-sm border border-slate-200"
      >
        <UIcon name="i-lucide-navigation" class="size-4 text-blue-900" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>`
