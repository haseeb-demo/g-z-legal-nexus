<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Input Business Data Fallback
const embeddedData = {
  "longitude": 74.3798302,
  "input_id": "cc09fc3a-ee1a-4aab-be85-0a7ea41b13db",
  "link": "https://www.google.com/maps/place/G%26Z+Legal+Nexus/data=!4m7!3m6!1s0x3919059f0b1899f9:0x8c18ca419250829b!8m2!3d31.5452682!4d74.3798302!16s%2Fg%2F11fp3lsm_h!19sChIJ-ZkYC58FGTkRm4JQkkHKGIw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "10095040947727401627",
  "title": "G&Z Legal Nexus",
  "categories": ["Law firm"],
  "category": "Law firm",
  "address": "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  "open_hours": {
    "Friday": ["8 AM–3 PM"],
    "Monday": ["8 AM–3 PM"],
    "Saturday": ["8 AM–3 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["8 AM–3 PM"],
    "Tuesday": ["8 AM–3 PM"],
    "Wednesday": ["8 AM–3 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 345 4219927",
  "plus_code": "G9WH+4W Lahore, Pakistan",
  "review_count": 0,
  "review_rating": 0,
  "reviews_per_rating": { "1": 0, "2": 0, "3": 0, "4": 0, "5": 0 },
  "latitude": 31.5452682,
  "longtitude": 74.3798302,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3919059f0b1899f9:0x8c18ca419250829b",
  "street_view_url": "",
  "place_id": "ChIJ-ZkYC58FGTkRm4JQkkHKGIw",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": { "link": "", "source": "" },
  "owner": {
    "id": "106241136402713953497",
    "name": "G&Z Legal Nexus (Owner)",
    "link": "https://www.google.com/maps/contrib/106241136402713953497"
  },
  "complete_address": {
    "borough": "Cantt",
    "street": "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts",
    "city": "Lahore",
    "postal_code": "54810",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [],
  "user_reviews_extended": null,
  "emails": null
}

// Single Data Source Architecture with Graceful Fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const source = liveData.value || embeddedData
  return source || {}
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business Core Attributes
const title = computed(() => cleanString(b.value?.title) || 'G&Z Legal Nexus')
const category = computed(() => cleanString(b.value?.category) || 'Law firm')
const phone = computed(() => cleanString(b.value?.phone))
const phoneClean = computed(() => phone.value.replace(/[^\d+]/g, ''))
const address = computed(() => cleanString(b.value?.address) || 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Cantt')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const mapsLink = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`)
const timezone = computed(() => cleanString(b.value?.timezone) || 'Asia/Karachi')

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(address.value)}&z=16&output=embed`
})

// Illustrative Stock Imagery (High Quality Unsplash Law & Legal Photography)
const stockImages = [
  {
    url: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1200&q=80',
    alt: 'Legal books and scales of justice representing formal law counsel'
  },
  {
    url: 'https://images.unsplash.com/photo-1453728013993-6d66e9c9123a?auto=format&fit=crop&w=1200&q=80',
    alt: 'Professional legal consultation room for client advisory'
  },
  {
    url: 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?auto=format&fit=crop&w=1200&q=80',
    alt: 'Modern architectural exterior representing professional legal practice'
  },
  {
    url: 'https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=1200&q=80',
    alt: 'Lawyers reviewing documentation and legal agreements'
  }
]

// Defensive Image Error Handling State
const imageErrorState = ref<Record<number, boolean>>({})
function handleImageError(index: number) {
  imageErrorState.value[index] = true
}

// Operating Hours Logic
const openHoursRaw = computed(() => (b.value?.open_hours && typeof b.value.open_hours === 'object') ? b.value.open_hours : {})

const weekDaysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const formattedHours = computed(() => {
  return weekDaysOrder.map(day => {
    const rawVal = openHoursRaw.value[day as keyof typeof openHoursRaw.value]
    let text = 'Closed'
    if (Array.isArray(rawVal) && rawVal.length > 0) {
      text = rawVal.map(t => cleanString(t)).filter(Boolean).join(', ')
    } else if (typeof rawVal === 'string' && rawVal.trim()) {
      text = rawVal.trim()
    }
    return { day, text }
  })
})

const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: timezone.value }
    currentDayName.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
  } catch {
    currentDayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
  window.addEventListener('keydown', handleGlobalKeydown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleGlobalKeydown)
  }
})

// Navigation & Mobile Drawer State
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleGlobalKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Contact Form State & Validation
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  const cleanName = formState.value.name.trim()
  const cleanEmail = formState.value.email.trim()
  const cleanMsg = formState.value.message.trim()

  if (!cleanName) {
    errors.name = 'Please enter your full name.'
  } else if (cleanName.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  if (!cleanEmail) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(cleanEmail) || cleanEmail.length > 254) {
    errors.email = 'Please enter a valid email address.'
  }

  if (formState.value.phone.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!cleanMsg) {
    errors.message = 'Please enter your message.'
  } else if (cleanMsg.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleContactSubmit() {
  formStatus.value = 'sending'
  formFeedbackMessage.value = ''

  // Honeypot check: silent bot rejection
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened to send your enquiry.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted fields before proceeding.'
    return
  }

  const recipientEmail = 'contact@gandzlegalnexus.com'
  const subject = encodeURIComponent(`Enquiry from ${formState.value.name.trim()} via website`)
  const bodyText = `Name: ${formState.value.name.trim()}
Email: ${formState.value.email.trim()}
Phone: ${formState.value.phone.trim() || 'Not provided'}

Message:
${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened with your message ready to send. If it did not open, please call us directly or use the email provided.'
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Could not open your default email application automatically. Please reach out to us via telephone.'
  }
}

// SEO Configuration
const metaTitle = `${title.value} | Law Firm in ${city.value}`
const metaDescription = `G&Z Legal Nexus is a law firm situated at Chamber 15, Tufail Market, Tufail Rd, opposite Cantt Courts in Lahore. Professional legal counsel and advocacy.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: title.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Chamber 15, Tufail market, Tufail Rd',
      addressLocality: city.value,
      addressRegion: cleanString(b.value?.complete_address?.state) || 'Punjab',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '54810',
      addressCountry: 'PK'
    },
    telephone: phone.value || undefined,
    url: undefined,
    geo: (lat.value && lng.value) ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined
  })
])

// Brand Variable Styling (Navy / Slate Professional Palette for Law Firm)
const brandStyles = {
  '--brand': '#0f172a',
  '--brand-dark': '#020617',
  '--brand-soft': '#f8fafc',
  '--brand-ink': '#1e3a8a'
} as Record<string, string>

// FAQ Data Source
const faqItems = [
  {
    question: "Where is G&Z Legal Nexus located in Lahore?",
    answer: `Our chamber is conveniently located at Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore (54810), Pakistan.`
  },
  {
    question: "What are the official operational hours of the law firm?",
    answer: "G&Z Legal Nexus operates Monday through Saturday from 8:00 AM to 3:00 PM. We remain closed on Sundays."
  },
  {
    question: "How can I schedule a legal consultation?",
    answer: phone.value 
      ? `You may call our office directly at ${phone.value} during business hours or submit your contact details through our website form to request a consultation.`
      : "You can submit an inquiry through our contact form with your case overview, and our team will get back to you during working hours."
  },
  {
    question: "What legal services does G&Z Legal Nexus provide?",
    answer: "As a general practice law firm situated near Cantt Courts, we handle legal consultations, legal documentation, advocacy, court representation, civil matters, and corporate counsel."
  }
]
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased scroll-smooth selection:bg-slate-900 selection:text-white" :style="brandStyles">
    
    <!-- Skip to Content Link for Accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-slate-900 focus:text-white focus:outline-none rounded-br-md"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Brand Title -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-slate-900 rounded-md p-1">
          <div class="size-10 bg-slate-900 text-amber-400 rounded-md flex items-center justify-center font-serif text-xl font-bold tracking-wider shadow-xs group-hover:bg-slate-800 transition-colors">
            GZ
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-xl font-bold text-slate-900 tracking-tight leading-none">
              {{ title }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wider uppercase mt-1">
              Law Firm · {{ borough }}
            </span>
          </div>
        </a>

        <!-- Desktop Anchor Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700" aria-label="Main Navigation">
          <a href="#about" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">About Firm</a>
          <a href="#services" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Practice Areas</a>
          <a href="#gallery" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Chamber & Location</a>
          <a href="#hours" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Opening Hours</a>
          <a href="#faq" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">FAQ</a>
          <a href="#contact" class="hover:text-slate-900 transition-colors py-1 border-b-2 border-transparent hover:border-slate-900">Contact</a>
        </nav>

        <!-- Header CTA Button -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            v-if="phone" 
            :href="`tel:${phoneClean}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-md bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-900 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-amber-400" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
          <a 
            v-else
            href="#contact"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-md bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold shadow-xs transition-colors"
          >
            <span>Book Consultation</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-md text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-navigation"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block py-2.5 text-base font-medium text-slate-800 border-b border-slate-100"
          @click="closeMobileMenu"
        >About Firm</a>
        <a 
          href="#services" 
          class="block py-2.5 text-base font-medium text-slate-800 border-b border-slate-100"
          @click="closeMobileMenu"
        >Practice Areas</a>
        <a 
          href="#gallery" 
          class="block py-2.5 text-base font-medium text-slate-800 border-b border-slate-100"
          @click="closeMobileMenu"
        >Chamber & Location</a>
        <a 
          href="#hours" 
          class="block py-2.5 text-base font-medium text-slate-800 border-b border-slate-100"
          @click="closeMobileMenu"
        >Opening Hours</a>
        <a 
          href="#faq" 
          class="block py-2.5 text-base font-medium text-slate-800 border-b border-slate-100"
          @click="closeMobileMenu"
        >FAQ</a>
        <a 
          href="#contact" 
          class="block py-2.5 text-base font-medium text-slate-800"
          @click="closeMobileMenu"
        >Contact</a>

        <div class="pt-2">
          <a
            v-if="phone"
            :href="`tel:${phoneClean}`"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-md bg-slate-900 text-white font-medium shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-amber-400" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 text-white pt-16 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-amber-400 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-scale" class="size-3.5" aria-hidden="true" />
                <span>{{ category }} · Cantt, Lahore</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-white leading-tight">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-300 max-w-2xl font-light leading-relaxed">
                Dedicated legal counsel and legal advocacy situated opposite Cantt Courts in Lahore. Providing legal consultation, documentation, and representation tailored to your case.
              </p>

              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a 
                  v-if="phone" 
                  :href="`tel:${phoneClean}`"
                  class="inline-flex items-center justify-center gap-3 px-6 py-3.5 rounded-md bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold shadow-md transition-all text-base"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ phone }}</span>
                </a>
                
                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-md bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white font-semibold transition-all text-base"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-slate-300" aria-hidden="true" />
                  <span>Send Legal Inquiry</span>
                </a>

                <a 
                  :href="mapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-5 py-3.5 rounded-md bg-transparent hover:bg-slate-800/60 text-slate-300 font-medium transition-all text-base"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-400" aria-hidden="true" />
                  <span>Directions to Chamber</span>
                </a>
              </div>

              <!-- Key Badges -->
              <div class="pt-8 border-t border-slate-800 grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs text-slate-400">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-building" class="size-4 text-amber-400" aria-hidden="true" />
                  <span>Chamber 15, Tufail Market</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-landmark" class="size-4 text-amber-400" aria-hidden="true" />
                  <span>Opposite Cantt Courts</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-clock" class="size-4 text-amber-400" aria-hidden="true" />
                  <span>Mon – Sat: 8 AM – 3 PM</span>
                </div>
              </div>
            </div>

            <!-- Hero Image Block -->
            <div class="lg:col-span-5">
              <div class="relative rounded-lg overflow-hidden border border-slate-800 shadow-2xl bg-slate-800">
                <img 
                  :src="stockImages[0].url" 
                  :alt="stockImages[0].alt"
                  width="1200"
                  height="800"
                  decoding="async"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 object-cover"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent"></div>
                <div class="absolute bottom-4 left-4 right-4 p-4 rounded-md bg-slate-900/90 backdrop-blur-xs border border-slate-800 text-xs text-slate-300">
                  <p class="font-serif text-sm font-semibold text-white mb-1">Cantt Courts Practice Location</p>
                  <p>Convenient access for clients attending court proceedings or requiring urgent legal documentation in Lahore Cantt.</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Business Highlights Section -->
      <section class="py-12 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            
            <div class="p-5 rounded-lg bg-slate-50 border border-slate-100 flex items-start gap-4">
              <div class="p-2.5 rounded-md bg-slate-900 text-amber-400 shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Location</h3>
                <p class="text-sm text-slate-600 mt-1">Chamber 15, Tufail market, opposite Cantt courts, Lahore</p>
              </div>
            </div>

            <div class="p-5 rounded-lg bg-slate-50 border border-slate-100 flex items-start gap-4">
              <div class="p-2.5 rounded-md bg-slate-900 text-amber-400 shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Office Hours</h3>
                <p class="text-sm text-slate-600 mt-1">Mon - Sat: 8:00 AM – 3:00 PM<br/><span class="text-xs text-slate-500">Sunday Closed</span></p>
              </div>
            </div>

            <div class="p-5 rounded-lg bg-slate-50 border border-slate-100 flex items-start gap-4">
              <div class="p-2.5 rounded-md bg-slate-900 text-amber-400 shrink-0">
                <UIcon name="i-lucide-briefcase" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Category</h3>
                <p class="text-sm text-slate-600 mt-1">Law Firm / Legal Practice in Pakistan</p>
              </div>
            </div>

            <div class="p-5 rounded-lg bg-slate-50 border border-slate-100 flex items-start gap-4">
              <div class="p-2.5 rounded-md bg-slate-900 text-amber-400 shrink-0">
                <UIcon name="i-lucide-phone" class="size-6" aria-hidden="true" />
              </div>
              <div>
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Direct Contact</h3>
                <p class="text-sm text-slate-600 mt-1" v-if="phone">
                  <a :href="`tel:${phoneClean}`" class="hover:underline font-medium text-slate-900">{{ phone }}</a>
                </p>
                <p class="text-sm text-slate-600 mt-1" v-else>In-person Consultation</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Business Introduction / About Section -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-slate-500">
                <span class="w-8 h-px bg-slate-400"></span>
                <span>About Our Legal Practice</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
                Legal Advocacy Anchored in Professional Integrity
              </h2>

              <p class="text-slate-700 leading-relaxed">
                Situated at Chamber 15 in Tufail Market on Tufail Road, <strong>{{ title }}</strong> operates directly opposite the Cantt Courts in Lahore, Punjab. Our strategic proximity to the judicial courts allows us to offer legal consultation, case filing, and active advocacy with efficiency.
              </p>

              <p class="text-slate-700 leading-relaxed">
                Whether you require legal advice regarding local proceedings, assistance with formal legal documentation, or structured court representation, our practice prioritizes clear communication, diligence, and client protection.
              </p>

              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-slate-900 mt-0.5 shrink-0" />
                  <span class="text-sm text-slate-800">Direct accessibility at Cantt Courts precinct in Lahore.</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-slate-900 mt-0.5 shrink-0" />
                  <span class="text-sm text-slate-800">Clear legal guidance for individual and business clients.</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-slate-900 mt-0.5 shrink-0" />
                  <span class="text-sm text-slate-800">Punctual operational hours from Monday to Saturday (8:00 AM – 3:00 PM).</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative rounded-lg overflow-hidden border border-slate-200 shadow-lg bg-white p-2">
                <img 
                  :src="stockImages[1].url" 
                  :alt="stockImages[1].alt"
                  width="1200"
                  height="800"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-80 sm:h-96 object-cover rounded-md"
                />
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Practice Areas / Services Section -->
      <section id="services" class="py-20 bg-white border-y border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-slate-500">Practice Overview</h2>
            <p class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">Legal Services & Area Expertise</p>
            <p class="text-slate-600">
              G&Z Legal Nexus provides legal counsel across key litigation and advisory areas, serving clients in Lahore Cantt and surrounding regions.
            </p>
          </div>

          <!-- Editorial Grid of Services -->
          <div class="grid md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-lg bg-slate-50 border border-slate-200 space-y-4 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-md bg-slate-900 text-amber-400 flex items-center justify-center">
                  <UIcon name="i-lucide-scale" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Legal Representation & Litigation</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Formal legal representation before judicial courts, advocating client rights with thorough preparation and court procedure adherence.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-900 flex items-center gap-1">
                <span>Cantt Courts Jurisdiction</span>
                <UIcon name="i-lucide-chevron-right" class="size-3.5" />
              </div>
            </div>

            <div class="p-8 rounded-lg bg-slate-50 border border-slate-200 space-y-4 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-md bg-slate-900 text-amber-400 flex items-center justify-center">
                  <UIcon name="i-lucide-file-text" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Legal Drafting & Documentation</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Preparation of legal agreements, affidavits, formal notices, petitions, and legal contracts tailored to safeguard client interests.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-900 flex items-center gap-1">
                <span>Document Accuracy</span>
                <UIcon name="i-lucide-chevron-right" class="size-3.5" />
              </div>
            </div>

            <div class="p-8 rounded-lg bg-slate-50 border border-slate-200 space-y-4 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-md bg-slate-900 text-amber-400 flex items-center justify-center">
                  <UIcon name="i-lucide-users" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Legal Consultation & Advisory</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Structured legal advisory sessions providing clients with a clear analysis of options, legal standing, and tactical court remedies.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-200 text-xs font-semibold text-slate-900 flex items-center gap-1">
                <span>Client Consultation</span>
                <UIcon name="i-lucide-chevron-right" class="size-3.5" />
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-3xl mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-amber-400">Firm Strengths</h2>
            <p class="text-3xl sm:text-4xl font-serif font-bold">Why Clients Consult G&Z Legal Nexus</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            
            <div class="space-y-3 p-6 rounded-lg bg-slate-800/80 border border-slate-700">
              <div class="size-10 rounded-md bg-amber-500 text-slate-950 flex items-center justify-center font-bold">
                01
              </div>
              <h3 class="text-lg font-bold text-white font-serif">Proximity to Cantt Courts</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Located at Chamber 15, Tufail market right opposite Cantt Courts, allowing quick access for urgent filings and hearings.
              </p>
            </div>

            <div class="space-y-3 p-6 rounded-lg bg-slate-800/80 border border-slate-700">
              <div class="size-10 rounded-md bg-amber-500 text-slate-950 flex items-center justify-center font-bold">
                02
              </div>
              <h3 class="text-lg font-bold text-white font-serif">Direct Client Advisory</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                We believe in objective legal evaluation, explaining your legal merits transparently before initiating proceedings.
              </p>
            </div>

            <div class="space-y-3 p-6 rounded-lg bg-slate-800/80 border border-slate-700">
              <div class="size-10 rounded-md bg-amber-500 text-slate-950 flex items-center justify-center font-bold">
                03
              </div>
              <h3 class="text-lg font-bold text-white font-serif">Reliable Operating Hours</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Open consistently Monday to Saturday from 8:00 AM to 3:00 PM to accommodate morning consultations and court dates.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-Page CTA Band -->
      <section class="py-16 bg-amber-500 text-slate-950">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight">
            Need Legal Advice or Court Assistance in Lahore Cantt?
          </h2>
          <p class="text-base sm:text-lg max-w-2xl mx-auto font-medium text-slate-900">
            Contact G&Z Legal Nexus directly or visit our office at Chamber 15, Tufail Market during working hours.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-4">
            <a 
              v-if="phone"
              :href="`tel:${phoneClean}`"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-md bg-slate-900 text-white font-semibold shadow-md hover:bg-slate-800 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-amber-400" />
              <span>Call {{ phone }}</span>
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3.5 rounded-md bg-white text-slate-900 font-semibold shadow-md hover:bg-slate-100 transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Send Form Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Chamber & Visual Gallery Section -->
      <section id="gallery" class="py-20 bg-slate-50 border-b border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-slate-500">Chamber Environment</h2>
            <p class="text-3xl font-serif font-bold text-slate-900">Professional Legal Setting</p>
            <p class="text-sm text-slate-600">
              Visual overview of professional law environments and legal practice resources.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <template v-for="(img, idx) in stockImages" :key="idx">
              <div 
                v-if="!imageErrorState[idx]"
                class="rounded-lg overflow-hidden border border-slate-200 bg-white shadow-xs group"
              >
                <img 
                  :src="img.url" 
                  :alt="img.alt"
                  width="1200"
                  height="800"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300"
                  @error="handleImageError(idx)"
                />
                <div class="p-4 border-t border-slate-100">
                  <p class="text-xs font-medium text-slate-600">{{ img.alt }}</p>
                </div>
              </div>
            </template>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white scroll-mt-20 border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center mb-12 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-slate-500">Working Schedule</h2>
            <p class="text-3xl font-serif font-bold text-slate-900">Chamber Opening Hours</p>
            <p class="text-sm text-slate-600">
              Our office hours correspond with court schedule availability in Lahore Cantt.
            </p>
          </div>

          <div class="bg-slate-50 rounded-lg border border-slate-200 overflow-hidden divide-y divide-slate-200 shadow-xs">
            <div 
              v-for="item in formattedHours" 
              :key="item.day"
              class="flex items-center justify-between px-6 py-4 text-sm"
              :class="{ 'bg-amber-50 font-semibold text-slate-900': currentDayName === item.day }"
            >
              <div class="flex items-center gap-3">
                <UIcon 
                  name="i-lucide-calendar" 
                  class="size-4"
                  :class="currentDayName === item.day ? 'text-slate-900' : 'text-slate-400'"
                />
                <span>{{ item.day }}</span>
                <span 
                  v-if="currentDayName === item.day" 
                  class="px-2 py-0.5 text-xs bg-slate-900 text-amber-400 rounded-full font-medium"
                >
                  Today
                </span>
              </div>
              <span class="font-mono text-slate-700" :class="{ 'text-slate-900 font-bold': currentDayName === item.day }">
                {{ item.text }}
              </span>
            </div>
          </div>

        </div>
      </section>

      <!-- Location & Interactive Google Map Section -->
      <section class="py-20 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-semibold uppercase tracking-widest text-slate-500 mb-2">Office Address</h2>
                <p class="text-3xl font-serif font-bold text-slate-900">Find Our Chamber</p>
              </div>

              <div class="p-6 rounded-lg bg-white border border-slate-200 space-y-4 shadow-xs">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-slate-900 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Full Address</h3>
                    <p class="text-sm text-slate-700 mt-1 leading-relaxed">
                      {{ address }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-3 border-t border-slate-100" v-if="phone">
                  <UIcon name="i-lucide-phone" class="size-5 text-slate-900 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Telephone</h3>
                    <p class="text-sm text-slate-700 mt-1">
                      <a :href="`tel:${phoneClean}`" class="hover:underline font-medium">{{ phone }}</a>
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-3 border-t border-slate-100">
                  <UIcon name="i-lucide-navigation" class="size-5 text-slate-900 shrink-0 mt-1" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Landmark Note</h3>
                    <p class="text-sm text-slate-700 mt-1">
                      Located in Tufail Market on Tufail Road, opposite Cantt Courts.
                    </p>
                  </div>
                </div>
              </div>

              <div>
                <a 
                  :href="mapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-md bg-slate-900 text-white font-semibold text-sm shadow-xs hover:bg-slate-800 transition-colors w-full justify-center"
                >
                  <UIcon name="i-lucide-external-link" class="size-4 text-amber-400" />
                  <span>Open Directions in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-lg overflow-hidden border border-slate-200 shadow-md bg-white h-96 sm:h-[450px] relative">
                <iframe
                  title="G&Z Legal Nexus Location Map"
                  :src="mapEmbedUrl"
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

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white border-b border-slate-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-slate-500">Frequently Asked Questions</h2>
            <p class="text-3xl font-serif font-bold text-slate-900">Client Information & Guidance</p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx"
              class="group rounded-lg border border-slate-200 bg-slate-50 p-6 [&_summary::-webkit-details-marker]:hidden cursor-pointer"
            >
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-slate-900 focus:outline-hidden">
                <span>{{ item.question }}</span>
                <span class="ml-4 shrink-0 transition-transform group-open:-rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-600" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-700 leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-semibold uppercase tracking-widest text-slate-500 mb-2">Get in Touch</h2>
                <p class="text-3xl font-serif font-bold text-slate-900">Contact G&Z Legal Nexus</p>
              </div>

              <p class="text-sm text-slate-700 leading-relaxed">
                If you require legal advice, formal representation, or document drafting, please contact our office during operating hours or submit your details using the form.
              </p>

              <div class="space-y-4 pt-2">
                <div class="p-4 rounded-md bg-white border border-slate-200 flex items-start gap-4" v-if="phone">
                  <UIcon name="i-lucide-phone" class="size-5 text-slate-900 shrink-0 mt-1" />
                  <div>
                    <span class="text-xs text-slate-500 font-bold uppercase tracking-wider block">Phone Contact</span>
                    <a :href="`tel:${phoneClean}`" class="text-base font-semibold text-slate-900 hover:underline">{{ phone }}</a>
                  </div>
                </div>

                <div class="p-4 rounded-md bg-white border border-slate-200 flex items-start gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-slate-900 shrink-0 mt-1" />
                  <div>
                    <span class="text-xs text-slate-500 font-bold uppercase tracking-wider block">Chamber Address</span>
                    <span class="text-sm text-slate-800 font-medium">{{ address }}</span>
                  </div>
                </div>

                <div class="p-4 rounded-md bg-white border border-slate-200 flex items-start gap-4">
                  <UIcon name="i-lucide-clock" class="size-5 text-slate-900 shrink-0 mt-1" />
                  <div>
                    <span class="text-xs text-slate-500 font-bold uppercase tracking-wider block">Working Hours</span>
                    <span class="text-sm text-slate-800 font-medium">Monday – Saturday: 8:00 AM – 3:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="p-8 rounded-lg bg-white border border-slate-200 shadow-sm space-y-6">
                <div>
                  <h3 class="text-xl font-serif font-bold text-slate-900">Send an Enquiry</h3>
                  <p class="text-xs text-slate-500 mt-1">This form opens your email app with your message ready to send.</p>
                </div>

                <form @submit.prevent="handleContactSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot Field for Spam Protection -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-honeypot">Website</label>
                    <input 
                      id="website-honeypot"
                      v-model="formState.website" 
                      type="text" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <div>
                    <label for="contact-name" class="block text-sm font-semibold text-slate-800 mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="formState.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-2.5 rounded-md border border-slate-300 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 text-sm text-slate-900 outline-hidden"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1">{{ formErrors.name }}</p>
                  </div>

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div>
                      <label for="contact-email" class="block text-sm font-semibold text-slate-800 mb-1">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        v-model="formState.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-2.5 rounded-md border border-slate-300 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 text-sm text-slate-900 outline-hidden"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      />
                      <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1">{{ formErrors.email }}</p>
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-sm font-semibold text-slate-800 mb-1">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input
                        id="contact-phone"
                        v-model="formState.phone"
                        type="tel"
                        maxlength="30"
                        autocomplete="tel"
                        class="w-full px-4 py-2.5 rounded-md border border-slate-300 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 text-sm text-slate-900 outline-hidden"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                      />
                      <p v-if="formErrors.phone" id="phone-error" class="text-xs text-red-600 mt-1">{{ formErrors.phone }}</p>
                    </div>
                  </div>

                  <div>
                    <label for="contact-message" class="block text-sm font-semibold text-slate-800 mb-1">
                      Case Details or Inquiry <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formState.message"
                      rows="4"
                      required
                      maxlength="2000"
                      class="w-full px-4 py-2.5 rounded-md border border-slate-300 focus:border-slate-900 focus:ring-1 focus:ring-slate-900 text-sm text-slate-900 outline-hidden"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1">{{ formErrors.message }}</p>
                  </div>

                  <div v-if="formFeedbackMessage" aria-live="polite" class="p-3 rounded-md text-xs font-medium" :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'">
                    {{ formFeedbackMessage }}
                  </div>

                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-md bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-colors shadow-xs disabled:opacity-50 cursor-pointer"
                  >
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Open Email App to Send' }}</span>
                  </button>

                </form>
              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-slate-900">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-8 bg-amber-500 text-slate-950 font-serif font-bold text-lg flex items-center justify-center rounded-md">
                GZ
              </div>
              <span class="font-serif text-lg font-bold text-white">{{ title }}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed max-w-sm">
              Law firm situated at Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore. Serving individual and corporate clients with legal advice and representation.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2 text-xs">
            <span class="font-bold text-white uppercase tracking-wider block mb-2">Quick Navigation</span>
            <p><a href="#about" class="hover:text-white transition-colors">About Firm</a></p>
            <p><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></p>
            <p><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></p>
            <p><a href="#faq" class="hover:text-white transition-colors">FAQ</a></p>
            <p><a href="#contact" class="hover:text-white transition-colors">Contact</a></p>
          </div>

          <div class="md:col-span-4 space-y-2 text-xs">
            <span class="font-bold text-white uppercase tracking-wider block mb-2">Location & Hours</span>
            <p class="text-slate-300">{{ address }}</p>
            <p class="text-slate-300" v-if="phone">Tel: {{ phone }}</p>
            <p class="text-amber-400 mt-2">Mon – Sat: 8:00 AM – 3:00 PM</p>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p class="text-slate-600">Official business information page.</p>
        </div>

      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          v-if="phone" 
          :href="`tel:${phoneClean}`" 
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-md bg-slate-900 text-white font-semibold text-sm shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4 text-amber-400" />
          <span>Call Office</span>
        </a>
        <a 
          v-else
          href="#contact"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-md bg-slate-900 text-white font-semibold text-sm shadow-xs"
        >
          <UIcon name="i-lucide-mail" class="size-4 text-amber-400" />
          <span>Contact</span>
        </a>

        <a 
          :href="mapsLink" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-md bg-slate-100 border border-slate-300 text-slate-900 font-semibold text-sm"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 text-slate-700" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
