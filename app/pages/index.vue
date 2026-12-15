<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { definePageMeta, useFetch, useHead, useSeoMeta, useSchemaOrg, defineLocalBusiness, defineWebPage, defineWebSite, defineOgImage } from '#imports'

/**
 * PAGE CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source
const b = computed(() => live.value || {})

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

// Business Identity
const businessName = computed(() => cleanString(b.value?.title) || 'G&Z Legal Nexus')
const category = computed(() => cleanString(b.value?.category) || 'Law Firm')
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  return emails.length > 0 ? cleanString(emails[0]) : ''
})

// Address Processing
const addressObj = computed(() => b.value?.complete_address || {})
const street = computed(() => cleanString(addressObj.value?.street))
const city = computed(() => cleanString(addressObj.value?.city) || 'Lahore')
const postalCode = computed(() => cleanString(addressObj.value?.postal_code))
const countryCode = computed(() => cleanString(addressObj.value?.country) || 'PK')
const fullAddress = computed(() => cleanString(b.value?.address))

// Location / Maps
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapsUrl = computed(() => {
  if (lat.value && lng.value) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  if (fullAddress.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
  }
  return cleanString(b.value?.link)
})

// Timezone & Hours
const timezone = computed(() => cleanString(b.value?.timezone) || 'Asia/Karachi')
const openHours = computed(() => b.value?.open_hours || null)
const todayDay = ref<string | null>(null)

onMounted(() => {
  try {
    const now = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: timezone.value })
    todayDay.value = formatter.format(now)
  } catch (e) {
    todayDay.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

/**
 * ASSETS & VISUALS
 */
const brandColors = {
  primary: '#0F172A', // Deep Navy
  dark: '#020617',
  soft: '#F1F5F9',
  ink: '#1E293B',
  accent: '#B45309' // Legal Gold/Amber
}

// Images
const actualImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  return [...new Set(imgs)].filter(url => url.startsWith('http'))
})

const heroImage = computed(() => {
  if (actualImages.value.length > 0) return actualImages.value[0]
  // Professional Stock Fallback (Legal/Courtroom)
  return 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1400&auto=format&fit=crop'
})

const aboutImage = computed(() => {
  if (actualImages.value.length > 1) return actualImages.value[1]
  return 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=1200&auto=format&fit=crop'
})

/**
 * SEO & META
 */
const seoTitle = computed(() => `${businessName.value} | Professional Legal Counsel in ${city.value}`)
const seoDescription = computed(() => {
  const loc = street.value ? `at ${street.value}` : `in ${city.value}`
  return `Expert legal representation and advocacy by ${businessName.value} ${loc}. Specialized law firm dedicated to client success and professional integrity near Cantt Courts.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: street.value,
      addressLocality: city.value,
      postalCode: postalCode.value,
      addressCountry: countryCode.value,
    },
    geo: (lat.value && lng.value) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    telephone: phone.value,
    image: heroImage.value,
    openingHoursSpecification: openHours.value ? Object.entries(openHours.value).map(([day, ranges]) => ({
      dayOfWeek: day,
      opens: safeArray<string>(ranges)[0]?.split('–')[0]?.trim() || '08:00',
      closes: safeArray<string>(ranges)[0]?.split('–')[1]?.trim() || '15:00',
    })) : []
  })
])

/**
 * STATE & ACTIONS
 */
const isMobileMenuOpen = ref(false)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!contactForm.value.name.trim() || !contactForm.value.email.trim() || !contactForm.value.message.trim()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto
  const subject = encodeURIComponent(`Legal Inquiry from ${contactForm.value.name}`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone}\n\n` +
    `Message:\n${contactForm.value.message}`
  )
  
  const recipient = email.value || 'legal@example.com' // Fallback if no email in data
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  // Simulate process
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

/**
 * EDITORIAL CONTENT
 */
const services = [
  {
    title: 'Legal Representation',
    desc: 'Expert advocacy and defense within the Lahore Cantt Court system and beyond.',
    icon: 'i-lucide-gavel'
  },
  {
    title: 'Strategic Counsel',
    desc: 'Comprehensive legal advice tailored to protect your interests and provide clarity.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Dispute Resolution',
    desc: 'Professional mediation and negotiation to resolve complex legal matters efficiently.',
    icon: 'i-lucide-handshake'
  }
]

const faqs = computed(() => {
  const items = [
    {
      label: 'Where is your firm located?',
      content: `${businessName.value} is located at Chamber 15, Tufail Market, Tufail Road, strategically positioned opposite the Cantt Courts in Lahore.`
    },
    {
      label: 'What are your consultation hours?',
      content: `Our firm is open from 8:00 AM to 3:00 PM, Monday through Saturday. We are closed on Sundays.`
    },
    {
      label: 'How can I schedule an appointment?',
      content: `You can reach us directly via phone at ${phone.value || 'our listed number'} or use the contact options on this page to initiate an inquiry.`
    }
  ]
  return items
})
</script>

<template>
  <div 
    class="min-h-dvh font-sans text-slate-900 selection:bg-amber-100 selection:text-amber-900"
    :style="{
      '--brand': brandColors.primary,
      '--brand-dark': brandColors.dark,
      '--brand-soft': brandColors.soft,
      '--brand-ink': brandColors.ink,
      '--brand-accent': brandColors.accent
    }"
  >
    <!-- Accessibility Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded flex items-center justify-center shrink-0">
            <span class="text-white font-serif text-xl font-bold">GZ</span>
          </div>
          <span class="text-xl font-serif font-bold tracking-tight text-slate-900 hidden sm:block">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Location</a>
          <UButton 
            v-if="phone"
            :to="`tel:${phone}`"
            color="primary"
            variant="solid"
            class="bg-(--brand) hover:bg-(--brand-dark)"
          >
            Contact Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600"
          @click="toggleMobileMenu"
          aria-label="Toggle navigation menu"
          :aria-expanded="isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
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
        <div v-if="isMobileMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 py-6 px-4 shadow-xl">
          <nav class="flex flex-col gap-4">
            <a href="#about" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">About Our Firm</a>
            <a href="#services" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">Legal Services</a>
            <a href="#location" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">Our Location</a>
            <a href="#contact" @click="isMobileMenuOpen = false" class="text-lg font-medium py-2">Get in Touch</a>
            <UButton 
              v-if="phone"
              :to="`tel:${phone}`"
              block
              size="lg"
              class="bg-(--brand) mt-4"
            >
              Call {{ phone }}
            </UButton>
          </nav>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 py-20 lg:py-32 overflow-hidden">
        <!-- Background Image -->
        <div class="absolute inset-0 opacity-25">
          <img 
            :src="heroImage" 
            :alt="businessName" 
            class="w-full h-full object-cover"
            fetchpriority="high"
            decoding="async"
            loading="eager"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60"></div>
        </div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center sm:text-left">
          <div class="max-w-3xl">
            <UBadge 
              variant="subtle" 
              class="mb-6 px-3 py-1 bg-amber-500/10 text-amber-400 border-amber-500/20"
            >
              {{ category }}
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-serif font-bold text-white leading-tight mb-6">
              {{ businessName }}
            </h1>
            <p class="text-xl text-slate-300 leading-relaxed mb-10 text-pretty">
              Comprehensive legal solutions and dedicated representation. Located in the heart of Lahore Cantt, we provide strategic counsel tailored to your specific legal requirements.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center sm:justify-start">
              <UButton 
                size="xl" 
                class="bg-amber-600 hover:bg-amber-700 text-white font-semibold"
                to="#contact"
              >
                Schedule Consultation
              </UButton>
              <UButton 
                v-if="phone"
                size="xl" 
                variant="outline" 
                class="border-white/20 text-white hover:bg-white/10"
                :to="`tel:${phone}`"
              >
                <template #leading>
                  <UIcon name="i-lucide-phone" />
                </template>
                Contact via Phone
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-white py-12 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center sm:items-start">
              <span class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-2">Location</span>
              <span class="text-sm font-semibold text-slate-900">{{ city }} Cantt</span>
            </div>
            <div class="flex flex-col items-center sm:items-start">
              <span class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-2">Accessibility</span>
              <span class="text-sm font-semibold text-slate-900">Opposite Cantt Courts</span>
            </div>
            <div class="flex flex-col items-center sm:items-start">
              <span class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-2">Availability</span>
              <span class="text-sm font-semibold text-slate-900">Mon - Sat (08:00 - 15:00)</span>
            </div>
            <div class="flex flex-col items-center sm:items-start">
              <span class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-2">Focus</span>
              <span class="text-sm font-semibold text-slate-900">Legal Advocacy</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/5 overflow-hidden rounded-2xl shadow-2xl">
                <img 
                  :src="aboutImage" 
                  alt="Legal professionals desk" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
              <div class="absolute -bottom-8 -right-8 bg-(--brand) p-8 rounded-2xl hidden sm:block shadow-xl">
                <p class="text-white font-serif text-2xl font-bold italic leading-tight">
                  "Excellence in legal advocacy."
                </p>
              </div>
            </div>
            
            <div>
              <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600 mb-4">About Our Firm</h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-8">
                Your Strategic Partners in Complex Legal Matters
              </h3>
              <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
                <p>
                  {{ businessName }} is a premier legal firm based in Lahore, offering specialized counsel across a diverse range of legal disciplines. Strategically located at Chamber 15, Tufail Market, our firm serves as a pivotal point for clients requiring expert intervention in matters before the Cantt Courts and other judicial bodies.
                </p>
                <p>
                  Our commitment is to provide transparent, effective, and results-oriented legal services. We understand that every case is unique, requiring a combination of deep legal knowledge and tactical precision. Whether you are navigating personal litigation or corporate legalities, our firm stands ready to protect your rights with unwavering professional integrity.
                </p>
              </div>
              
              <div class="mt-10 pt-10 border-t border-slate-100 grid sm:grid-cols-2 gap-8">
                <div class="flex gap-4">
                  <div class="size-12 bg-slate-50 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-amber-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Central Location</h4>
                    <p class="text-sm text-slate-500">Conveniently situated opposite the courthouse.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="size-12 bg-slate-50 rounded-lg flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6 text-amber-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Timely Counsel</h4>
                    <p class="text-sm text-slate-500">Dedicated morning and afternoon consultation hours.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Grid -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600 mb-4">Our Expertise</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-6">Comprehensive Legal Solutions</h3>
            <p class="text-lg text-slate-600">
              We provide a spectrum of legal services designed to address the challenges faced by individuals and businesses in Lahore's dynamic legal landscape.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="bg-white p-10 rounded-2xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow group"
            >
              <div class="size-14 bg-slate-50 rounded-xl flex items-center justify-center mb-8 group-hover:bg-(--brand) transition-colors">
                <UIcon :name="service.icon" class="size-8 text-(--brand) group-hover:text-white transition-colors" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">{{ service.title }}</h4>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Mid-Page -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-5xl mx-auto px-4 text-center">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold text-white mb-6">Looking for Professional Legal Advice?</h2>
          <p class="text-xl text-slate-300 mb-10 max-w-2xl mx-auto">
            Our firm is available for consultations during business hours. Contact us today to discuss your legal requirements with our dedicated team.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton 
              v-if="phone"
              size="xl" 
              class="bg-white text-(--brand) hover:bg-slate-100 font-bold"
              :to="`tel:${phone}`"
            >
              Call {{ phone }}
            </UButton>
            <UButton 
              size="xl" 
              variant="outline" 
              class="border-white/30 text-white hover:bg-white/10 font-bold"
              to="#contact"
            >
              Send Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="location" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-5 gap-12 lg:gap-24">
            <!-- Left: Info -->
            <div class="lg:col-span-2 space-y-12">
              <div>
                <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600 mb-4">Location</h2>
                <h3 class="text-3xl font-serif font-bold text-slate-900 mb-6">Visit Our Chamber</h3>
                <p class="text-lg text-slate-600 mb-8">
                  We are conveniently located in Tufail Market, directly opposite the Lahore Cantt Courts.
                </p>
                
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-amber-600 shrink-0" />
                    <div>
                      <p class="font-bold text-slate-900">Address</p>
                      <p class="text-slate-600">{{ fullAddress }}</p>
                    </div>
                  </div>
                  <div v-if="phone" class="flex gap-4">
                    <UIcon name="i-lucide-phone" class="size-6 text-amber-600 shrink-0" />
                    <div>
                      <p class="font-bold text-slate-900">Phone</p>
                      <p class="text-slate-600">{{ phone }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <div>
                <h4 class="text-xl font-bold text-slate-900 mb-6">Opening Hours</h4>
                <div class="space-y-3">
                  <div 
                    v-for="(hours, day) in openHours" 
                    :key="day"
                    class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                    :class="{ 'bg-slate-50 rounded-lg px-3': todayDay === day }"
                  >
                    <span class="font-medium text-slate-700" :class="{ 'text-(--brand) font-bold': todayDay === day }">
                      {{ day }}
                    </span>
                    <span class="text-sm text-slate-500" :class="{ 'text-(--brand) font-bold': todayDay === day }">
                      {{ safeArray(hours)[0] || 'Closed' }}
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right: Map -->
            <div class="lg:col-span-3">
              <div class="aspect-square sm:aspect-video lg:h-full min-h-[400px] bg-slate-100 rounded-2xl overflow-hidden shadow-inner relative group">
                <!-- Fallback Map URL if coordinates are missing -->
                <iframe
                  v-if="lat && lng"
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACED_BY_IFRAME_STRATEGY&q=${lat},${lng}`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="grayscale hover:grayscale-0 transition-all duration-700"
                ></iframe>
                <!-- Simple Non-API Map Link Fallback -->
                <a 
                  v-else
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="absolute inset-0 flex flex-col items-center justify-center bg-slate-100 text-slate-400 group-hover:bg-slate-200 transition-colors"
                >
                  <UIcon name="i-lucide-map" class="size-12 mb-4" />
                  <span class="font-bold">View Location on Google Maps</span>
                </a>
                
                <div class="absolute bottom-4 right-4">
                  <UButton 
                    :to="mapsUrl" 
                    target="_blank" 
                    color="white" 
                    size="lg" 
                    class="shadow-lg font-bold"
                  >
                    Get Directions
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600 mb-4">Common Questions</h2>
            <h3 class="text-3xl font-serif font-bold text-slate-900">Legal Firm FAQ</h3>
          </div>
          
          <div class="space-y-4">
            <div 
              v-for="(faq, i) in faqs" 
              :key="i"
              class="bg-white border border-slate-200 rounded-xl overflow-hidden"
            >
              <details class="group">
                <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                  <span class="font-bold text-slate-900">{{ faq.label }}</span>
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
                </summary>
                <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                  {{ faq.content }}
                </div>
              </details>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-sm font-bold uppercase tracking-widest text-amber-600 mb-4">Contact Us</h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-8">Initiate Your Consultation</h3>
              <p class="text-lg text-slate-600 mb-12">
                Legal matters require prompt attention and strategic foresight. Reach out to our firm to discuss your case details and explore the best legal path forward.
              </p>
              
              <div class="space-y-8">
                <div v-if="phone" class="p-6 bg-slate-50 rounded-2xl flex items-start gap-5">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Direct Line</h4>
                    <p class="text-slate-600 mb-3">Call us during business hours for immediate assistance.</p>
                    <a :href="`tel:${phone}`" class="text-lg font-bold text-(--brand) hover:underline">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="email" class="p-6 bg-slate-50 rounded-2xl flex items-start gap-5">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Email Address</h4>
                    <p class="text-slate-600 mb-3">Send detailed case descriptions for our review.</p>
                    <a :href="`mailto:${email}`" class="text-lg font-bold text-(--brand) hover:underline">{{ email }}</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-slate-50 p-8 sm:p-12 rounded-3xl border border-slate-100">
              <h4 class="text-2xl font-serif font-bold text-slate-900 mb-8">Send an Enquiry</h4>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="contactForm.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 bg-white border border-slate-200 rounded-xl focus:ring-2 focus:ring-amber-500/20 focus:border-amber-600 outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="contactForm.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 bg-white border border-slate-200 rounded-xl focus:ring-2 focus:ring-amber-500/20 focus:border-amber-600 outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone Number</label>
                  <input 
                    id="tel" 
                    v-model="contactForm.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 bg-white border border-slate-200 rounded-xl focus:ring-2 focus:ring-amber-500/20 focus:border-amber-600 outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Legal Inquiry Details *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="5" 
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-white border border-slate-200 rounded-xl focus:ring-2 focus:ring-amber-500/20 focus:border-amber-600 outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 text-lg"
                  >
                    {{ formStatus === 'success' ? 'Email App Opened' : 'Submit Enquiry' }}
                  </UButton>
                  <p class="text-xs text-center text-slate-400 mt-4">
                    This form opens your email application with your message prepared.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-800 text-sm" aria-live="polite">
                  Your email application should have opened. If it did not, please contact us directly at {{ email || phone }}.
                </div>
                <div v-if="formStatus === 'error'" class="p-4 bg-red-50 border border-red-100 rounded-xl text-red-800 text-sm" aria-live="polite">
                  Please fill in all required fields correctly.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-white/10 rounded flex items-center justify-center shrink-0">
                <span class="text-white font-serif text-sm font-bold">GZ</span>
              </div>
              <span class="text-xl font-serif font-bold tracking-tight text-white">
                {{ businessName }}
              </span>
            </div>
            <p class="max-w-sm text-sm leading-relaxed mb-6">
              A specialized legal firm based in Lahore Cantt, providing strategic advocacy and professional legal solutions opposite the Cantt Courts. Committed to professional excellence and client success.
            </p>
          </div>
          
          <div>
            <h5 class="text-white font-bold text-sm uppercase tracking-widest mb-6">Explore</h5>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Our Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Legal Services</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Our Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h5 class="text-white font-bold text-sm uppercase tracking-widest mb-6">Legal Context</h5>
            <p class="text-sm leading-relaxed">
              Located at Chamber 15, Tufail Market, Lahore. Providing representation within the Lahore jurisdiction.
            </p>
            <div v-if="phone" class="mt-6">
              <a :href="`tel:${phone}`" class="text-white font-bold hover:underline">{{ phone }}</a>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/10 flex flex-col sm:flex-row justify-between gap-4 items-center text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>Professionally Represented in Lahore</span>
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 px-4 py-3 flex gap-3 shadow-[0_-8px_30px_rgb(0,0,0,0.12)] pb-[calc(12px+env(safe-area-inset-bottom))]">
      <UButton 
        v-if="phone"
        :to="`tel:${phone}`"
        size="lg"
        class="grow bg-(--brand)"
      >
        <template #leading>
          <UIcon name="i-lucide-phone" />
        </template>
        Call Firm
      </UButton>
      <UButton 
        v-if="mapsUrl"
        :to="mapsUrl"
        target="_blank"
        size="lg"
        variant="outline"
        class="grow border-slate-300 text-slate-700"
      >
        <template #leading>
          <UIcon name="i-lucide-map-pin" />
        </template>
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0F172A;
  --brand-dark: #020617;
  --brand-soft: #F1F5F9;
  --brand-ink: #1E293B;
  --brand-accent: #B45309;
}

/* Custom transitions for anchor scrolling */
.scroll-mt-20 {
  scroll-margin-top: 5rem;
}

.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Legal Firm Specific Aesthetic */
.font-serif {
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}
</style>
