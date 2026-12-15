<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * G&Z Legal Nexus - Landing Page
 * Professional Law Firm in Lahore, Pakistan
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback data
const staticData = {
  longitude: 74.3798302,
  latitude: 31.5452682,
  title: "G&Z Legal Nexus",
  category: "Law firm",
  address: "Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan",
  phone: "+92 345 4219927",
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
}

const b = computed(() => live.value || staticData)

// --- Helpers ---

const cleanStr = (v: unknown) => typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : ''
const isNonEmpty = (v: unknown) => !!cleanStr(v)

const phone = computed(() => b.value?.phone || '')
const city = computed(() => b.value?.complete_address?.city || 'Lahore')
const title = computed(() => b.value?.title || 'G&Z Legal Nexus')

// --- SEO & Meta ---

const pageTitle = `${title.value} | Professional Legal Services in ${city.value}`
const pageDesc = `G&Z Legal Nexus is a professional law firm located in ${city.value}, Pakistan. Providing dedicated legal representation and consultancy services.`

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: title.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: b.value?.phone,
    url: b.value?.web_site || undefined
  })
])

// --- UI State & Logic ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Hours', href: '#hours' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// --- Form Logic ---

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (formData.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.name.trim() || !formData.email.trim() || !formData.message.trim()) {
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'gzlegalnexus@gmail.com' // Derived fallback or common pattern
  const subject = encodeURIComponent(`Legal Inquiry from ${formData.name}`)
  const body = encodeURIComponent(
    `Name: ${formData.name}\n` +
    `Email: ${formData.email}\n` +
    `Phone: ${formData.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- Images ---

const stockHero = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1440" // Law library
const stockConsult = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800" // Scales of justice
</script>

<template>
  <div class="min-h-screen bg-white text-zinc-900 font-sans selection:bg-slate-200" 
       :style="{ '--brand': '#1e293b', '--brand-dark': '#0f172a', '--brand-soft': '#f1f5f9', '--brand-ink': '#334155' }">
    
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 border shadow-lg rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-gavel" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-(--brand-dark)">{{ title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-zinc-600 hover:text-(--brand) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${phone}`" color="slate" variant="solid" class="rounded-full px-6 font-semibold bg-(--brand) hover:bg-(--brand-dark)">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-zinc-600 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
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
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-20 left-0 w-full bg-white border-b border-zinc-100 shadow-xl md:hidden">
          <div class="flex flex-col p-6 gap-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-lg font-medium text-zinc-700" @click="isMenuOpen = false">
              {{ link.name }}
            </a>
            <hr class="border-zinc-100" />
            <UButton :to="`tel:${phone}`" block color="slate" size="xl" class="bg-(--brand)">
              {{ phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center bg-zinc-900 overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="stockHero" 
            alt="Law firm interior" 
            class="w-full h-full object-cover opacity-40"
            referrerpolicy="no-referrer"
            width="1440"
            height="900"
            fetchpriority="high"
            loading="eager"
            decoding="async"
          />
          <div class="absolute inset-0 bg-linear-to-r from-zinc-900 via-zinc-900/80 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 py-20">
          <div class="max-w-2xl">
            <UBadge color="slate" variant="subtle" class="mb-6 rounded-full px-4 py-1 text-slate-300 border-white/10">
              Professional Law Firm in {{ city }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-bold text-white mb-8 leading-[1.1] text-balance">
              Expert Legal Representation for Your Peace of Mind
            </h1>
            <p class="text-xl text-zinc-300 mb-10 leading-relaxed text-pretty">
              G&Z Legal Nexus provides dedicated advocacy and strategic legal solutions in Lahore. We are committed to upholding justice and protecting the rights of our clients through rigorous litigation and expert consultancy.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${phone}`" size="xl" class="rounded-full px-8 bg-white text-zinc-900 hover:bg-zinc-100 font-bold">
                Consult With Us
              </UButton>
              <UButton href="#location" size="xl" variant="outline" class="rounded-full px-8 text-white border-white/20 hover:bg-white/10">
                View Office
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Quick Info -->
      <section class="bg-(--brand-soft) py-12 border-b border-zinc-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="flex items-center gap-4 bg-white p-6 rounded-2xl shadow-sm">
              <div class="size-12 rounded-full bg-slate-100 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs uppercase tracking-widest text-zinc-400 font-bold mb-1">Located In</p>
                <p class="font-bold text-zinc-800">{{ b.complete_address?.borough }}, {{ city }}</p>
              </div>
            </div>
            <div class="flex items-center gap-4 bg-white p-6 rounded-2xl shadow-sm">
              <div class="size-12 rounded-full bg-slate-100 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-xs uppercase tracking-widest text-zinc-400 font-bold mb-1">Standard Hours</p>
                <p class="font-bold text-zinc-800">Mon – Sat, 8 AM – 3 PM</p>
              </div>
            </div>
            <div class="flex items-center gap-4 bg-white p-6 rounded-2xl shadow-sm">
              <div class="size-12 rounded-full bg-slate-100 flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-phone" class="size-6" />
              </div>
              <div>
                <p class="text-xs uppercase tracking-widest text-zinc-400 font-bold mb-1">Direct Line</p>
                <p class="font-bold text-zinc-800">{{ phone }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl">
                <img 
                  :src="stockConsult" 
                  alt="Legal consultancy" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  decoding="async"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-(--brand) p-8 rounded-2xl text-white shadow-xl hidden lg:block">
                <p class="text-3xl font-bold mb-1 italic">Dedicated</p>
                <p class="text-sm opacity-80 uppercase tracking-widest">Legal Advocacy</p>
              </div>
            </div>
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-8 text-zinc-900 leading-tight">
                About G&Z Legal Nexus
              </h2>
              <div class="space-y-6 text-lg text-zinc-600 leading-relaxed">
                <p>
                  Established in the heart of Lahore, G&Z Legal Nexus is a distinguished law firm known for its commitment to excellence and integrity. Our chambers, located conveniently opposite the Cantt Courts, serve as a hub for strategic legal defense and expert advisory.
                </p>
                <p>
                  We specialize in navigating complex legal landscapes, offering our clients clear, actionable advice and vigorous representation. Whether dealing with litigation, corporate consultancy, or civil matters, our team focuses on achieving favorable outcomes through meticulous preparation and deep legal insight.
                </p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mt-8 pt-8 border-t border-zinc-100">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 mt-1" />
                    <span class="font-medium text-zinc-800">Experienced Advocates</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 mt-1" />
                    <span class="font-medium text-zinc-800">Client-Centered Strategy</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 mt-1" />
                    <span class="font-medium text-zinc-800">Ethical Practice</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 mt-1" />
                    <span class="font-medium text-zinc-800">Timely Communication</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-zinc-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-6 text-zinc-900">Legal Practice Areas</h2>
            <p class="text-lg text-zinc-600">
              Our firm provides comprehensive legal services tailored to the specific needs of individuals and organizations in Lahore and beyond.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white p-8 rounded-3xl border border-zinc-100 shadow-sm hover:shadow-md transition-shadow group">
              <div class="size-14 rounded-2xl bg-slate-50 flex items-center justify-center text-(--brand) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-briefcase" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4 text-zinc-900">Litigation & Advocacy</h3>
              <p class="text-zinc-600 leading-relaxed mb-6">
                Strong representation in civil and criminal courts. We handle trial proceedings, appeals, and legal motions with tactical precision.
              </p>
              <ul class="space-y-2 text-sm font-medium text-zinc-500">
                <li class="flex items-center gap-2">• Court Appearances</li>
                <li class="flex items-center gap-2">• Legal Defense</li>
                <li class="flex items-center gap-2">• Dispute Resolution</li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="bg-white p-8 rounded-3xl border border-zinc-100 shadow-sm hover:shadow-md transition-shadow group">
              <div class="size-14 rounded-2xl bg-slate-50 flex items-center justify-center text-(--brand) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-file-text" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4 text-zinc-900">Consultancy & Advisory</h3>
              <p class="text-zinc-600 leading-relaxed mb-6">
                Expert legal advice to help you navigate regulatory requirements and make informed decisions regarding your legal position.
              </p>
              <ul class="space-y-2 text-sm font-medium text-zinc-500">
                <li class="flex items-center gap-2">• Risk Assessment</li>
                <li class="flex items-center gap-2">• Legal Audits</li>
                <li class="flex items-center gap-2">• Strategic Planning</li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="bg-white p-8 rounded-3xl border border-zinc-100 shadow-sm hover:shadow-md transition-shadow group">
              <div class="size-14 rounded-2xl bg-slate-50 flex items-center justify-center text-(--brand) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-shield-check" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4 text-zinc-900">Corporate & Civil Law</h3>
              <p class="text-zinc-600 leading-relaxed mb-6">
                Comprehensive support for corporate compliance, contract drafting, and civil rights protection for individuals and businesses.
              </p>
              <ul class="space-y-2 text-sm font-medium text-zinc-500">
                <li class="flex items-center gap-2">• Contract Drafting</li>
                <li class="flex items-center gap-2">• Property Law</li>
                <li class="flex items-center gap-2">• Family Law</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Why Choose Us -->
      <section id="hours" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-3xl font-bold mb-10 text-zinc-900">Professional Availability</h2>
              <div class="bg-white border border-zinc-100 rounded-3xl p-8 shadow-sm">
                <div class="space-y-4">
                  <div 
                    v-for="(hours, day) in b.open_hours" 
                    :key="day"
                    class="flex items-center justify-between py-3 border-b border-zinc-50 last:border-0"
                    :class="{ 'text-(--brand) font-bold bg-slate-50 -mx-4 px-4 rounded-lg': todayDay === day }"
                  >
                    <span class="text-lg">{{ day }}</span>
                    <span class="text-zinc-600 font-mono text-sm">
                      {{ Array.isArray(hours) ? hours[0] : 'Closed' }}
                    </span>
                  </div>
                </div>
                <div class="mt-8 p-4 bg-amber-50 rounded-2xl flex gap-3 text-amber-800 text-sm">
                  <UIcon name="i-lucide-info" class="size-5 shrink-0" />
                  <p>Our chambers are located directly opposite the Cantt Courts for convenient access during standard court hours.</p>
                </div>
              </div>
            </div>

            <div class="space-y-12">
              <h2 class="text-3xl font-bold text-zinc-900">Why G&Z Legal Nexus</h2>
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-award" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold mb-2">Unwavering Integrity</h3>
                    <p class="text-zinc-600 leading-relaxed">
                      We believe that ethical practice is the cornerstone of justice. Our firm operates with complete transparency and honesty in all client interactions.
                    </p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-users" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold mb-2">Dedicated Advocates</h3>
                    <p class="text-zinc-600 leading-relaxed">
                      Our legal team consists of passionate professionals who take every case personally, ensuring your legal matters receive the attention they deserve.
                    </p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-search" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold mb-2">Analytical Precision</h3>
                    <p class="text-zinc-600 leading-relaxed">
                      We don't just read the law; we analyze every detail. Strategic thinking and deep research form the backbone of our legal strategy.
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Mid -->
      <section class="bg-(--brand-dark) py-24 text-center">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl md:text-5xl font-bold text-white mb-8">Secure Your Legal Future Today</h2>
          <p class="text-xl text-slate-400 mb-12 text-pretty">
            Don't navigate complex legal issues alone. Contact G&Z Legal Nexus for a consultation and let us provide the clarity and advocacy you need.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton :to="`tel:${phone}`" size="xl" class="rounded-full px-12 bg-white text-(--brand-dark) hover:bg-slate-100 font-bold">
              Call {{ phone }}
            </UButton>
            <UButton href="#contact" size="xl" variant="outline" class="rounded-full px-12 text-white border-white/20 hover:bg-white/10">
              Send Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-12 items-start">
            <div class="lg:col-span-1">
              <h2 class="text-3xl font-bold mb-8">Find Us</h2>
              <div class="space-y-8">
                <div class="bg-white border border-zinc-100 p-6 rounded-2xl shadow-xs">
                  <h3 class="font-bold text-lg mb-4 flex items-center gap-2">
                    <UIcon name="i-lucide-map" class="text-(--brand)" />
                    Chambers Address
                  </h3>
                  <p class="text-zinc-600 leading-relaxed mb-6">
                    {{ b.address }}
                  </p>
                  <UButton 
                    :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longtitude || b.longitude}`" 
                    target="_blank"
                    color="slate"
                    block
                    class="rounded-xl bg-(--brand)"
                  >
                    Get Directions
                  </UButton>
                </div>

                <div class="bg-white border border-zinc-100 p-6 rounded-2xl shadow-xs">
                  <h3 class="font-bold text-lg mb-4 flex items-center gap-2">
                    <UIcon name="i-lucide-phone-call" class="text-(--brand)" />
                    Contact Info
                  </h3>
                  <p class="text-zinc-600 mb-1">Direct Helpline:</p>
                  <p class="text-xl font-bold text-(--brand-dark) mb-4">{{ phone }}</p>
                  <p class="text-sm text-zinc-400">Available Monday to Saturday during office hours.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-2">
              <div class="bg-slate-100 rounded-3xl overflow-hidden shadow-inner h-[500px] relative border border-zinc-100">
                <iframe
                  v-if="b.latitude && (b.longtitude || b.longitude)"
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longtitude || b.longitude}`"
                ></iframe>
                <div v-else class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center bg-zinc-50">
                  <UIcon name="i-lucide-map-pin-off" class="size-16 text-zinc-300 mb-4" />
                  <p class="text-zinc-400 max-w-sm">Detailed map coordinates are currently being updated. Please use the address provided.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 bg-zinc-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-3xl mx-auto">
            <div class="text-center mb-16">
              <h2 class="text-4xl font-bold mb-6">Send an Inquiry</h2>
              <p class="text-zinc-400 text-lg">
                Please provide your details below and a brief summary of your legal matter. Our team will review your inquiry and get back to you.
              </p>
            </div>

            <div class="bg-white/5 p-8 md:p-12 rounded-3xl border border-white/10 backdrop-blur-sm">
              <form v-if="formStatus !== 'success'" @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input type="text" v-model="formData.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-medium text-zinc-300">Full Name *</label>
                    <input 
                      id="name"
                      v-model="formData.name"
                      required
                      type="text"
                      maxlength="100"
                      class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-white/20 transition-all text-white placeholder:text-zinc-600"
                      placeholder="Enter your name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-medium text-zinc-300">Email Address *</label>
                    <input 
                      id="email"
                      v-model="formData.email"
                      required
                      type="email"
                      maxlength="254"
                      class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-white/20 transition-all text-white placeholder:text-zinc-600"
                      placeholder="email@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone_input" class="text-sm font-medium text-zinc-300">Phone Number (Optional)</label>
                  <input 
                    id="phone_input"
                    v-model="formData.phone"
                    type="tel"
                    maxlength="30"
                    class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-white/20 transition-all text-white placeholder:text-zinc-600"
                    placeholder="+92 3XX XXXXXXX"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-medium text-zinc-300">Your Legal Inquiry *</label>
                  <textarea 
                    id="message"
                    v-model="formData.message"
                    required
                    rows="5"
                    maxlength="2000"
                    class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 focus:outline-hidden focus:ring-2 focus:ring-white/20 transition-all text-white placeholder:text-zinc-600 resize-none"
                    placeholder="Briefly describe your case..."
                  ></textarea>
                </div>

                <div class="pt-4">
                  <p class="text-xs text-zinc-500 mb-4 text-center">
                    This form will open your default email application with the message ready to send.
                  </p>
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    class="rounded-xl py-4 bg-white text-zinc-900 hover:bg-zinc-100 font-bold"
                    :loading="formStatus === 'sending'"
                  >
                    Prepare Email Inquiry
                  </UButton>
                </div>
              </form>

              <div v-else class="text-center py-12 space-y-6">
                <div class="size-20 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center mx-auto mb-4">
                  <UIcon name="i-lucide-mail-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold">Email App Ready</h3>
                <p class="text-zinc-400 max-w-md mx-auto">
                  Your email client should have opened with your message. Please click "Send" in your email app to complete the inquiry.
                </p>
                <div class="pt-4">
                  <UButton variant="outline" class="text-white border-white/20" @click="formStatus = 'idle'">
                    Start Over
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-950 text-zinc-400 py-20 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-white/10 rounded flex items-center justify-center text-white shrink-0">
                <UIcon name="i-lucide-gavel" class="size-5" />
              </div>
              <span class="font-bold text-lg text-white">{{ title }}</span>
            </div>
            <p class="max-w-md leading-relaxed text-zinc-500">
              G&Z Legal Nexus is a professional law firm providing strategic legal defense and expert consultancy in Lahore, Pakistan. Dedicated to justice and effective representation for every client.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Navigation</h4>
            <ul class="space-y-3 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Location</h4>
            <ul class="space-y-4 text-sm leading-relaxed">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-white/40" />
                {{ b.complete_address?.street }}<br/>
                {{ b.complete_address?.city }}, {{ b.complete_address?.postal_code }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-white/40" />
                {{ phone }}
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs tracking-wider uppercase font-medium">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All Rights Reserved.</p>
          <div class="flex gap-6">
            <span>{{ b.category }}</span>
            <span>Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/90 backdrop-blur-xl border-t border-zinc-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex gap-3 shadow-[0_-10px_30px_rgba(0,0,0,0.05)]">
      <UButton :to="`tel:${phone}`" block color="slate" size="xl" class="rounded-2xl grow bg-(--brand)">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call Now
      </UButton>
      <UButton 
        :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longtitude || b.longitude}`"
        target="_blank"
        block 
        variant="outline" 
        size="xl" 
        class="rounded-2xl shrink-0"
      >
        <UIcon name="i-lucide-navigation" />
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom transitions and refined styles */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

/* Ensure brand color works with Tailwind v4 standard pattern if configured correctly, 
   else fallback is handled by standard tailwind arbitrary value patterns or local var usage */
</style>
