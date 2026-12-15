<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'
import { defineLocalBusiness, defineWebPage, useSchemaOrg } from '#imports'

/**
 * Technical setup & Page Metadata
 */
definePageMeta({
  colorMode: 'light'
})

// Data source from the prompt's provided API
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Helper for cleaning and normalization
const clean = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const b = computed(() => live.value || {
  title: 'G&Z Legal Nexus',
  category: 'Law firm',
  phone: '+92 345 4219927',
  address: 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts, Cantt, Lahore, 54810, Pakistan',
  complete_address: {
    street: 'Chamber 15, Tufail market, Tufail Rd, opposite Cantt courts',
    city: 'Lahore',
    borough: 'Cantt',
    postal_code: '54810',
    country: 'PK'
  },
  open_hours: {
    Monday: ['8 AM–3 PM'],
    Tuesday: ['8 AM–3 PM'],
    Wednesday: ['8 AM–3 PM'],
    Thursday: ['8 AM–3 PM'],
    Friday: ['8 AM–3 PM'],
    Saturday: ['8 AM–3 PM'],
    Sunday: ['Closed']
  },
  latitude: 31.5452682,
  longitude: 74.3798302,
  timezone: 'Asia/Karachi'
})

const businessName = computed(() => clean(b.value?.title) || 'G&Z Legal Nexus')
const category = computed(() => clean(b.value?.category) || 'Law firm')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Lahore')

// SEO
useSeoMeta({
  title: `${businessName.value} | Professional ${category.value} in ${city.value}`,
  description: `G&Z Legal Nexus is a professional law firm located in Cantt, Lahore, opposite Cantt courts. Providing dedicated legal services and advocacy.`,
  ogTitle: `${businessName.value} | Legal Advocacy in ${city.value}`,
  ogDescription: `Dedicated legal representation and consultation at G&Z Legal Nexus, conveniently located near the Cantt courts in Lahore.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// Structured Data
useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.borough,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, ranges]) => ({
      dayOfWeek: day,
      opens: ranges?.[0]?.split('–')?.[0] || '08:00',
      closes: ranges?.[0]?.split('–')?.[1] || '15:00'
    }))
  })
])

/**
 * Logic: Opening Hours & Navigation
 */
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)

onMounted(() => {
  try {
    const today = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: b.value?.timezone || 'Asia/Karachi' 
    }).format(new Date())
    currentDay.value = today
  } catch (e) {
    currentDay.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Location', href: '#location' },
  { name: 'FAQ', href: '#faq' },
  { name: 'Contact', href: '#contact' }
]

/**
 * Logic: Contact Form
 */
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleFormSubmit = () => {
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.value.name || !formData.value.email || !formData.value.message) {
    return
  }

  const recipient = b.value?.emails?.[0] || 'info@gzlegalnexus.com'
  const subject = encodeURIComponent(`Enquiry from ${formData.value.name} - G&Z Legal Nexus Website`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const closeMenu = () => { isMenuOpen.value = false }

// Stock Image Fallbacks (Professional Legal Context)
const heroImg = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1600" // Law library/justice
const aboutImg = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=1000" // Scales
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900"
       style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" 
       class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-blue-900 focus:border-2 focus:border-blue-900 focus:rounded-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex-shrink-0">
          <a href="#" class="text-xl sm:text-2xl font-bold tracking-tight text-blue-900">
            {{ businessName }}
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center space-x-8">
          <a v-for="link in navLinks" 
             :key="link.name" 
             :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-blue-900 transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${b?.phone}`" 
                   color="blue" 
                   variant="solid" 
                   size="md" 
                   class="bg-(--brand) hover:bg-(--brand-dark) px-6 rounded-lg font-semibold">
            Call Office
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="md:hidden">
          <button @click="isMenuOpen = !isMenuOpen" 
                  class="p-2 text-slate-600 hover:text-blue-900 focus:outline-hidden"
                  :aria-expanded="isMenuOpen"
                  aria-controls="mobile-menu"
                  aria-label="Toggle navigation menu">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Nav Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" 
             id="mobile-menu"
             class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 flex flex-col space-y-4">
          <a v-for="link in navLinks" 
             :key="link.name" 
             :href="link.href" 
             @click="closeMenu"
             class="text-lg font-medium text-slate-700 py-2 border-b border-slate-50 last:border-0">
            {{ link.name }}
          </a>
          <div class="pt-4 flex flex-col space-y-3">
            <UButton :to="`tel:${b?.phone}`" 
                     color="blue" 
                     block 
                     size="lg"
                     class="bg-(--brand) hover:bg-(--brand-dark)">
              Call {{ b?.phone }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 min-h-[80dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img :src="heroImg" 
               alt="Legal Chambers in Lahore" 
               class="w-full h-full object-cover opacity-30 grayscale-[20%]"
               loading="eager"
               fetchpriority="high"
               decoding="async">
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60 to-transparent"></div>
        </div>
        
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 sm:py-32 text-center lg:text-left grid lg:grid-cols-2 gap-12 items-center">
          <div class="animate-in fade-in slide-in-from-bottom-8 duration-700">
            <UBadge variant="subtle" color="blue" class="mb-6 px-3 py-1 text-sm font-semibold uppercase tracking-wider bg-blue-900/20 text-blue-200">
              Professional Legal Advocacy
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-white leading-tight text-pretty mb-6">
              {{ businessName }}
            </h1>
            <p class="text-xl sm:text-2xl text-slate-300 mb-10 max-w-2xl mx-auto lg:mx-0 text-pretty font-light leading-relaxed">
              Committed legal representation in Lahore. Strategically located opposite Cantt Courts to provide swift, professional assistance for all your legal matters.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton :to="`tel:${b?.phone}`" 
                       size="xl" 
                       class="bg-(--brand) hover:bg-(--brand-dark) px-8 h-14 rounded-xl text-lg font-bold w-full sm:w-auto shadow-lg shadow-blue-900/20">
                Get Consultation
              </UButton>
              <UButton href="#location" 
                       variant="outline" 
                       size="xl" 
                       class="border-white/20 text-white hover:bg-white/10 px-8 h-14 rounded-xl text-lg font-bold w-full sm:w-auto">
                Visit Chamber
              </UButton>
            </div>
            
            <div class="mt-12 flex flex-wrap justify-center lg:justify-start gap-6 text-slate-400">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-400" />
                <span class="text-sm font-medium">Cantt Lahore</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5 text-blue-400" />
                <span class="text-sm font-medium">Mon - Sat (8 AM - 3 PM)</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 sm:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">Comprehensive Legal Expertise</h2>
            <p class="text-lg text-slate-600">G&Z Legal Nexus provides a wide range of legal services tailored to individuals and businesses. Our proximity to the courts ensures we stay at the heart of the legal process.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-users" class="size-6 text-blue-900" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Civil Litigation</h3>
              <p class="text-slate-600 leading-relaxed">Expert representation in property disputes, contract enforcement, and tort claims. We navigate complex civil procedures to protect your rights.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-shield-check" class="size-6 text-blue-900" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Criminal Defense</h3>
              <p class="text-slate-600 leading-relaxed">Providing robust defense strategies and legal advocacy in criminal matters, ensuring due process and fair representation before the courts.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-home" class="size-6 text-blue-900" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Family Law</h3>
              <p class="text-slate-600 leading-relaxed">Compassionate and confidential handling of matrimonial cases, custody issues, and inheritance matters with a focus on sustainable resolutions.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-briefcase" class="size-6 text-blue-900" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Corporate Services</h3>
              <p class="text-slate-600 leading-relaxed">Advising businesses on regulatory compliance, legal documentation, and commercial disputes within the Lahore business ecosystem.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-file-text" class="size-6 text-blue-900" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Legal Documentation</h3>
              <p class="text-slate-600 leading-relaxed">Drafting, vetting, and notarizing legal deeds, affidavits, and commercial agreements with precision and professional integrity.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow flex flex-col items-center justify-center text-center border-dashed border-blue-200 bg-blue-50/30">
              <h3 class="text-xl font-bold text-slate-900 mb-4">Need Specialized Advice?</h3>
              <p class="text-slate-600 mb-6">Our partners handle diverse legal needs across Pakistan's legal system.</p>
              <UButton :to="`tel:${b?.phone}`" variant="ghost" color="blue" icon="i-lucide-phone" class="font-bold text-blue-900">
                Inquire Now
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 sm:py-32 bg-white scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl relative z-10">
                <img :src="aboutImg" 
                     alt="Professional Legal Environment" 
                     class="w-full h-full object-cover">
              </div>
              <div class="absolute -bottom-10 -right-10 size-64 bg-blue-50 rounded-3xl -z-0 hidden lg:block"></div>
              <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 border-8 border-white/20 size-full rounded-3xl"></div>
            </div>
            
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8 leading-tight">Strategic Legal Representation in the Heart of Lahore</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  G&Z Legal Nexus is established as a reliable legal center in Cantt, Lahore. Our name, "Nexus," reflects our position as a hub where complex legal challenges meet effective strategies and experienced advocacy.
                </p>
                <p>
                  Our office is strategically located in Tufail Market, directly opposite the Cantt Courts. This proximity allows our legal team to remain highly responsive to court proceedings, ensuring that our clients' interests are monitored and represented with the highest degree of diligence.
                </p>
                <p>
                  Whether you are seeking advice for a personal matter or professional representation for a business dispute, we combine thorough legal research with a deep understanding of the local judicial landscape to provide results-oriented counsel.
                </p>
              </div>
              
              <div class="mt-12 grid grid-cols-2 gap-8 border-t border-slate-100 pt-10">
                <div>
                  <div class="text-3xl font-bold text-blue-900 mb-1 leading-none">Chamber 15</div>
                  <div class="text-sm text-slate-500 uppercase tracking-wide font-semibold">Tufail Market Location</div>
                </div>
                <div>
                  <div class="text-3xl font-bold text-blue-900 mb-1 leading-none">8 AM - 3 PM</div>
                  <div class="text-sm text-slate-500 uppercase tracking-wide font-semibold">Dedicated Office Hours</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Today's Highlight (Interactive logic) -->
      <section class="bg-(--brand) py-12 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-8 text-center md:text-left">
          <div class="flex items-center gap-4">
            <div class="size-14 bg-white/10 rounded-full flex items-center justify-center">
              <UIcon name="i-lucide-calendar-days" class="size-7" />
            </div>
            <div>
              <p class="text-blue-100 text-sm font-medium uppercase tracking-wider mb-1">Today's Schedule</p>
              <p class="text-xl font-bold">
                <span v-if="currentDay">
                  {{ currentDay }}: 
                  <span v-if="currentDay === 'Sunday'" class="text-red-300">Office Closed</span>
                  <span v-else>Open 8:00 AM – 3:00 PM</span>
                </span>
                <span v-else>Weekly Service Available</span>
              </p>
            </div>
          </div>
          <UButton :to="`tel:${b?.phone}`" 
                   size="xl" 
                   class="bg-white text-blue-900 hover:bg-blue-50 px-8 h-14 rounded-xl text-lg font-bold">
            Call for Appointment
          </UButton>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 sm:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-start">
            <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100 h-full">
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Chamber</h2>
              
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-blue-50 rounded-xl flex items-center justify-center">
                    <UIcon name="i-lucide-map-pinned" class="size-6 text-blue-900" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Office Address</h4>
                    <p class="text-slate-600 leading-relaxed text-pretty">
                      {{ b?.address }}
                    </p>
                    <p class="text-sm text-blue-900 font-semibold mt-2">Opposite Cantt Courts, Lahore</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-blue-50 rounded-xl flex items-center justify-center">
                    <UIcon name="i-lucide-phone-forwarded" class="size-6 text-blue-900" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Direct Contact</h4>
                    <p class="text-2xl font-bold text-slate-900 mb-1">{{ b?.phone }}</p>
                    <p class="text-sm text-slate-500">Available during office hours (Mon-Sat)</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="shrink-0 size-12 bg-blue-50 rounded-xl flex items-center justify-center">
                    <UIcon name="i-lucide-info" class="size-6 text-blue-900" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Access Information</h4>
                    <p class="text-slate-600">Located in Chamber 15 of Tufail Market. Conveniently accessible for clients attending court dates or seeking immediate legal intervention.</p>
                  </div>
                </div>
              </div>

              <div class="mt-12 flex flex-wrap gap-4">
                <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude}`" 
                         target="_blank" 
                         color="blue" 
                         variant="solid" 
                         size="lg" 
                         icon="i-lucide-navigation"
                         class="bg-(--brand) px-8 rounded-xl font-bold h-14">
                  Get Directions
                </UButton>
                <UButton :to="b?.link" 
                         target="_blank" 
                         variant="outline" 
                         size="lg" 
                         icon="i-lucide-map"
                         class="px-8 rounded-xl font-bold h-14 border-slate-200 text-slate-700 hover:bg-slate-50">
                  Open in Maps
                </UButton>
              </div>
            </div>

            <div class="rounded-3xl overflow-hidden bg-slate-200 h-[400px] lg:h-full min-h-[450px] shadow-sm relative group">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                class="absolute inset-0 w-full h-full grayscale-[20%] group-hover:grayscale-0 transition-all duration-500"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b?.latitude},${b?.longitude}&center=${b?.latitude},${b?.longitude}&zoom=16`"
                style="border:0" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
              <div v-else class="absolute inset-0 flex items-center justify-center p-12 text-center text-slate-500 bg-slate-100">
                <div class="max-w-xs">
                  <UIcon name="i-lucide-map" class="size-12 mb-4 mx-auto opacity-20" />
                  <p>Detailed map view is available at our Tufail Market chamber.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 sm:py-32 bg-white scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-600">Common information for our prospective clients.</p>
          </div>
          
          <div class="space-y-4">
            <UAccordion 
              color="blue" 
              variant="soft" 
              size="lg"
              :items="[
                { label: 'What are your working hours?', content: 'G&Z Legal Nexus is open from 8:00 AM to 3:00 PM, Monday through Saturday. We are closed on Sundays.' },
                { label: 'Where exactly is Chamber 15 located?', content: 'Our office is located in Chamber 15, Tufail Market, Tufail Road. We are directly across from the Cantt Courts in Lahore.' },
                { label: 'Do I need an appointment for a consultation?', content: 'While we welcome inquiries, we recommend scheduling an appointment by phone at ' + b?.phone + ' to ensure a dedicated legal professional is available to discuss your case.' },
                { label: 'Which courts are you most closely located to?', content: 'Our location is optimized for access to the Cantt Courts in Lahore, though we provide legal services and representation in various jurisdictions throughout the city.' },
                { label: 'What fields of law do you specialize in?', content: 'We handle a broad spectrum of legal matters including Civil Litigation, Criminal Defense, Family Law, and Corporate legal services.' }
              ]"
              class="border-slate-100 rounded-xl overflow-hidden"
            />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 sm:py-32 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div>
              <h2 class="text-4xl font-bold mb-8">Discuss Your Case With Us</h2>
              <p class="text-xl text-slate-300 mb-10 leading-relaxed">
                Professional legal advice starts with a conversation. Reach out to our chamber today to arrange a consultation regarding your legal needs.
              </p>
              
              <div class="space-y-6">
                <div class="flex items-center gap-6 p-6 rounded-2xl bg-white/5 border border-white/10">
                  <div class="shrink-0 size-12 bg-blue-500/20 rounded-xl flex items-center justify-center text-blue-400">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400 uppercase tracking-widest font-bold">Call the Office</p>
                    <p class="text-xl font-bold">{{ b?.phone }}</p>
                  </div>
                </div>

                <div class="flex items-center gap-6 p-6 rounded-2xl bg-white/5 border border-white/10">
                  <div class="shrink-0 size-12 bg-blue-500/20 rounded-xl flex items-center justify-center text-blue-400">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-400 uppercase tracking-widest font-bold">Email Inquiry</p>
                    <p class="text-xl font-bold">{{ b?.emails?.[0] || 'info@gzlegalnexus.com' }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 sm:p-10 text-slate-900 shadow-2xl">
              <div v-if="formStatus === 'success'" class="py-12 text-center animate-in fade-in zoom-in">
                <div class="size-20 bg-green-50 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-12" />
                </div>
                <h3 class="text-2xl font-bold mb-4">Request Initiated</h3>
                <p class="text-slate-600 mb-8">Your email application should have opened with your message. Please send it to complete your inquiry.</p>
                <UButton @click="formStatus = 'idle'" variant="soft" color="slate">Go Back</UButton>
              </div>

              <form v-else @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="formData.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" 
                           v-model="formData.name" 
                           required 
                           type="text" 
                           maxlength="100"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-900/10 focus:border-blue-900 outline-hidden transition-all"
                           placeholder="Enter your name">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" 
                           v-model="formData.email" 
                           required 
                           type="email" 
                           maxlength="254"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-900/10 focus:border-blue-900 outline-hidden transition-all"
                           placeholder="your@email.com">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" 
                         v-model="formData.phone" 
                         type="tel" 
                         maxlength="30"
                         class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-900/10 focus:border-blue-900 outline-hidden transition-all"
                         placeholder="+92 XXX XXXXXXX">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Legal Inquiry *</label>
                  <textarea id="message" 
                            v-model="formData.message" 
                            required 
                            rows="5" 
                            maxlength="2000"
                            class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-900/10 focus:border-blue-900 outline-hidden transition-all resize-none"
                            placeholder="Briefly describe your legal matter..."></textarea>
                </div>

                <div class="pt-2">
                  <button type="submit" 
                          :disabled="formStatus === 'sending'"
                          class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 px-8 rounded-xl shadow-lg shadow-blue-900/20 transition-all disabled:opacity-50">
                    Prepare Email Inquiry
                  </button>
                  <p class="mt-4 text-xs text-slate-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 py-16 border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <h3 class="text-2xl font-bold text-blue-900 mb-6">{{ businessName }}</h3>
            <p class="text-slate-600 max-w-md leading-relaxed mb-8">
              A premier law firm located in the legal heart of Lahore. Strategically positioned opposite the Cantt Courts to offer accessible, timely, and professional legal advocacy across various legal disciplines.
            </p>
            <div class="flex gap-4">
              <UButton :to="b?.link" target="_blank" icon="i-lucide-map" variant="ghost" color="blue" />
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" variant="ghost" color="blue" />
            </div>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-sm">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="text-slate-600 hover:text-blue-900 transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-sm">Chamber 15</h4>
            <p class="text-slate-600 text-sm leading-relaxed mb-4">
              {{ b?.address }}
            </p>
            <p class="text-slate-900 font-bold">{{ b?.phone }}</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span class="flex items-center gap-1">
              <UIcon name="i-lucide-globe" class="size-4" />
              Lahore, Pakistan
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40">
      <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 p-2 flex gap-2">
        <UButton :to="`tel:${b?.phone}`" 
                 block 
                 size="lg" 
                 class="flex-1 bg-(--brand) py-4 rounded-xl font-bold"
                 icon="i-lucide-phone">
          Call Now
        </UButton>
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude}`" 
                 target="_blank"
                 variant="soft" 
                 color="blue" 
                 class="flex-1 py-4 rounded-xl font-bold"
                 icon="i-lucide-navigation">
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and refinements */
.animate-in {
  animation-duration: 0.8s;
  animation-fill-mode: both;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slide-in-from-bottom-8 {
  from { transform: translateY(2rem); }
  to { transform: translateY(0); }
}

@keyframes zoom-in {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}

.fade-in { animation-name: fade-in; }
.slide-in-from-bottom-8 { animation-name: slide-in-from-bottom-8; }
.zoom-in { animation-name: zoom-in; }

@media (prefers-reduced-motion: reduce) {
  .animate-in {
    animation: none !important;
  }
}

/* Ensure no horizontal overflow at small screen widths */
html, body {
  overflow-x: hidden;
  width: 100%;
}
</style>
