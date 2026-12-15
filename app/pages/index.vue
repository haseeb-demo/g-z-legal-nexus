<script setup lang="ts">
/**
 * G&Z Legal Nexus - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback logic for local development if the API isn't ready
const raw = {
  longitude: 74.3798302,
  title: "G&Z Legal Nexus",
  categories: ["Law firm"],
  category: "Law firm",
  address: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  open_hours: {
    "Friday": ["8 AM–3 PM"],
    "Monday": ["8 AM–3 PM"],
    "Saturday": ["8 AM–3 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["8 AM–3 PM"],
    "Tuesday": ["8 AM–3 PM"],
    "Wednesday": ["8 AM–3 PM"]
  },
  phone: "+92 345 4219927",
  timezone: "Asia/Karachi",
  latitude: 31.5452682,
  longtitude: 74.3798302,
  complete_address: {
    borough: "Cantt",
    street: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts",
    city: "Lahore",
    postal_code: "54810",
    state: "",
    country: "PK"
  }
}

const b = computed(() => live.value || raw)

// --- Helper Functions ---

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'G&Z Legal Nexus')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Law Firm')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Cantt')

// --- SEO & Meta ---

const pageTitle = computed(() => `${businessName.value} | Professional ${businessCategory.value} in ${city.value}`)
const pageDesc = computed(() => {
  const addr = cleanString(b.value?.address)
  return `G&Z Legal Nexus is a premier law firm in ${city.value}, providing professional legal advocacy and strategic counsel. Located at ${addr}.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// --- Practice Areas (Derived for a general Law Firm) ---

const practiceAreas = [
  {
    title: 'Civil Advocacy',
    desc: 'Expert representation in property disputes, contractual issues, and family law matters within the Lahore jurisdiction.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Criminal Defense',
    desc: 'Comprehensive defense strategies and legal advocacy for individuals facing criminal charges in the local courts.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Corporate Counsel',
    desc: 'Legal advisory for small to medium enterprises, focusing on compliance, registration, and commercial contracts.',
    icon: 'i-lucide-briefcase'
  },
  {
    title: 'Litigation Support',
    desc: 'Strategic courtroom representation located conveniently opposite the Cantt Courts for immediate legal action.',
    icon: 'i-lucide-gavel'
  }
]

// --- Contact Form Logic ---

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = reactive({ name: '', email: '', message: '' })

const validate = () => {
  let valid = true
  errors.name = !form.name.trim() ? 'Name is required' : ''
  errors.email = !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? 'Valid email is required' : ''
  errors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (errors.name || errors.email || errors.message) valid = false
  return valid
}

const handleSubmit = () => {
  if (form.website) {
    status.value = 'success' // Silent drop for bots
    return
  }

  if (!validate()) return

  status.value = 'sending'
  
  const recipient = cleanString(b.value?.emails?.[0]) || 'info@gzlegalnexus.example'
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    status.value = 'success'
  }, 1000)
}

// --- Navigation State ---

const isMenuOpen = ref(false)
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

// --- Time & Hours Logic ---

const todayDay = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// --- Structured Data ---

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    telephone: b.value?.phone,
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude ?? b.value?.longtitude)
    }
  })
])

// --- Image Strategy ---
// Using professional legal stock photos as primary fallback since images[] is empty
const heroImage = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop"
const aboutImage = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop"

</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-blue-100 selection:text-blue-900"
    :style="{
      '--brand': '#1e3a8a',
      '--brand-dark': '#172554',
      '--brand-soft': '#eff6ff',
      '--brand-ink': '#1e40af'
    }"
  >
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:text-(--brand-ink) focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden items-center gap-8 md:flex">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.label }}
          </a>
          <UButton :to="'tel:' + b?.phone" color="primary" class="bg-(--brand) hover:bg-(--brand-dark)">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="flex size-10 items-center justify-center rounded-md text-slate-600 md:hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Overlay -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <nav class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="rounded-md px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50" @click="isMenuOpen = false">
              {{ link.label }}
            </a>
            <hr class="border-slate-100">
            <div class="flex flex-col gap-3 pt-2">
              <UButton :to="'tel:' + b?.phone" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">
                Call Now
              </UButton>
            </div>
          </nav>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-950 py-20 lg:min-h-[70dvh] lg:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            :src="heroImage" 
            alt="Professional Legal Environment" 
            class="size-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
            decoding="async"
          />
          <div class="absolute inset-0 bg-linear-to-b from-slate-950/80 via-slate-950/60 to-slate-950"></div>
        </div>

        <div class="relative z-10 mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl text-balance">
            <UBadge variant="subtle" class="mb-4 bg-white/10 text-blue-200 backdrop-blur-xs">
              {{ businessCategory }} in {{ borough }}, {{ city }}
            </UBadge>
            <h1 class="text-4xl font-extrabold tracking-tight text-white sm:text-5xl lg:text-6xl">
              Committed to Strategic Legal Excellence
            </h1>
            <p class="mt-6 text-pretty text-lg leading-relaxed text-slate-300 sm:text-xl">
              G&Z Legal Nexus provides professional advocacy and comprehensive legal solutions. 
              Situated strategically opposite the Cantt Courts in Lahore, we offer timely counsel and 
              robust representation for all your legal needs.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <UButton size="xl" href="#contact" class="bg-(--brand) px-8 hover:bg-(--brand-dark)">
                Book a Consultation
              </UButton>
              <UButton size="xl" variant="outline" :to="'tel:' + b?.phone" class="border-white/20 px-8 text-white hover:bg-white/10">
                Call +92 345 4219927
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Banner -->
      <section class="border-b border-slate-100 bg-slate-50 py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 md:grid-cols-4 md:gap-8">
            <div class="flex flex-col items-center justify-center text-center">
              <span class="text-sm font-semibold tracking-wider text-slate-500 uppercase">Proximity</span>
              <span class="mt-1 font-bold text-slate-900">Opposite Cantt Courts</span>
            </div>
            <div class="flex flex-col items-center justify-center text-center">
              <span class="text-sm font-semibold tracking-wider text-slate-500 uppercase">Availability</span>
              <span class="mt-1 font-bold text-slate-900">Mon–Sat: 8 AM–3 PM</span>
            </div>
            <div class="flex flex-col items-center justify-center text-center">
              <span class="text-sm font-semibold tracking-wider text-slate-500 uppercase">Service Area</span>
              <span class="mt-1 font-bold text-slate-900">{{ city }}, Pakistan</span>
            </div>
            <div class="flex flex-col items-center justify-center text-center">
              <span class="text-sm font-semibold tracking-wider text-slate-500 uppercase">Language</span>
              <span class="mt-1 font-bold text-slate-900">English & Urdu</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2 lg:gap-24">
            <div class="relative">
              <div class="absolute -top-4 -left-4 size-32 rounded-2xl bg-blue-50/50"></div>
              <img 
                :src="aboutImage" 
                alt="Law Firm Interior" 
                class="relative aspect-4/3 rounded-2xl object-cover shadow-2xl"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
                Your Trusted Legal Nexus in Lahore
              </h2>
              <div class="mt-6 space-y-6 text-lg text-slate-600">
                <p>
                  G&Z Legal Nexus stands at the intersection of expertise and integrity. 
                  Based in Chamber 15 of Tufail Market, our firm has established a reputation 
                  for meticulous legal research and aggressive advocacy.
                </p>
                <p>
                  Our location opposite the Cantt Courts ensures that we are always at the 
                  forefront of local legal proceedings, allowing us to provide our clients with 
                  real-time updates and immediate courtroom representation.
                </p>
                <ul class="grid grid-cols-1 gap-4 pt-4 sm:grid-cols-2">
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-blue-600" />
                    <span class="text-sm font-medium">Strategic Location</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-blue-600" />
                    <span class="text-sm font-medium">Personalized Counsel</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-blue-600" />
                    <span class="text-sm font-medium">Proven Experience</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-blue-600" />
                    <span class="text-sm font-medium">Results Oriented</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Core Practice Areas</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-600">
              We offer specialized legal services tailored to the complexities of the Pakistani legal system.
            </p>
          </div>

          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="area in practiceAreas" :key="area.title" class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-blue-50 text-(--brand-ink) group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="area.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ area.title }}</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">
                {{ area.desc }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="bg-(--brand) py-16">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-white">Need Urgent Legal Advice?</h2>
          <p class="mt-4 text-lg text-blue-100">
            Our experts are available Mon–Sat during court hours to discuss your case.
          </p>
          <div class="mt-8 flex justify-center gap-4">
            <UButton size="xl" color="white" :to="'tel:' + b?.phone" class="px-8 font-bold text-(--brand-ink)">
              Call Now
            </UButton>
            <UButton size="xl" variant="outline" href="#contact" class="border-white/30 px-8 text-white hover:bg-white/10">
              Message Us
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="location" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <!-- Location Details -->
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Visit Our Chambers</h2>
              <p class="mt-4 text-lg text-slate-600">
                Conveniently located in the heart of Lahore Cantt's legal district.
              </p>

              <div class="mt-8 space-y-8">
                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-blue-50 text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="mt-1 text-slate-600">
                      Chamber 15, Tufail Market, Tufail Rd<br>
                      Opposite Cantt Courts, Lahore 54810, Pakistan
                    </p>
                    <UButton 
                      variant="link" 
                      color="primary" 
                      class="mt-2 p-0 text-(--brand-ink)"
                      :to="'https://www.google.com/maps/dir/?api=1&destination=' + b?.latitude + ',' + b?.longitude"
                      target="_blank"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-blue-50 text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Consultation Hours</h3>
                    <div class="mt-2 space-y-1">
                      <div v-for="(hours, day) in b?.open_hours" :key="day" 
                           class="flex w-64 justify-between text-sm"
                           :class="{ 'font-bold text-blue-700': todayDay === day }">
                        <span>{{ day }}</span>
                        <span>{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-blue-50 text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Direct Line</h3>
                    <p class="mt-1 text-slate-600">{{ b?.phone }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="overflow-hidden rounded-2xl bg-slate-100 shadow-sm min-h-[400px]">
              <iframe
                v-if="safeNumber(b?.latitude) && safeNumber(b?.longitude)"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0; min-height: 400px;"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACEME&q=${b?.latitude},${b?.longitude}`.replace('REPLACEME', '')"
                :title="businessName + ' Map Location'"
                loading="lazy"
                allowfullscreen
              ></iframe>
              <div v-else class="flex h-full items-center justify-center p-8 text-center text-slate-400">
                <div class="flex flex-col items-center gap-4">
                  <UIcon name="i-lucide-map" class="size-12" />
                  <p>Map view is available on external site.</p>
                  <UButton :to="b?.link" target="_blank" variant="subtle" color="primary">View on Google Maps</UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="scroll-mt-24 bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl">
            <div class="mb-12 text-center">
              <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Send Secure Enquiry</h2>
              <p class="mt-4 text-slate-400">
                Fill out the form below and our legal team will review your enquiry. 
                This form prepares a message in your default email application.
              </p>
            </div>

            <form @submit.prevent="handleSubmit" class="space-y-6 rounded-3xl bg-white/5 p-8 backdrop-blur-sm border border-white/10">
              <!-- Honeypot -->
              <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />

              <div class="grid gap-6 sm:grid-cols-2">
                <div class="space-y-2">
                  <label for="name" class="text-sm font-medium text-slate-300">Full Name *</label>
                  <input 
                    v-model="form.name" 
                    type="text" 
                    id="name" 
                    required 
                    maxlength="100"
                    class="block w-full rounded-lg border-white/10 bg-white/5 px-4 py-3 text-white placeholder:text-slate-500 focus:border-blue-500 focus:ring-blue-500"
                    :class="{ 'border-red-500': errors.name }"
                    placeholder="Enter your name"
                  />
                  <p v-if="errors.name" class="text-xs text-red-400">{{ errors.name }}</p>
                </div>
                <div class="space-y-2">
                  <label for="email" class="text-sm font-medium text-slate-300">Email Address *</label>
                  <input 
                    v-model="form.email" 
                    type="email" 
                    id="email" 
                    required 
                    maxlength="254"
                    class="block w-full rounded-lg border-white/10 bg-white/5 px-4 py-3 text-white placeholder:text-slate-500 focus:border-blue-500 focus:ring-blue-500"
                    :class="{ 'border-red-500': errors.email }"
                    placeholder="you@example.com"
                  />
                  <p v-if="errors.email" class="text-xs text-red-400">{{ errors.email }}</p>
                </div>
              </div>

              <div class="space-y-2">
                <label for="phone" class="text-sm font-medium text-slate-300">Phone Number (Optional)</label>
                <input 
                  v-model="form.phone" 
                  type="tel" 
                  id="phone" 
                  maxlength="30"
                  class="block w-full rounded-lg border-white/10 bg-white/5 px-4 py-3 text-white placeholder:text-slate-500 focus:border-blue-500 focus:ring-blue-500"
                  placeholder="+92 XXX XXXXXXX"
                />
              </div>

              <div class="space-y-2">
                <label for="message" class="text-sm font-medium text-slate-300">Message *</label>
                <textarea 
                  v-model="form.message" 
                  id="message" 
                  rows="4" 
                  required 
                  maxlength="2000"
                  class="block w-full rounded-lg border-white/10 bg-white/5 px-4 py-3 text-white placeholder:text-slate-500 focus:border-blue-500 focus:ring-blue-500"
                  :class="{ 'border-red-500': errors.message }"
                  placeholder="Describe your legal matter briefly..."
                ></textarea>
                <p v-if="errors.message" class="text-xs text-red-400">{{ errors.message }}</p>
              </div>

              <div class="flex flex-col items-center gap-4 pt-2">
                <UButton 
                  type="submit" 
                  size="xl" 
                  block 
                  class="bg-(--brand) hover:bg-(--brand-dark)"
                  :loading="status === 'sending'"
                >
                  Prepare Enquiry Email
                </UButton>
                <p class="text-xs text-slate-500">
                  By clicking, your email app will open with your enquiry drafted.
                </p>
              </div>

              <div v-if="status === 'success'" aria-live="polite" class="rounded-lg bg-green-500/10 p-4 text-center text-green-400 border border-green-500/20">
                Email application opened. Please ensure you click "Send" in your app.
              </div>
            </form>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold text-slate-900">Common Questions</h2>
          </div>
          <div class="mt-12 space-y-4">
            <details class="group rounded-xl border border-slate-200 bg-white p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 font-bold text-slate-900">
                Where exactly is G&Z Legal Nexus located?
                <UIcon name="i-lucide-plus" class="size-5 transition duration-300 group-open:-rotate-45" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                We are located at Chamber 15, Tufail Market, Lahore Cantt, which is strategically positioned directly opposite the Cantt Courts.
              </p>
            </details>
            <details class="group rounded-xl border border-slate-200 bg-white p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 font-bold text-slate-900">
                What are your consultation hours?
                <UIcon name="i-lucide-plus" class="size-5 transition duration-300 group-open:-rotate-45" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                We are open for consultations from Monday to Saturday, between 8:00 AM and 3:00 PM. We remain closed on Sundays.
              </p>
            </details>
            <details class="group rounded-xl border border-slate-200 bg-white p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 font-bold text-slate-900">
                Do I need to book an appointment?
                <UIcon name="i-lucide-plus" class="size-5 transition duration-300 group-open:-rotate-45" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                While we accept walk-ins during court hours, we highly recommend booking an appointment via our contact form or by calling +92 345 4219927 to ensure a dedicated legal expert is available.
              </p>
            </details>
            <details class="group rounded-xl border border-slate-200 bg-white p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 font-bold text-slate-900">
                What types of cases do you handle?
                <UIcon name="i-lucide-plus" class="size-5 transition duration-300 group-open:-rotate-45" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                We handle a wide range of legal matters including civil litigation, criminal defense, family law disputes, and corporate legal advisory services.
              </p>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-16 pb-24 md:pb-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="col-span-2">
            <div class="flex items-center gap-2">
              <div class="flex size-8 items-center justify-center rounded bg-(--brand) text-white">
                <UIcon name="i-lucide-scale" class="size-5" />
              </div>
              <span class="text-lg font-bold text-slate-900">{{ businessName }}</span>
            </div>
            <p class="mt-4 max-w-sm text-sm text-slate-500 leading-relaxed">
              Professional legal advocacy and strategic counsel based in Lahore Cantt. Dedicated to achieving legal justice and protecting our clients' interests within the Pakistani legal system.
            </p>
          </div>
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Quick Links</h4>
            <ul class="mt-4 space-y-2">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm text-slate-500 hover:text-(--brand-ink)">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Legal Notice</h4>
            <p class="mt-4 text-xs text-slate-400 leading-relaxed">
              The information on this website is for general information purposes only and does not constitute professional legal advice.
            </p>
            <div class="mt-6 flex gap-4">
              <UButton v-if="b?.link" :to="b.link" target="_blank" icon="i-lucide-map" size="xs" variant="ghost" color="primary">Maps</UButton>
            </div>
          </div>
        </div>
        <div class="mt-16 border-t border-slate-200 pt-8 text-center text-sm text-slate-400">
          &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed bottom-0 inset-x-0 z-50 bg-white border-t border-slate-100 px-4 py-3 flex items-center gap-3 md:hidden shadow-[0_-4px_12px_rgba(0,0,0,0.05)] pb-[calc(env(safe-area-inset-bottom)+0.75rem)]">
      <UButton :to="'tel:' + b?.phone" block size="lg" class="flex-1 bg-(--brand) hover:bg-(--brand-dark) py-4">
        <UIcon name="i-lucide-phone" /> Call Firm
      </UButton>
      <UButton 
        :to="'https://www.google.com/maps/dir/?api=1&destination=' + b?.latitude + ',' + b?.longitude"
        target="_blank" 
        block 
        size="lg" 
        variant="outline" 
        class="flex-1 border-slate-200 text-slate-700 py-4"
      >
        <UIcon name="i-lucide-map-pin" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Custom transitions or utilities can go here if needed */
.text-balance { text-wrap: balance; }
.text-pretty { text-wrap: pretty; }
</style>
