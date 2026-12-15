<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'G&Z Legal Nexus',
  category: 'Law firm',
  categories: ['Law firm'],
  address: 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan',
  phone: '+92 345 4219927',
  latitude: 31.5452682,
  longitude: 74.3798302,
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Cantt',
    street: 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts',
    city: 'Lahore',
    postal_code: '54810',
    country: 'PK'
  },
  open_hours: {
    Monday: ['8 AM–3 PM'],
    Tuesday: ['8 AM–3 PM'],
    Wednesday: ['8 AM–3 PM'],
    Thursday: ['8 AM–3 PM'],
    Friday: ['8 AM–3 PM'],
    Saturday: ['8 AM–3 PM'],
    Sunday: ['Closed']
  },
  user_reviews: []
})

useSeoMeta({
  title: 'G&Z Legal Nexus | Law firm in Lahore',
  description: 'Professional legal counsel and representation services located opposite Cantt courts in Lahore, Pakistan. Expert guidance for civil, corporate, and specialized legal matters.',
  ogTitle: 'G&Z Legal Nexus | Law firm in Lahore',
  ogDescription: 'Professional legal counsel and representation services located opposite Cantt courts in Lahore, Pakistan.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'G&Z Legal Nexus | Law firm in Lahore',
  twitterDescription: 'Professional legal counsel and representation services located opposite Cantt courts in Lahore, Pakistan.'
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
  defineWebPage({
    name: 'G&Z Legal Nexus - Professional Law Firm in Lahore'
  }),
  defineWebSite({
    name: 'G&Z Legal Nexus'
  }),
  defineLocalBusiness({
    name: 'G&Z Legal Nexus',
    image: '',
    telephone: '+92 345 4219927',
    address: {
      '@type': 'PostalAddress',
      streetAddress: 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts',
      addressLocality: 'Lahore',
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
    ]
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()] || ''
  }
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  
  if (formWebsite.value) {
    formStatus.value = 'success'
    return
  }

  const cleanName = formName.value.trim()
  const cleanEmail = formEmail.value.trim()
  const cleanPhone = formPhone.value.trim()
  const cleanMsg = formMessage.value.trim()

  if (!cleanName) {
    formError.value = 'Please enter your full name.'
    return
  }
  if (!cleanEmail || !cleanEmail.includes('@') || !cleanEmail.includes('.')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!cleanMsg) {
    formError.value = 'Please provide details regarding your legal enquiry.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'contact@gzlegalnexus.example'
  const subject = encodeURIComponent(`Legal Enquiry from ${cleanName} via Website`)
  const body = encodeURIComponent(
    `Name: ${cleanName}\nEmail: ${cleanEmail}\nPhone: ${cleanPhone || 'Not provided'}\n\nEnquiry Details:\n${cleanMsg}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formError.value = 'Unable to launch your email client automatically. Please contact us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-amber-900/20 selection:text-amber-950 [--brand:#1e293b] [--brand-dark:#0f172a] [--brand-soft:#f1f5f9] [--brand-ink:#0f172a]">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-slate-900 focus:shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-(--brand-dark) transition-colors">
            G&Z
          </div>
          <div>
            <span class="font-serif font-bold text-lg text-slate-900 tracking-tight block leading-tight">
              {{ b?.title || 'G&Z Legal Nexus' }}
            </span>
            <span class="text-xs text-slate-500 font-medium uppercase tracking-wider block">
              {{ b?.category || 'Law Firm' }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-slate-900 transition-colors">About</a>
          <a href="#services" class="hover:text-slate-900 transition-colors">Practice Areas</a>
          <a href="#highlights" class="hover:text-slate-900 transition-colors">Firm Profile</a>
          <a href="#hours" class="hover:text-slate-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-slate-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-slate-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`"
            class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-slate-900 px-4 py-2 rounded-lg border border-slate-200 hover:border-slate-300 transition-all"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-slate-500" />
            <span>{{ b.phone }}</span>
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center gap-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-lg shadow-xs transition-all"
          >
            <span>Schedule Consultation</span>
            <UIcon name="i-lucide-arrow-right" class="size-4" />
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
        >
          Practice Areas
        </a>
        <a 
          href="#highlights" 
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
        >
          Firm Profile
        </a>
        <a 
          href="#hours" 
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
        >
          Hours
        </a>
        <a 
          href="#location" 
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
        >
          Location
        </a>
        <a 
          href="#faq" 
          @click="mobileMenuOpen = false"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
        >
          FAQ
        </a>
        <div class="pt-4 border-t border-slate-200 flex flex-col gap-3">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`"
            class="flex items-center justify-center gap-2 w-full py-2.5 rounded-lg border border-slate-300 text-slate-800 font-semibold text-sm"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ b.phone }}</span>
          </a>
          <a 
            href="#contact" 
            @click="mobileMenuOpen = false"
            class="flex items-center justify-center gap-2 w-full py-2.5 rounded-lg bg-(--brand) text-white font-semibold text-sm shadow-xs"
          >
            <span>Schedule Consultation</span>
            <UIcon name="i-lucide-arrow-right" class="size-4" />
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-100 text-slate-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-scale" class="size-3.5 text-slate-600" />
                <span>{{ b?.complete_address?.city || 'Lahore' }} Legal Representation</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 leading-[1.15]">
                Diligent Counsel & Strategic Advocacy in Lahore
              </h1>

              <p class="text-lg text-slate-600 leading-relaxed max-w-2xl font-normal">
                Conveniently situated opposite the Cantt courts in Lahore, <strong class="font-semibold text-slate-900">G&Z Legal Nexus</strong> delivers professional legal guidance, representation, and counsel with rigorous attention to detail and unwavering professional ethics.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-sm transition-all"
                >
                  <span>Request Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a 
                  v-if="b?.phone" 
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl border border-slate-300 hover:border-slate-400 bg-white text-slate-700 font-semibold text-base transition-all"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 text-slate-500" />
                  <span>Call Chambers</span>
                </a>
              </div>

              <div class="pt-6 border-t border-slate-100 grid grid-cols-2 sm:grid-cols-3 gap-6 text-sm text-slate-600">
                <div class="flex items-center gap-3">
                  <div class="size-9 rounded-lg bg-slate-100 flex items-center justify-center text-slate-700 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <span class="block font-semibold text-slate-900">Location</span>
                    <span class="text-xs text-slate-500">Cantt Courts, Lahore</span>
                  </div>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-9 rounded-lg bg-slate-100 flex items-center justify-center text-slate-700 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-4" />
                  </div>
                  <div>
                    <span class="block font-semibold text-slate-900">Hours</span>
                    <span class="text-xs text-slate-500">Mon–Sat, 8 AM–3 PM</span>
                  </div>
                </div>
                <div class="flex items-center gap-3 col-span-2 sm:col-span-1">
                  <div class="size-9 rounded-lg bg-slate-100 flex items-center justify-center text-slate-700 shrink-0">
                    <UIcon name="i-lucide-shield-check" class="size-4" />
                  </div>
                  <div>
                    <span class="block font-semibold text-slate-900">Standard</span>
                    <span class="text-xs text-slate-500">Professional Ethics</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative bg-slate-900 rounded-2xl p-8 text-white shadow-xl overflow-hidden">
                <div class="absolute -right-12 -bottom-12 w-64 h-64 bg-slate-800 rounded-full blur-3xl opacity-50 pointer-events-none"></div>
                
                <div class="relative z-10 space-y-6">
                  <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-white/10 text-slate-200 text-xs font-medium tracking-wide">
                    <UIcon name="i-lucide-building-2" class="size-3.5 text-slate-300" />
                    <span>Chamber Overview</span>
                  </div>

                  <h2 class="font-serif text-2xl font-semibold tracking-tight text-white">
                    Committed to Professional Legal Excellence
                  </h2>

                  <p class="text-slate-300 text-sm leading-relaxed">
                    Operating from Chamber 15 in Tufail Market, our practice focuses on providing structured legal advice, comprehensive document drafting, dispute analysis, and attentive client representation across varied legal domains.
                  </p>

                  <div class="space-y-3 pt-2">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="size-5 text-slate-400 shrink-0 mt-0.5" />
                      <span class="text-sm text-slate-200">Direct consultations at Chamber 15, Tufail Road</span>
                    </div>
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="size-5 text-slate-400 shrink-0 mt-0.5" />
                      <span class="text-sm text-slate-200">Conveniently situated opposite Cantt Courts</span>
                    </div>
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="size-5 text-slate-400 shrink-0 mt-0.5" />
                      <span class="text-sm text-slate-200">Structured weekday and Saturday availability</span>
                    </div>
                  </div>

                  <div class="pt-4 border-t border-slate-800">
                    <a 
                      href="#contact" 
                      class="flex items-center justify-between w-full px-4 py-3 rounded-xl bg-white text-slate-900 hover:bg-slate-100 font-semibold text-sm transition-colors"
                    >
                      <span>Inquire About Representation</span>
                      <UIcon name="i-lucide-arrow-right" class="size-4" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights / Facts Bar -->
      <section id="highlights" class="py-12 bg-slate-100 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs">
              <div class="size-10 mx-auto mb-3 rounded-full bg-slate-100 flex items-center justify-center text-slate-800">
                <UIcon name="i-lucide-landmark" class="size-5" />
              </div>
              <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">Primary Category</span>
              <span class="font-serif text-lg font-bold text-slate-900">{{ b?.category || 'Law Firm' }}</span>
            </div>

            <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs">
              <div class="size-10 mx-auto mb-3 rounded-full bg-slate-100 flex items-center justify-center text-slate-800">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">District / Borough</span>
              <span class="font-serif text-lg font-bold text-slate-900">{{ b?.complete_address?.borough || 'Cantt, Lahore' }}</span>
            </div>

            <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs">
              <div class="size-10 mx-auto mb-3 rounded-full bg-slate-100 flex items-center justify-center text-slate-800">
                <UIcon name="i-lucide-calendar-days" class="size-5" />
              </div>
              <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">Operating Days</span>
              <span class="font-serif text-lg font-bold text-slate-900">Monday – Saturday</span>
            </div>

            <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs">
              <div class="size-10 mx-auto mb-3 rounded-full bg-slate-100 flex items-center justify-center text-slate-800">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">Daily Schedule</span>
              <span class="font-serif text-lg font-bold text-slate-900">8:00 AM – 3:00 PM</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">About the Practice</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Professional Legal Counsel Grounded in Experience & Integrity
            </h2>
            <div class="w-16 h-1 bg-slate-300 mx-auto rounded-full"></div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
            <div class="space-y-6 text-slate-600 leading-relaxed">
              <p class="text-lg">
                <strong class="font-semibold text-slate-900">G&Z Legal Nexus</strong> operates as an established law firm in Lahore, providing comprehensive legal services, consultation, and litigation support. Situated strategically at Chamber 15 in Tufail Market on Tufail Road, the chambers are located directly opposite the Cantt Courts, ensuring seamless proximity for court-related affairs and client consultations.
              </p>
              <p>
                Our practice is dedicated to upholding the highest standards of professional conduct and advocacy. Whether addressing complex civil matters, corporate advisory needs, documentation review, or dispute resolution, we approach every instruction with meticulous preparation and a commitment to protecting our clients' legal interests.
              </p>
              <p>
                We welcome clients seeking trustworthy legal counsel during our standard operating hours from Monday through Saturday, 8:00 AM to 3:00 PM.
              </p>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6">
              <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-200 pb-4">
                Core Practice Commitments
              </h3>

              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-lg bg-slate-200 flex items-center justify-center text-slate-800 shrink-0 font-bold text-sm">
                    01
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900 text-base">Thorough Case Evaluation</h4>
                    <p class="text-sm text-slate-600 mt-1">Careful analysis of facts, documentation, and applicable statutes prior to counsel.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-lg bg-slate-200 flex items-center justify-center text-slate-800 shrink-0 font-bold text-sm">
                    02
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900 text-base">Strategic Representation</h4>
                    <p class="text-sm text-slate-600 mt-1">Diligent advocacy across judicial forums and administrative proceedings.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-8 rounded-lg bg-slate-200 flex items-center justify-center text-slate-800 shrink-0 font-bold text-sm">
                    03
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900 text-base">Client-Focused Guidance</h4>
                    <p class="text-sm text-slate-600 mt-1">Clear, realistic legal advice enabling informed decisions at every stage.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Practice Areas Section -->
      <section id="services" class="py-20 md:py-28 bg-slate-100 border-t border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">Legal Practice Scope</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Professional Services & Legal Categories
            </h2>
            <p class="text-slate-600 text-base">
              Comprehensive legal support tailored to individual, commercial, and institutional requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-slate-100 flex items-center justify-center text-slate-800">
                  <UIcon name="i-lucide-scales" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900">Civil & Dispute Resolution</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional representation and advisory services for civil disputes, contractual disagreements, property matters, and negotiation proceedings.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-900 hover:text-slate-600 transition-colors">
                  <span>Inquire on civil matters</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-slate-100 flex items-center justify-center text-slate-800">
                  <UIcon name="i-lucide-briefcase" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900">Corporate & Business Counsel</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Strategic guidance for businesses, startups, and commercial entities regarding regulatory compliance, drafting agreements, and corporate governance.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-900 hover:text-slate-600 transition-colors">
                  <span>Inquire on corporate advisory</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-slate-100 flex items-center justify-center text-slate-800">
                  <UIcon name="i-lucide-file-text" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900">Documentation & Legal Drafting</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Precise drafting, review, and verification of legal instruments, contracts, affidavits, power of attorney, and formal legal notices.
                </p>
              </div>
              <div class="pt-4 border-t border-slate-100">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-900 hover:text-slate-600 transition-colors">
                  <span>Inquire on drafting services</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">Why Choose Our Chambers</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Principles of Our Legal Practice
            </h2>
            <div class="w-16 h-1 bg-slate-300 mx-auto rounded-full"></div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="space-y-4 p-6 rounded-xl bg-slate-50 border border-slate-200">
              <div class="size-10 rounded-lg bg-slate-200 flex items-center justify-center text-slate-800">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Prime Location</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Situated at Chamber 15, Tufail Market on Tufail Road, directly opposite the Cantt Courts in Lahore, offering immediate accessibility for court appearances and consultations.
              </p>
            </div>

            <div class="space-y-4 p-6 rounded-xl bg-slate-50 border border-slate-200">
              <div class="size-10 rounded-lg bg-slate-200 flex items-center justify-center text-slate-800">
                <UIcon name="i-lucide-user-check" class="size-5" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Dedicated Attention</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Every client instruction receives individual scrutiny, ensuring your case strategy is meticulously evaluated and aligned with your legal objectives.
              </p>
            </div>

            <div class="space-y-4 p-6 rounded-xl bg-slate-50 border border-slate-200">
              <div class="size-10 rounded-lg bg-slate-200 flex items-center justify-center text-slate-800">
                <UIcon name="i-lucide-shield" class="size-5" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Professional Integrity</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Strict adherence to professional ethics, confidentiality, and transparent communication throughout every stage of legal representation.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight">
            Need Professional Legal Guidance in Lahore?
          </h2>
          <p class="text-slate-300 max-w-2xl mx-auto text-base">
            Visit our chambers opposite the Cantt Courts or schedule a consultation with our legal team today.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-4">
            <a 
              href="#contact" 
              class="px-8 py-3.5 rounded-xl bg-white text-slate-900 hover:bg-slate-100 font-semibold text-base shadow-sm transition-all"
            >
              Schedule Consultation
            </a>
            <a 
              v-if="b?.phone" 
              :href="`tel:${b.phone}`" 
              class="px-8 py-3.5 rounded-xl border border-white/30 hover:border-white text-white font-semibold text-base transition-all"
            >
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-slate-100 border-b border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">Chambers Schedule</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Opening Hours & Availability
            </h2>
            <p class="text-slate-600 text-base">
              Visit or contact our chambers during official operating hours. Today is <strong class="text-slate-900">{{ todayDayName || 'today' }}</strong>.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
            <div class="p-6 bg-slate-900 text-white flex items-center justify-between">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-slate-300" />
                <span class="font-serif font-semibold text-lg">Weekly Schedule</span>
              </div>
              <span class="text-xs uppercase tracking-wider bg-white/10 px-3 py-1 rounded-md text-slate-200">
                Timezone: {{ b?.timezone || 'Asia/Karachi' }}
              </span>
            </div>

            <div class="divide-y divide-slate-100">
              <div 
                v-for="(times, day) in (b?.open_hours || {})" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 transition-colors"
                :class="{ 'bg-slate-50 font-semibold text-slate-900': day === todayDayName, 'text-slate-600': day !== todayDayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="w-28">{{ day }}</span>
                  <span v-if="day === todayDayName" class="text-xs px-2 py-0.5 rounded bg-slate-200 text-slate-800 font-medium">Today</span>
                </div>
                <div>
                  <span v-if="Array.isArray(times) && times.length > 0">
                    {{ times.join(', ') }}
                  </span>
                  <span v-else class="text-slate-400">Closed</span>
                </div>
              </div>
            </div>

            <div class="p-6 bg-slate-50 border-t border-slate-200 text-xs text-slate-500 text-center">
              Chamber consultations are recommended by appointment during operating hours.
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">Visit Our Chambers</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Location & Directions
            </h2>
            <p class="text-slate-600 text-base">
              Conveniently located in Cantt, Lahore, directly opposite the Cantt Courts.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6">
                <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-200 pb-4">
                  Chamber Address
                </h3>

                <div class="space-y-4 text-slate-600">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-white border border-slate-200 flex items-center justify-center text-slate-800 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Address</span>
                      <span class="text-sm mt-0.5 block leading-relaxed">{{ b?.address || 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan' }}</span>
                    </div>
                  </div>

                  <div v-if="b?.phone" class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-white border border-slate-200 flex items-center justify-center text-slate-800 shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Phone</span>
                      <a :href="`tel:${b.phone}`" class="text-sm text-slate-600 hover:text-slate-900 mt-0.5 block font-medium">
                        {{ b.phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-white border border-slate-200 flex items-center justify-center text-slate-800 shrink-0">
                      <UIcon name="i-lucide-navigation" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Landmark</span>
                      <span class="text-sm text-slate-600 mt-0.5 block">Opposite Cantt Courts, Tufail Road, Lahore</span>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-200">
                  <a 
                    v-if="b?.link" 
                    :href="b.link" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs hover:bg-(--brand-dark) transition-colors"
                  >
                    <span>Open in Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md h-[450px] bg-slate-100 relative">
                <iframe 
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=16&output=embed`"
                  title="G&Z Legal Nexus Location Map"
                ></iframe>
                <div v-else class="flex items-center justify-center h-full text-slate-500">
                  Location map coordinates currently unavailable.
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-slate-100 border-t border-b border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">Frequently Asked Questions</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Common Enquiries
            </h2>
            <p class="text-slate-600 text-base">
              Clear answers regarding consultations, location, and chamber availability.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-white rounded-xl border border-slate-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-slate-900">
                <span>Where are your chambers located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                Our chambers are located at Chamber 15, Tufail Market, Tufail Road, directly opposite the Cantt Courts in Lahore, postal code 54810.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-slate-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-slate-900">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                We are open from Monday through Saturday between 8:00 AM and 3:00 PM. Our chambers are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-slate-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-slate-900">
                <span>How can I schedule a legal consultation?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                You can reach us directly via telephone at {{ b?.phone || '+92 345 4219927' }} or by submitting an enquiry through our contact form below to coordinate your visit to Chamber 15.
              </p>
            </details>

            <details class="group bg-white rounded-xl border border-slate-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-slate-900">
                <span>What legal categories do you cover?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                We provide general law firm services, including civil dispute representation, corporate legal advisory, and formal legal document drafting.
              </p>
            </details>

          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-20 md:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">Get in Touch</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Schedule Your Consultation
            </h2>
            <p class="text-slate-600 text-base">
              Contact our chambers directly by phone or send us an enquiry via email.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6">
                <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-200 pb-4">
                  Contact Information
                </h3>

                <div class="space-y-6 text-slate-600">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-white border border-slate-200 flex items-center justify-center text-slate-800 shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Telephone</span>
                      <a :href="`tel:${b?.phone}`" class="text-sm text-slate-600 hover:text-slate-900 mt-0.5 block font-medium">
                        {{ b?.phone || '+92 345 4219927' }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-white border border-slate-200 flex items-center justify-center text-slate-800 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Chambers</span>
                      <span class="text-sm text-slate-600 mt-0.5 block leading-relaxed">
                        {{ b?.address || 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore' }}
                      </span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-white border border-slate-200 flex items-center justify-center text-slate-800 shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-slate-900">Hours</span>
                      <span class="text-sm text-slate-600 mt-0.5 block">Monday – Saturday: 8:00 AM – 3:00 PM</span>
                    </div>
                  </div>
                </div>

                <div class="pt-6 border-t border-slate-200 bg-amber-50/50 p-4 rounded-xl border border-amber-200/50 text-xs text-amber-900 leading-relaxed">
                  <strong class="font-semibold block mb-1">Professional Notice</strong>
                  Initial enquiries are confidential. Please provide a concise summary of your legal matter to assist us during your consultation.
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-slate-50 p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-xs">
                <h3 class="font-serif text-2xl font-bold text-slate-900 mb-2">
                  Send an Enquiry
                </h3>
                <p class="text-slate-600 text-sm mb-8">
                  Fill out the form below to prepare your message. This action will open your email application with your enquiry ready to send.
                </p>

                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div v-if="formError" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" role="alert">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm" aria-live="polite">
                    Your email application should have launched with your enquiry. If it did not open automatically, please contact us directly by phone at {{ b?.phone }}.
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-800">
                        Full Name <span class="text-red-600">*</span>
                      </label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="formName" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Enter your full name" 
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-800">
                        Email Address <span class="text-red-600">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="name@example.com" 
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-800">
                      Phone Number (Optional)
                    </label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formPhone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000" 
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-800">
                      Enquiry Details <span class="text-red-600">*</span>
                    </label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Please summarize your legal enquiry or consultation request..." 
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                    ></textarea>
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-sm transition-all flex items-center justify-center gap-2 min-h-[44px]"
                    >
                      <span>Prepare & Send Enquiry</span>
                      <UIcon name="i-lucide-send" class="size-4" />
                    </button>
                    <p class="text-xs text-slate-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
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
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-white text-slate-900 flex items-center justify-center font-serif font-bold text-lg">
                G&Z
              </div>
              <span class="font-serif font-bold text-lg text-white tracking-tight">
                {{ b?.title || 'G&Z Legal Nexus' }}
              </span>
            </div>
            <p class="text-sm text-slate-400 max-w-md leading-relaxed">
              Professional legal counsel, representation, and advisory services located at Chamber 15, Tufail Market, Tufail Road, opposite the Cantt Courts in Lahore, Pakistan.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="font-serif font-bold text-white text-sm uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-serif font-bold text-white text-sm uppercase tracking-wider">Chambers Contact</h3>
            <ul class="space-y-2 text-sm text-slate-400">
              <li v-if="b?.phone">Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></li>
              <li>Cantt Courts, Lahore</li>
              <li>Mon–Sat: 8 AM–3 PM</li>
            </ul>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} G&Z Legal Nexus. All rights reserved.</p>
          <p>Chamber 15, Tufail Market, Tufail Rd, Cantt, Lahore, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 flex items-center gap-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl border border-slate-300 text-slate-900 font-semibold text-sm bg-white"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-slate-600" />
        <span>Call Chambers</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs"
      >
        <span>Consultation</span>
        <UIcon name="i-lucide-arrow-right" class="size-4" />
      </a>
    </div>

  </div>
</template>
