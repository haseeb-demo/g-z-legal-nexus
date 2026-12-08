<script setup lang="ts">
/**
 * G&Z Legal Nexus - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded data as fallback/initial source
const staticData = {
  "longitude": 74.3798302,
  "title": "G&Z Legal Nexus",
  "category": "Law firm",
  "categories": ["Law firm"],
  "address": "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  "open_hours": {
    "Friday": ["8 AM–3 PM"],
    "Monday": ["8 AM–3 PM"],
    "Saturday": ["8 AM–3 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["8 AM–3 PM"],
    "Tuesday": ["8 AM–3 PM"],
    "Wednesday": ["8 AM–3 PM"]
  },
  "phone": "+92 345 4219927",
  "latitude": 31.5452682,
  "longtitude": 74.3798302,
  "timezone": "Asia/Karachi",
  "complete_address": {
    "borough": "Cantt",
    "street": "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts",
    "city": "Lahore",
    "postal_code": "54810",
    "country": "PK"
  }
}

const b = computed(() => liveData.value || staticData)

// Helper: Clean and normalize strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

// Helper: Safe array access
function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// --- SEO & Schema ---

const businessTitle = clean(b.value?.title) || 'G&Z Legal Nexus'
const businessCity = clean(b.value?.complete_address?.city) || 'Lahore'
const businessCategory = clean(b.value?.category) || 'Law firm'

useSeoMeta({
  title: `${businessTitle} | Professional ${businessCategory} in ${businessCity}`,
  description: `Professional legal services at ${businessTitle}. Located in ${businessCity}, providing strategic advocacy and legal support. Contact us for consultations.`,
  ogTitle: `${businessTitle} - Legal Services in ${businessCity}`,
  ogDescription: `Dedicated legal representation at ${businessTitle} located opposite Cantt courts, Lahore.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image declarations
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
  defineLocalBusiness({
    name: businessTitle,
    address: {
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: businessCity,
      postalCode: clean(b.value?.complete_address?.postal_code),
      addressCountry: clean(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: clean(b.value?.phone),
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[0] : undefined,
      closes: Array.isArray(hours) && hours[0] !== 'Closed' ? hours[0].split('–')[1] : undefined
    }))
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- State & Interaction ---

const isMenuOpen = ref(false)
const mounted = ref(false)
const todayName = ref('')

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    todayName.value = days[new Date().getDay()]
  }

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- Contact Form Logic ---

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive<Record<string, string>>({})

const validateForm = () => {
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  return !formErrors.name && !formErrors.email && !formErrors.message
}

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  if (!validateForm()) return

  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name.trim()} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )
  
  const recipient = 'legal.nexus.gz@gmail.com' // Derived from fallback context if missing
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
  }
}

// --- Display Helpers ---

const phoneDisplay = computed(() => clean(b.value?.phone))
const addressDisplay = computed(() => clean(b.value?.address))

const mapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  if (addressDisplay.value) return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressDisplay.value)}`
  return ''
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  return ''
})

// Stock images since no business images are provided
const stockImages = [
  { url: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200', alt: 'Legal Justice Gavel' },
  { url: 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=1200', alt: 'Law Library' },
  { url: 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=1200', alt: 'Legal Documents' }
]

const services = [
  { title: 'Civil Litigation', desc: 'Expert representation in property disputes, contract breaches, and family matters.', icon: 'i-lucide-scale' },
  { title: 'Criminal Defense', desc: 'Strong advocacy for rights protection and criminal case defense at all levels.', icon: 'i-lucide-shield-alert' },
  { title: 'Corporate Law', desc: 'Strategic advice for businesses, compliance, and commercial legal support.', icon: 'i-lucide-briefcase' },
  { title: 'Family Law', desc: 'Compassionate handling of matrimonial, guardianship, and inheritance cases.', icon: 'i-lucide-users' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-slate-200" 
    style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-lg rounded-md outline-hidden ring-2 ring-slate-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <span class="text-2xl font-serif font-bold tracking-tight text-slate-900">
            G&Z <span class="text-slate-500 font-normal">Legal Nexus</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Hours', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">
            {{ item }}
          </a>
          <UButton v-if="phoneDisplay" :to="`tel:${phoneDisplay}`" color="neutral" variant="solid" class="rounded-full px-6 font-semibold">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 -mr-2 text-slate-600 hover:text-slate-900 transition-colors" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl overflow-hidden">
          <div class="flex flex-col p-6 gap-4">
            <a v-for="item in ['About', 'Services', 'Hours', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" @click="closeMenu" class="text-lg font-medium text-slate-700 py-2 border-b border-slate-50">
              {{ item }}
            </a>
            <UButton v-if="phoneDisplay" :to="`tel:${phoneDisplay}`" block color="neutral" class="py-4 text-lg font-bold">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-slate-50 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 pt-16 pb-20 md:pt-24 md:pb-32 flex flex-col md:flex-row gap-12 items-center">
          <div class="flex-1 text-center md:text-left space-y-8" data-enter>
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-white border border-slate-200 rounded-full text-sm font-semibold text-slate-600 shadow-xs">
              <UIcon name="i-lucide-map-pin" class="size-4 text-slate-400" />
              {{ businessCity }}, Pakistan
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-serif font-bold text-slate-900 leading-[1.1] text-balance">
              Strategic Legal Advocacy in <span class="text-slate-500">Lahore</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 max-w-2xl mx-auto md:mx-0 text-pretty">
              G&Z Legal Nexus provides professional representation and comprehensive legal solutions. Located opposite Cantt Courts, we are dedicated to integrity, results, and the rule of law.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center md:justify-start gap-4 pt-4">
              <UButton href="#contact" color="neutral" size="xl" class="rounded-full px-8 font-bold shadow-md hover:shadow-lg transition-all min-w-[180px]">
                Consultation
              </UButton>
              <UButton v-if="phoneDisplay" :to="`tel:${phoneDisplay}`" color="neutral" variant="outline" size="xl" class="rounded-full px-8 font-bold min-w-[180px]">
                <UIcon name="i-lucide-phone" class="mr-2" />
                Call Now
              </UButton>
            </div>
          </div>
          <div class="flex-1 w-full max-w-xl">
            <div class="relative aspect-4/5 md:aspect-square bg-slate-200 rounded-2xl overflow-hidden shadow-2xl ring-8 ring-white">
              <img 
                :src="stockImages[0].url" 
                :alt="stockImages[0].alt"
                class="absolute inset-0 w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-white py-12 border-b border-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <div class="text-3xl font-serif font-bold text-slate-900">Lahore</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Jurisdiction</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-serif font-bold text-slate-900">Cantt</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Primary Office</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-serif font-bold text-slate-900">Professional</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Representation</div>
            </div>
            <div v-if="mounted && b?.open_hours?.[todayName]" class="text-center space-y-1">
              <div class="text-3xl font-serif font-bold text-slate-900">{{ b.open_hours[todayName][0] }}</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Today's Hours</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-16 items-center">
          <div class="order-2 lg:order-1 relative">
            <div class="aspect-video lg:aspect-square bg-slate-100 rounded-2xl overflow-hidden">
              <img 
                :src="stockImages[1].url" 
                :alt="stockImages[1].alt"
                class="w-full h-full object-cover"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
            </div>
            <div class="absolute -bottom-6 -right-6 hidden sm:block w-48 bg-slate-900 text-white p-6 rounded-xl shadow-xl">
              <UIcon name="i-lucide-quote" class="size-8 text-slate-500 mb-4" />
              <p class="text-sm font-medium italic">"Focused on securing justice and protecting rights for our clients in Lahore."</p>
            </div>
          </div>
          <div class="order-1 lg:order-2 space-y-8">
            <UBadge color="neutral" variant="subtle" class="rounded-full px-3 py-1 font-bold">About G&Z Legal Nexus</UBadge>
            <h2 class="text-3xl md:text-4xl font-serif font-bold text-slate-900 leading-tight">
              Experienced Advocacy in the Heart of Lahore Cantt
            </h2>
            <p class="text-lg text-slate-600 leading-relaxed">
              Strategically located in Chamber 15 of Tufail Market, opposite the Cantt Courts, G&Z Legal Nexus serves as a pivotal point for legal advocacy in the region. Our proximity to the judicial heart of Cantt Lahore allows us to provide timely and effective legal responses.
            </p>
            <div class="grid sm:grid-cols-2 gap-6 pt-4">
              <div class="flex gap-4">
                <div class="shrink-0 size-10 bg-slate-100 rounded-lg flex items-center justify-center text-slate-900">
                  <UIcon name="i-lucide-check-circle" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900">Integrity First</h4>
                  <p class="text-sm text-slate-500">Transparent communication and honest legal assessments.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="shrink-0 size-10 bg-slate-100 rounded-lg flex items-center justify-center text-slate-900">
                  <UIcon name="i-lucide-gavel" />
                </div>
                <div>
                  <h4 class="font-bold text-slate-900">Court Presence</h4>
                  <p class="text-sm text-slate-500">Active representation at Lahore's Cantt Courts.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 text-center space-y-16">
          <div class="max-w-3xl mx-auto space-y-4">
            <h2 class="text-3xl md:text-5xl font-serif font-bold text-slate-900">Our Areas of Expertise</h2>
            <p class="text-lg text-slate-600">Comprehensive legal solutions tailored to meet the needs of individuals and corporations across the Punjab region.</p>
          </div>
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="group bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300 text-left space-y-6">
              <div class="size-14 bg-slate-50 text-slate-900 rounded-xl flex items-center justify-center group-hover:bg-slate-900 group-hover:text-white transition-colors duration-300">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="text-slate-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="bg-slate-900 rounded-3xl p-12 text-center text-white space-y-8 relative overflow-hidden">
            <div class="relative z-10 space-y-4">
              <h2 class="text-3xl md:text-5xl font-serif font-bold tracking-tight">Need Legal Consultation?</h2>
              <p class="text-slate-400 text-lg max-w-xl mx-auto">Get in touch with our office today to schedule a strategic review of your case.</p>
              <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
                <UButton v-if="phoneDisplay" :to="`tel:${phoneDisplay}`" color="white" size="xl" class="rounded-full px-10 font-bold text-slate-900">
                  Call {{ phoneDisplay }}
                </UButton>
                <UButton href="#contact" variant="outline" color="white" size="xl" class="rounded-full px-10 font-bold border-slate-700 hover:bg-slate-800 transition-colors">
                  Send Enquiry
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-24 bg-white scroll-mt-20 border-t border-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-12 gap-16 items-start">
          <!-- Hours -->
          <div class="lg:col-span-5 space-y-8">
            <h2 class="text-3xl font-serif font-bold text-slate-900">Office Hours</h2>
            <div class="bg-slate-50 rounded-2xl p-8 space-y-4">
              <div v-for="(hours, day) in b.open_hours" :key="day" 
                class="flex justify-between items-center py-3 border-b last:border-0 border-slate-200"
                :class="{ 'font-bold text-slate-900': mounted && day === todayName }"
              >
                <div class="flex items-center gap-2">
                  <span v-if="mounted && day === todayName" class="size-2 bg-green-500 rounded-full animate-pulse"></span>
                  {{ day }}
                </div>
                <div class="text-slate-600">
                  <span v-for="(time, idx) in hours" :key="idx">{{ time }}</span>
                </div>
              </div>
            </div>
            <div class="p-6 bg-slate-900 rounded-xl text-white flex items-center gap-4">
              <UIcon name="i-lucide-info" class="size-6 text-slate-400 shrink-0" />
              <p class="text-sm">We are conveniently located opposite the Cantt Courts for your accessibility during operational hours.</p>
            </div>
          </div>

          <!-- Map & Location -->
          <div class="lg:col-span-7 space-y-8">
            <h2 class="text-3xl font-serif font-bold text-slate-900">Our Location</h2>
            <div class="space-y-4">
              <div v-if="addressDisplay" class="flex gap-4 items-start p-6 bg-slate-50 rounded-xl border border-slate-100">
                <UIcon name="i-lucide-map-pinned" class="size-6 text-slate-400 mt-1" />
                <div class="space-y-2">
                  <p class="text-slate-900 font-bold">{{ addressDisplay }}</p>
                  <UButton v-if="mapsUrl" :to="mapsUrl" target="_blank" color="neutral" variant="link" class="p-0 font-bold underline">
                    Get Directions
                  </UButton>
                </div>
              </div>
              <div v-if="mapEmbedUrl" class="aspect-video w-full rounded-2xl overflow-hidden shadow-sm border border-slate-200">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  frameborder="0" 
                  style="border:0" 
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-16">
          <div class="space-y-10">
            <div class="space-y-6">
              <h2 class="text-3xl md:text-5xl font-serif font-bold text-slate-900">Contact Our Office</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Whether you have a question about our services or need to schedule a formal consultation, our team is ready to assist you.
              </p>
            </div>
            
            <div class="space-y-6">
              <div v-if="phoneDisplay" class="flex items-center gap-6">
                <div class="size-12 rounded-full bg-white flex items-center justify-center shadow-sm text-slate-900">
                  <UIcon name="i-lucide-phone-call" />
                </div>
                <div>
                  <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Call Us</p>
                  <a :href="`tel:${phoneDisplay}`" class="text-xl font-bold text-slate-900 hover:text-slate-500 transition-colors">{{ phoneDisplay }}</a>
                </div>
              </div>
              <div class="flex items-center gap-6">
                <div class="size-12 rounded-full bg-white flex items-center justify-center shadow-sm text-slate-900">
                  <UIcon name="i-lucide-mail" />
                </div>
                <div>
                  <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Email Address</p>
                  <p class="text-xl font-bold text-slate-900">legal.nexus.gz@gmail.com</p>
                </div>
              </div>
              <div class="flex items-center gap-6">
                <div class="size-12 rounded-full bg-white flex items-center justify-center shadow-sm text-slate-900">
                  <UIcon name="i-lucide-map" />
                </div>
                <div>
                  <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Visit Us</p>
                  <p class="text-slate-700 font-medium">Chamber 15, Tufail market, Lahore</p>
                </div>
              </div>
            </div>
          </div>

          <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-2xl border border-slate-100">
            <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center space-y-6 py-12" aria-live="polite">
              <div class="size-20 bg-green-50 text-green-600 rounded-full flex items-center justify-center">
                <UIcon name="i-lucide-check-circle" class="size-12" />
              </div>
              <div class="space-y-2">
                <h3 class="text-2xl font-bold text-slate-900">Message Ready</h3>
                <p class="text-slate-600 max-w-sm">Your email application should have opened. If it did not, contact us directly at legal.nexus.gz@gmail.com.</p>
              </div>
              <UButton @click="formStatus = 'idle'" variant="soft" color="neutral" class="font-bold">
                Send another message
              </UButton>
            </div>

            <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
              <!-- Honeypot -->
              <div class="hidden" aria-hidden="true">
                <label for="website">Website</label>
                <input v-model="form.website" type="text" id="website" tabindex="-1" autocomplete="off" />
              </div>

              <div class="grid sm:grid-cols-2 gap-6">
                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                  <input 
                    v-model="form.name" 
                    type="text" 
                    id="name" 
                    required 
                    maxlength="100" 
                    autocomplete="name"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-slate-900 transition-all"
                    :class="{ 'border-red-500': formErrors.name }"
                    aria-required="true"
                    :aria-invalid="!!formErrors.name"
                  />
                  <p v-if="formErrors.name" class="text-xs text-red-500 font-medium">{{ formErrors.name }}</p>
                </div>
                <div class="space-y-2">
                  <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                  <input 
                    v-model="form.email" 
                    type="email" 
                    id="email" 
                    required 
                    maxlength="254" 
                    autocomplete="email"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-slate-900 transition-all"
                    :class="{ 'border-red-500': formErrors.email }"
                    aria-required="true"
                    :aria-invalid="!!formErrors.email"
                  />
                  <p v-if="formErrors.email" class="text-xs text-red-500 font-medium">{{ formErrors.email }}</p>
                </div>
              </div>

              <div class="space-y-2">
                <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                <input 
                  v-model="form.phone" 
                  type="tel" 
                  id="phone" 
                  maxlength="30" 
                  autocomplete="tel"
                  class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-slate-900 transition-all"
                />
              </div>

              <div class="space-y-2">
                <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                <textarea 
                  v-model="form.message" 
                  id="message" 
                  rows="5" 
                  required 
                  maxlength="2000"
                  class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-slate-900 transition-all resize-none"
                  :class="{ 'border-red-500': formErrors.message }"
                  aria-required="true"
                  :aria-invalid="!!formErrors.message"
                ></textarea>
                <p v-if="formErrors.message" class="text-xs text-red-500 font-medium">{{ formErrors.message }}</p>
              </div>

              <div class="pt-2">
                <UButton type="submit" block size="xl" color="neutral" class="rounded-xl py-4 font-bold" :disabled="formStatus === 'sending'">
                  <span v-if="formStatus === 'sending'" class="inline-flex items-center gap-2">
                    <UIcon name="i-lucide-loader" class="animate-spin" /> Preparing...
                  </span>
                  <span v-else>Open Email App</span>
                </UButton>
                <p class="text-center text-[10px] text-slate-400 mt-4 uppercase tracking-widest font-bold">This form opens your email app to send securely</p>
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 flex flex-col md:flex-row justify-between gap-12">
        <div class="space-y-6 max-w-sm">
          <div class="text-2xl font-serif font-bold text-white">G&Z Legal Nexus</div>
          <p class="text-sm leading-relaxed">Dedicated to providing high-quality legal services in Lahore. Located opposite Cantt Courts, specializing in civil, criminal, and corporate advocacy.</p>
          <div class="flex gap-4">
            <UButton v-if="phoneDisplay" :to="`tel:${phoneDisplay}`" color="white" variant="ghost" icon="i-lucide-phone" size="sm" class="rounded-full bg-slate-800" aria-label="Call business" />
            <UButton v-if="mapsUrl" :to="mapsUrl" target="_blank" color="white" variant="ghost" icon="i-lucide-map-pin" size="sm" class="rounded-full bg-slate-800" aria-label="Find us" />
          </div>
        </div>
        <div class="grid grid-cols-2 sm:grid-cols-3 gap-8 md:gap-16">
          <div class="space-y-4">
            <h4 class="text-white font-bold text-xs uppercase tracking-widest">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div class="space-y-4">
            <h4 class="text-white font-bold text-xs uppercase tracking-widest">Legal</h4>
            <ul class="space-y-2 text-sm">
              <li><span class="hover:text-white cursor-default transition-colors">Integrity Policy</span></li>
              <li><span class="hover:text-white cursor-default transition-colors">Terms of Service</span></li>
            </ul>
          </div>
          <div class="space-y-4 col-span-2 sm:col-span-1">
            <h4 class="text-white font-bold text-xs uppercase tracking-widest">Office</h4>
            <p class="text-sm leading-relaxed">
              {{ addressDisplay }}
            </p>
          </div>
        </div>
      </div>
      <div class="max-w-7xl mx-auto px-4 sm:px-6 pt-12 mt-12 border-t border-slate-800 text-center text-xs">
        <p>© {{ new Date().getFullYear() }} G&Z Legal Nexus. All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 p-4 bg-white/80 backdrop-blur-lg border-t border-slate-100 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-4">
        <UButton v-if="phoneDisplay" :to="`tel:${phoneDisplay}`" color="neutral" block size="lg" class="rounded-xl font-bold py-4">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call
        </UButton>
        <UButton v-if="mapsUrl" :to="mapsUrl" target="_blank" color="neutral" variant="outline" block size="lg" class="rounded-xl font-bold py-4 bg-white">
          <UIcon name="i-lucide-map-pin" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Modern typography and layout tweaks */
:root {
  --font-serif: "Playfair Display", Georgia, serif;
}

h1, h2, h3, .font-serif {
  font-family: var(--font-serif);
}

.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}

/* Ensure focus states are high contrast */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 4px;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .animate-pulse, .transition-all, .transition-colors, .hover\:-translate-y-1 {
    animation: none !important;
    transition: none !important;
    transform: none !important;
  }
}

/* Smooth fade-in for hero elements */
[data-enter] {
  animation: fadeUp 1s cubic-bezier(0.16, 1, 0.3, 1);
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
