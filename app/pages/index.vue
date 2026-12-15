<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback from prompt
const staticData = {
  "longitude": 74.3798302,
  "title": "G&Z Legal Nexus",
  "categories": ["Law firm"],
  "category": "Law firm",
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
    "state": "",
    "country": "PK"
  },
  "link": "https://www.google.com/maps/place/G%26Z+Legal+Nexus/data=!4m7!3m6!1s0x3919059f0b1899f9:0x8c18ca419250829b!8m2!3d31.5452682!4d74.3798302!16s%2Fg%2F11fp3lsm_h!19sChIJ-ZkYC58FGTkRm4JQkkHKGIw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "images": [],
  "emails": null
}

const b = computed(() => liveData.value || staticData)

// Helper for cleaning strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const t = val.trim().replace(/\s+/g, ' ')
  return (t.toLowerCase() === 'n/a' || !t) ? '' : t
}

const title = computed(() => clean(b.value?.title) || 'G&Z Legal Nexus')
const category = computed(() => clean(b.value?.category) || 'Law firm')
const phone = computed(() => clean(b.value?.phone))
const fullAddress = computed(() => clean(b.value?.address))
const borough = computed(() => clean(b.value?.complete_address?.borough))
const city = computed(() => clean(b.value?.complete_address?.city))

/**
 * SEO & METADATA
 */
const seoTitle = computed(() => `${title.value} | ${category.value}${city.value ? ' in ' + city.value : ''}`)
const seoDesc = computed(() => `Professional ${category.value.toLowerCase()} located in ${borough.value || city.value}. Providing legal advocacy and consultation services in Lahore.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image Declarations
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

/**
 * STRUCTURED DATA
 */
import { defineLocalBusiness, useSchemaOrg, defineWebPage } from '#imports'

useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: title.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: Array.isArray(times) ? times[0]?.split('–')[0] : undefined,
      closes: Array.isArray(times) ? times[0]?.split('–')[1] : undefined
    }))
  })
])

/**
 * UI STATE
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Practice Areas', href: '#services' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

/**
 * CONTACT FORM LOGIC
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const businessEmail = computed(() => b.value?.emails?.[0] || '')

function handleContact() {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

/**
 * IMAGES fallback
 */
const heroImage = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1440&auto=format&fit=crop"
const aboutImage = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=800&auto=format&fit=crop"

const images = computed(() => {
  const list = [...(b.value?.images || [])]
  if (b.value?.thumbnail) list.unshift(b.value.thumbnail)
  return [...new Set(list)].slice(0, 9)
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-slate-200" 
       style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #334155;">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-sm">
      <div class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded flex items-center justify-center">
            <UIcon name="i-lucide-scale" class="text-white size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ title }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden lg:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${phone}`" icon="i-lucide-phone" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-lg shadow-sm font-semibold">
            {{ phone }}
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="lg:hidden p-2 rounded-md hover:bg-slate-50 transition-colors"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6 text-slate-600" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="py-3 px-2 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">
            {{ link.name }}
          </a>
          <div class="pt-2">
            <UButton block :to="`tel:${phone}`" icon="i-lucide-phone" class="bg-(--brand) text-white p-4 font-bold">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- HERO -->
      <section class="relative min-h-[85dvh] flex items-center justify-center overflow-hidden bg-slate-900">
        <img 
          :src="heroImage" 
          alt="Legal advocate chamber" 
          class="absolute inset-0 w-full h-full object-cover opacity-40"
          loading="eager"
          fetchpriority="high"
          referrerpolicy="no-referrer"
          decoding="async"
        />
        <div class="absolute inset-0 bg-linear-to-b from-slate-900/60 to-slate-900"></div>
        
        <div class="relative max-w-7xl mx-auto px-4 py-20 text-center">
          <UBadge color="white" variant="subtle" size="lg" class="mb-6 uppercase tracking-widest font-bold bg-white/10 text-white border-white/20">
            Professional Legal Services
          </UBadge>
          <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold text-white mb-8 text-balance leading-tight">
            Comprehensive Legal Solutions in the Heart of Lahore
          </h1>
          <p class="max-w-2xl mx-auto text-lg md:text-xl text-slate-300 mb-12 text-pretty">
            G&Z Legal Nexus provides expert advocacy and strategic legal consultation tailored to navigate the complexities of Pakistan's legal system. Located directly opposite the Lahore Cantt Courts.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <UButton :to="`tel:${phone}`" size="xl" icon="i-lucide-phone" class="w-full sm:w-auto bg-white text-slate-900 hover:bg-slate-100 font-bold px-10 py-4 rounded-xl shadow-2xl">
              Free Consultation
            </UButton>
            <UButton to="#location" size="xl" icon="i-lucide-map-pin" class="w-full sm:w-auto bg-white/10 text-white hover:bg-white/20 border border-white/30 backdrop-blur-md font-bold px-10 py-4 rounded-xl">
              Visit Chamber
            </UButton>
          </div>

          <div v-if="b?.review_count > 0" class="mt-12 flex items-center justify-center gap-4 text-white">
            <div class="flex gap-0.5">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-yellow-400 text-yellow-400" />
            </div>
            <span class="font-medium">{{ b.review_rating }} ({{ b.review_count }} Reviews)</span>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS -->
      <section class="py-12 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-3xl font-bold text-(--brand)">{{ borough || 'Lahore' }}</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Location</div>
          </div>
          <div class="text-center border-l border-slate-200">
            <div class="text-3xl font-bold text-(--brand)">Cantt</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Business District</div>
          </div>
          <div class="text-center border-l border-slate-200">
            <div class="text-3xl font-bold text-(--brand)">6 Days</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Service Availability</div>
          </div>
          <div class="text-center border-l border-slate-200">
            <div class="text-3xl font-bold text-(--brand)">Active</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-wider">Chamber Status</div>
          </div>
        </div>
      </section>

      <!-- ABOUT -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 flex flex-col lg:flex-row gap-16 items-center">
          <div class="lg:w-1/2">
            <div class="relative rounded-2xl overflow-hidden shadow-2xl">
              <img :src="aboutImage" alt="Law firm interior" class="w-full aspect-4/3 object-cover" loading="lazy" referrerpolicy="no-referrer" />
              <div class="absolute bottom-6 left-6 right-6 bg-white/95 p-6 rounded-xl shadow-lg border-l-4 border-(--brand)">
                <p class="text-slate-800 italic font-medium">"Integrity and advocacy are the pillars of our practice. We ensure every client receives dedicated representation."</p>
              </div>
            </div>
          </div>
          <div class="lg:w-1/2">
            <h2 class="text-slate-900 text-3xl md:text-4xl font-bold mb-6">Advocating for Justice in Lahore</h2>
            <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
              <p>
                G&Z Legal Nexus is a distinguished law firm strategically located in the Tufail Market area, directly opposite the Lahore Cantt Courts. We serve as a vital link for individuals and businesses seeking reliable legal counsel in Pakistan's second-largest city.
              </p>
              <p>
                Our firm is committed to providing accessible and professional legal advice across various sectors. Whether you require representation in litigation or a private legal consultation, we bring precision and dedication to every case.
              </p>
              <p v-if="borough">
                Located specifically in {{ borough }}, our chamber is positioned to handle local matters with deep community insight while maintaining a standard of excellence expected in the legal profession.
              </p>
            </div>
            <div class="mt-8 flex flex-wrap gap-4">
              <div v-if="b?.credit_cards_accepted" class="flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-lg text-sm font-semibold text-slate-700">
                <UIcon name="i-lucide-credit-card" class="size-5 text-green-600" />
                Cards Accepted
              </div>
              <div class="flex items-center gap-2 px-4 py-2 bg-slate-50 rounded-lg text-sm font-semibold text-slate-700">
                <UIcon name="i-lucide-check-circle" class="size-5 text-blue-600" />
                Expert Consultation
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Practice Areas & Expertise</h2>
            <p class="text-lg text-slate-600 max-w-2xl mx-auto">Providing specialized legal representation across a broad spectrum of legal disciplines.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-gavel" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Litigation & Advocacy</h3>
              <p class="text-slate-600 leading-relaxed">Dedicated representation in civil and criminal courts, ensuring your rights are protected through rigorous courtroom advocacy.</p>
            </div>
            
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-briefcase" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Corporate & Commercial</h3>
              <p class="text-slate-600 leading-relaxed">Expert guidance for businesses on contract drafting, legal compliance, and strategic corporate decision-making.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-users" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Family & Personal Law</h3>
              <p class="text-slate-600 leading-relaxed">Compassionate legal support for sensitive matters including inheritance, family disputes, and guardianship.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Legal Consultation</h3>
              <p class="text-slate-600 leading-relaxed">One-on-one consultations to provide clarity on legal options, risks, and recommended courses of action.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-file-text" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Drafting & Research</h3>
              <p class="text-slate-600 leading-relaxed">Meticulous legal research and preparation of petitions, agreements, and legal notices with precision.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-landmark" class="size-6 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold mb-3">Public Law Matters</h3>
              <p class="text-slate-600 leading-relaxed">Assistance with administrative and public law cases involving regulatory bodies and government entities.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY -->
      <section v-if="images.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-center text-3xl font-bold mb-12">Inside our Chamber</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in images" :key="idx" class="relative group aspect-square overflow-hidden rounded-xl bg-slate-100">
              <img :src="img" :alt="`G&Z Legal Nexus view ${idx + 1}`" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16">
            <div class="lg:w-1/3">
              <h2 class="text-3xl md:text-4xl font-bold mb-6">Why Trust G&Z Legal Nexus?</h2>
              <p class="text-slate-400 text-lg mb-8">We combine strategic legal expertise with a commitment to individual client success.</p>
              <UButton :to="`tel:${phone}`" size="xl" class="bg-white text-slate-900 hover:bg-slate-100 font-bold px-8">
                Request a Call Back
              </UButton>
            </div>
            <div class="lg:w-2/3 grid sm:grid-cols-2 gap-12">
              <div class="flex gap-6">
                <UIcon name="i-lucide-map-pin" class="size-10 text-slate-400 shrink-0" />
                <div>
                  <h3 class="text-xl font-bold mb-3">Strategic Location</h3>
                  <p class="text-slate-400">Positioned directly opposite Cantt Courts, we offer unmatched accessibility for court-related matters.</p>
                </div>
              </div>
              <div class="flex gap-6">
                <UIcon name="i-lucide-clock" class="size-10 text-slate-400 shrink-0" />
                <div>
                  <h3 class="text-xl font-bold mb-3">Prompt Response</h3>
                  <p class="text-slate-400">Operating during peak court hours ensures we are available when legal matters move fastest.</p>
                </div>
              </div>
              <div class="flex gap-6">
                <UIcon name="i-lucide-scale" class="size-10 text-slate-400 shrink-0" />
                <div>
                  <h3 class="text-xl font-bold mb-3">Client-Centric</h3>
                  <p class="text-slate-400">Every strategy is built around the specific outcomes required by our clients' unique circumstances.</p>
                </div>
              </div>
              <div class="flex gap-6">
                <UIcon name="i-lucide-book-open" class="size-10 text-slate-400 shrink-0" />
                <div>
                  <h3 class="text-xl font-bold mb-3">Expert Insight</h3>
                  <p class="text-slate-400">Deep understanding of local legal procedures and administrative requirements in Lahore.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4">
          <div class="bg-white rounded-3xl shadow-xl overflow-hidden border border-slate-100">
            <div class="bg-(--brand) p-8 text-white text-center">
              <UIcon name="i-lucide-calendar" class="size-10 mb-4 opacity-80" />
              <h2 class="text-3xl font-bold">Operating Hours</h2>
              <p class="text-slate-300 mt-2">Available for consultations during the following hours.</p>
            </div>
            <div class="p-8">
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                     :class="{ 'text-(--brand) font-bold bg-(--brand-soft) px-4 -mx-4 rounded-lg': day === todayDay }">
                  <span class="text-lg">{{ day }}</span>
                  <span class="text-lg font-medium">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                </div>
              </div>
              <div class="mt-8 p-4 bg-yellow-50 rounded-xl flex items-start gap-4">
                <UIcon name="i-lucide-info" class="size-6 text-yellow-600 shrink-0" />
                <p class="text-sm text-yellow-800 font-medium">Please note that court hours may affect advisor availability. We recommend calling in advance to schedule a fixed appointment.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl font-bold mb-8">Visit our Lahore Chamber</h2>
              <div class="space-y-8">
                <div class="flex gap-6">
                  <div class="size-12 bg-slate-100 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold mb-2">Address</h3>
                    <p class="text-slate-600 text-lg leading-relaxed">{{ fullAddress }}</p>
                    <UButton :to="b?.link" target="_blank" variant="link" class="p-0 text-(--brand-ink) font-bold mt-2">
                      Open in Google Maps
                    </UButton>
                  </div>
                </div>
                
                <div v-if="phone" class="flex gap-6">
                  <div class="size-12 bg-slate-100 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold mb-2">Phone</h3>
                    <p class="text-slate-600 text-lg">{{ phone }}</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 bg-slate-100 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-navigation" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold mb-2">Directions</h3>
                    <p class="text-slate-600">Located in the Tufail Market complex, easily accessible via Tufail Road.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="rounded-3xl overflow-hidden shadow-2xl border-8 border-white bg-slate-100 aspect-video lg:aspect-square relative">
              <iframe 
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                width="100%" 
                height="100%" 
                style="border:0" 
                loading="lazy" 
                allowfullscreen 
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(fullAddress)}&center=${b.latitude},${b.longitude || b.longtitude}&zoom=15`"
              ></iframe>
              <div v-else class="flex flex-col items-center justify-center h-full gap-4 text-slate-400">
                <UIcon name="i-lucide-map" class="size-16" />
                <p>Interactive map currently unavailable.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-center text-3xl font-bold mb-16">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl shadow-sm border border-slate-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="text-lg font-bold">What are your consultation hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-6 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are open for legal consultations from Monday to Saturday, between 8:00 AM and 3:00 PM. We are closed on Sundays and public holidays.
              </div>
            </details>

            <details class="group bg-white rounded-2xl shadow-sm border border-slate-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="text-lg font-bold">Where exactly is your Lahore chamber located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-6 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Our chamber is located at Chamber 15, Tufail Market on Tufail Road, Lahore Cantt. We are situated directly opposite the Cantt Courts for your convenience.
              </div>
            </details>

            <details class="group bg-white rounded-2xl shadow-sm border border-slate-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="text-lg font-bold">Do I need to book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-6 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                While walk-ins are welcome during our standard hours, we highly recommend booking an appointment via phone to ensure an advocate is available to discuss your case in detail.
              </div>
            </details>

            <details class="group bg-white rounded-2xl shadow-sm border border-slate-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="text-lg font-bold">What practice areas do you specialize in?</span>
                <UIcon name="i-lucide-chevron-down" class="size-6 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                G&Z Legal Nexus provides expertise in Litigation, Advocacy, Corporate Law, Family Law, and general legal consultation. Our proximity to Cantt Courts makes us ideal for litigation-focused matters.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-white rounded-[3rem] shadow-2xl border border-slate-100 overflow-hidden">
            <div class="grid lg:grid-cols-2">
              <div class="p-12 lg:p-20 bg-slate-900 text-white flex flex-col justify-between">
                <div>
                  <h2 class="text-4xl font-bold mb-8">Discuss Your Case with G&Z Legal Nexus</h2>
                  <p class="text-slate-400 text-lg mb-12">Connect with our dedicated legal team. We provide professional, confidential, and strategic counsel for all legal inquiries.</p>
                  
                  <div class="space-y-8">
                    <div v-if="phone" class="flex items-center gap-6">
                      <div class="size-14 bg-white/5 rounded-2xl flex items-center justify-center border border-white/10">
                        <UIcon name="i-lucide-phone-call" class="size-6 text-slate-300" />
                      </div>
                      <div>
                        <div class="text-sm font-medium text-slate-500 uppercase tracking-wider mb-1">Direct Line</div>
                        <a :href="`tel:${phone}`" class="text-2xl font-bold hover:text-slate-300 transition-colors">{{ phone }}</a>
                      </div>
                    </div>

                    <div v-if="businessEmail" class="flex items-center gap-6">
                      <div class="size-14 bg-white/5 rounded-2xl flex items-center justify-center border border-white/10">
                        <UIcon name="i-lucide-mail" class="size-6 text-slate-300" />
                      </div>
                      <div>
                        <div class="text-sm font-medium text-slate-500 uppercase tracking-wider mb-1">Email Enquiry</div>
                        <a :href="`mailto:${businessEmail}`" class="text-2xl font-bold hover:text-slate-300 transition-colors">{{ businessEmail }}</a>
                      </div>
                    </div>
                  </div>
                </div>

                <div class="mt-12 pt-12 border-t border-white/10">
                  <div class="flex gap-4">
                    <a :href="b?.link" target="_blank" class="size-12 bg-white/5 rounded-xl flex items-center justify-center hover:bg-white/10 transition-colors border border-white/10">
                      <UIcon name="i-lucide-map" class="size-6 text-slate-400" />
                    </a>
                  </div>
                </div>
              </div>

              <div class="p-12 lg:p-20">
                <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center space-y-6">
                  <div class="size-20 bg-green-100 rounded-full flex items-center justify-center text-green-600">
                    <UIcon name="i-lucide-check" class="size-12" />
                  </div>
                  <h3 class="text-3xl font-bold">Email App Opened</h3>
                  <p class="text-lg text-slate-600 text-pretty max-w-sm">
                    Your email application should have opened with the enquiry ready. If not, please reach out to us at <strong>{{ phone }}</strong>.
                  </p>
                  <UButton variant="outline" size="lg" @click="formStatus = 'idle'" class="mt-4">Send another enquiry</UButton>
                </div>

                <form v-else @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input type="text" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input 
                        type="text" id="name" v-model="form.name" required maxlength="100"
                        class="w-full bg-slate-50 border-0 rounded-xl px-5 py-4 focus:ring-2 focus:ring-(--brand-ink) outline-hidden transition-all"
                        placeholder="Your name"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input 
                        type="email" id="email" v-model="form.email" required maxlength="254"
                        class="w-full bg-slate-50 border-0 rounded-xl px-5 py-4 focus:ring-2 focus:ring-(--brand-ink) outline-hidden transition-all"
                        placeholder="your@email.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" id="phone" v-model="form.phone" maxlength="30"
                      class="w-full bg-slate-50 border-0 rounded-xl px-5 py-4 focus:ring-2 focus:ring-(--brand-ink) outline-hidden transition-all"
                      placeholder="+92 XXX XXXXXXX"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                    <textarea 
                      id="message" v-model="form.message" required rows="5" maxlength="2000"
                      class="w-full bg-slate-50 border-0 rounded-xl px-5 py-4 focus:ring-2 focus:ring-(--brand-ink) outline-hidden transition-all resize-none"
                      placeholder="Briefly describe your legal inquiry..."
                    ></textarea>
                  </div>

                  <div class="pt-4">
                    <UButton 
                      type="submit" size="xl" block
                      :loading="formStatus === 'sending'"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-5 text-lg rounded-xl shadow-xl disabled:opacity-50"
                    >
                      Send Legal Enquiry
                    </UButton>
                    <p class="text-center text-xs text-slate-400 mt-4">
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

    <!-- FOOTER -->
    <footer class="bg-slate-50 border-t border-slate-200 py-16">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="text-white size-5" />
              </div>
              <span class="font-bold text-lg">{{ title }}</span>
            </div>
            <p class="text-slate-600 leading-relaxed text-pretty">
              Professional legal advocacy and consulting services based in Lahore Cantt. Dedicated to excellence and integrity in every legal matter.
            </p>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-900">Quick Links</h4>
            <ul class="space-y-3">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-500 hover:text-(--brand-ink) transition-colors font-medium">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-900">Connect</h4>
            <ul class="space-y-3">
              <li v-if="phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-400" />
                <a :href="`tel:${phone}`" class="text-slate-600 font-medium">{{ phone }}</a>
              </li>
              <li v-if="businessEmail" class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-slate-400" />
                <a :href="`mailto:${businessEmail}`" class="text-slate-600 font-medium">{{ businessEmail }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-slate-400" />
                <span class="text-slate-600 font-medium">Lahore, Pakistan</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-900">Law Firm Location</h4>
            <p class="text-slate-500 text-sm leading-loose mb-4">
              {{ fullAddress }}
            </p>
            <UButton :to="b?.link" variant="soft" color="neutral" icon="i-lucide-external-link" size="sm">Get Directions</UButton>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6 text-sm text-slate-400 font-medium">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All Rights Reserved.</p>
          <div class="flex gap-8">
            <span>Privately Managed Firm</span>
            <span>Lahore Bar Council Member</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div v-if="phone || b?.link" class="md:hidden fixed bottom-0 left-0 w-full bg-white/90 backdrop-blur-md border-t border-slate-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] z-50 flex gap-3 shadow-[0_-4px_12px_rgba(0,0,0,0.05)]">
      <UButton v-if="phone" :to="`tel:${phone}`" icon="i-lucide-phone" block class="grow bg-(--brand) text-white font-bold h-14 rounded-xl">
        Call Now
      </UButton>
      <UButton v-if="b?.link" :to="b.link" variant="outline" icon="i-lucide-map-pin" block class="grow border-slate-200 text-slate-900 font-bold h-14 rounded-xl">
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Smooth scroll behavior and base styles */
html {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  margin: 0;
}

/* Custom transitions for form focus and interactive elements */
input:focus, textarea:focus {
  box-shadow: 0 0 0 4px var(--brand-soft);
}

details summary::-webkit-details-marker {
  display: none;
}

.text-pretty {
  text-wrap: pretty;
}

.text-balance {
  text-wrap: balance;
}
</style>
