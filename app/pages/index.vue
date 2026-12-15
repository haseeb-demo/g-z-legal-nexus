<script setup lang="ts">
/**
 * G&Z Legal Nexus - Professional Law Firm Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Setup and Metadata
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive data mapping
const b = computed(() => {
  const data = live.value || {
    title: 'G&Z Legal Nexus',
    category: 'Law firm',
    phone: '+92 345 4219927',
    address: 'Chamber 15, Tufail market, Tufail Rd, Lahore',
    complete_address: { city: 'Lahore', country: 'PK', street: 'Chamber 15, Tufail market' },
    open_hours: {}
  }
  return data
})

// 2. SEO & Schema.org
const businessName = computed(() => b.value?.title || 'G&Z Legal Nexus')
const city = computed(() => b.value?.complete_address?.city || 'Lahore')
const category = computed(() => b.value?.category || 'Law firm')

useSeoMeta({
  title: `${businessName.value} | Professional ${category.value} in ${city.value}`,
  description: `G&Z Legal Nexus provides professional legal services and consultation in ${city.value}. Located near Cantt courts, offering dedicated legal representation.`,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: `Professional legal services at G&Z Legal Nexus in ${city.value}. Expert legal advice and representation.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: b.value?.phone,
    image: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1200&auto=format&fit=crop',
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    }
  })
])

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

// 3. UI State
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  // Handle Escape to close menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// 4. Utility Functions
const cleanString = (val: unknown) => typeof val === 'string' ? val.trim() : ''

const formatDayHours = (hours: any) => {
  if (!hours) return 'Contact for hours'
  if (Array.isArray(hours)) return hours.join(', ')
  return String(hours)
}

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContactSubmit = () => {
  if (contactForm.website) {
    // Honeypot caught a bot
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'N/A'}\n\n` +
    `Message:\n${contactForm.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@gzlegalnexus.example'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 5. Assets & Branding
const brandColor = {
  primary: '#1e3a8a', // Deep Navy
  dark: '#172554',
  soft: '#eff6ff',
  ink: '#1e3a8a'
}

const stockImages = {
  hero: 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=1440&auto=format&fit=crop', // Law library
  about: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=800&auto=format&fit=crop', // Gavel and scales
  consult: 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=800&auto=format&fit=crop' // Consultation
}

const faqItems = computed(() => [
  {
    label: 'What are your operating hours?',
    content: `We are open Monday through Saturday from 8:00 AM to 3:00 PM. We are closed on Sundays.`
  },
  {
    label: 'Where is G&Z Legal Nexus located?',
    content: `Our chamber is located at Chamber 15, Tufail Market, Tufail Road, Lahore, directly opposite the Cantt Courts.`
  },
  {
    label: 'Do I need to book an appointment?',
    content: 'While we welcome walk-ins at our Tufail Market chamber during business hours, we recommend calling +92 345 4219927 to ensure a legal professional is available to assist you.'
  },
  {
    label: 'What legal services do you provide?',
    content: 'As a professional law firm in Lahore, we handle a variety of legal matters ranging from civil litigation to corporate advisory. Please contact us for specific inquiries.'
  }
])
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100"
    :style="{
      '--brand': brandColor.primary,
      '--brand-dark': brandColor.dark,
      '--brand-soft': brandColor.soft,
      '--brand-ink': brandColor.ink
    }">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-md rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) flex items-center justify-center rounded-lg shadow-sm">
            <UIcon name="i-lucide-scale" class="text-white text-xl" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
          <UButton 
            :to="`tel:${b?.phone}`" 
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600" 
          @click="toggleMenu"
          aria-label="Toggle navigation menu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="text-2xl" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden absolute top-20 left-0 right-0 bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4"
        >
          <a href="#about" @click="closeMenu" class="px-4 py-3 text-lg font-medium text-slate-700 border-b border-slate-50">About</a>
          <a href="#services" @click="closeMenu" class="px-4 py-3 text-lg font-medium text-slate-700 border-b border-slate-50">Services</a>
          <a href="#hours" @click="closeMenu" class="px-4 py-3 text-lg font-medium text-slate-700 border-b border-slate-50">Hours</a>
          <a href="#contact" @click="closeMenu" class="px-4 py-3 text-lg font-medium text-slate-700 border-b border-slate-50">Contact</a>
          <UButton 
            block
            size="xl"
            :to="`tel:${b?.phone}`"
            class="bg-(--brand) text-white mt-2"
          >
            Call +92 345 4219927
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main-content" class="pt-20">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-900 text-white py-24 lg:py-32">
        <div class="absolute inset-0 z-0">
          <img 
            :src="stockImages.hero" 
            alt="Law Library Background" 
            class="w-full h-full object-cover opacity-30"
            loading="eager"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <UBadge variant="soft" class="mb-6 px-4 py-1 text-blue-200 border border-blue-500/30">
            Professional Law Firm in {{ city }}
          </UBadge>
          <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold tracking-tight mb-6 text-balance">
            {{ businessName }}
          </h1>
          <p class="max-w-2xl mx-auto text-lg md:text-xl text-slate-300 mb-10 text-pretty">
            Dedicated legal advocacy and professional representation. Located at the heart of {{ city }}'s legal district, serving your legal needs with integrity.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <UButton 
              size="xl" 
              class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 rounded-full font-bold shadow-lg"
              to="#contact"
            >
              Get Legal Advice
            </UButton>
            <UButton 
              size="xl" 
              variant="outline"
              class="text-white border-white/30 hover:bg-white/10 px-10 py-4 rounded-full font-bold"
              :to="`tel:${b?.phone}`"
            >
              Call Representative
            </UButton>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 py-12">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
            <div class="p-4">
              <UIcon name="i-lucide-map-pin" class="text-3xl text-(--brand) mb-3" />
              <h3 class="font-bold text-slate-900">Cantt, Lahore</h3>
              <p class="text-sm text-slate-500">Opposite Cantt Courts</p>
            </div>
            <div class="p-4 border-y md:border-y-0 md:border-x border-slate-100">
              <UIcon name="i-lucide-clock" class="text-3xl text-(--brand) mb-3" />
              <h3 class="font-bold text-slate-900">Mon - Sat Service</h3>
              <p class="text-sm text-slate-500">8:00 AM – 3:00 PM</p>
            </div>
            <div class="p-4">
              <UIcon name="i-lucide-shield-check" class="text-3xl text-(--brand) mb-3" />
              <h3 class="font-bold text-slate-900">Law Firm</h3>
              <p class="text-sm text-slate-500">Registered Professional Practice</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <img 
                :src="stockImages.about" 
                alt="Legal Representation" 
                class="rounded-2xl shadow-2xl object-cover w-full aspect-4/3"
                loading="lazy"
                decoding="async"
              />
              <div class="absolute -bottom-6 -right-6 hidden sm:block size-48 bg-(--brand) rounded-2xl p-6 shadow-xl">
                <UIcon name="i-lucide-quote" class="text-white/20 text-5xl mb-2" />
                <p class="text-white font-medium text-sm">Committed to delivering justice and professional legal excellence in Lahore.</p>
              </div>
            </div>
            
            <div>
              <h2 class="text-base font-semibold text-(--brand) tracking-wide uppercase mb-3">About the Chamber</h2>
              <p class="text-3xl md:text-4xl font-bold text-slate-900 mb-6 leading-tight">
                Trusted Legal Presence in Tufail Market
              </p>
              <div class="space-y-4 text-slate-600 text-lg">
                <p>
                  G&Z Legal Nexus is a established professional law firm located in Chamber 15, Tufail Market, Lahore. We are strategically situated opposite the Cantt Courts, allowing us to provide timely and effective legal services to our clients within the judicial system.
                </p>
                <p>
                  Our practice is built on the principles of transparency, legal rigor, and client-focused advocacy. Whether you are seeking advice on civil matters, corporate law, or general litigation, our team is dedicated to protecting your legal rights and providing sound counsel.
                </p>
              </div>
              
              <div class="mt-10 grid sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) text-xl shrink-0 mt-1" />
                  <span class="text-slate-700 font-medium">Expert Consultation</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) text-xl shrink-0 mt-1" />
                  <span class="text-slate-700 font-medium">Court Representation</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) text-xl shrink-0 mt-1" />
                  <span class="text-slate-700 font-medium">Legal Documentation</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) text-xl shrink-0 mt-1" />
                  <span class="text-slate-700 font-medium">Strategic Advocacy</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-base font-semibold text-(--brand) tracking-wide uppercase mb-3">Our Offerings</h2>
          <p class="text-3xl md:text-5xl font-bold text-slate-900">Legal Practice Areas</p>
          <p class="mt-4 text-lg text-slate-500 max-w-2xl mx-auto">
            Comprehensive legal solutions tailored to the specific needs of individuals and businesses in Pakistan.
          </p>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <!-- Litigation -->
          <div class="group p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
            <div class="size-14 bg-blue-50 text-(--brand) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
              <UIcon name="i-lucide-gavel" class="text-2xl" />
            </div>
            <h3 class="text-xl font-bold text-slate-900 mb-3">Civil Litigation</h3>
            <p class="text-slate-600 leading-relaxed">
              Representation in civil courts for property disputes, family matters, and contract disagreements.
            </p>
          </div>

          <!-- Corporate -->
          <div class="group p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
            <div class="size-14 bg-blue-50 text-(--brand) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
              <UIcon name="i-lucide-briefcase" class="text-2xl" />
            </div>
            <h3 class="text-xl font-bold text-slate-900 mb-3">Corporate Advisory</h3>
            <p class="text-slate-600 leading-relaxed">
              Providing businesses with legal frameworks for operations, compliance, and partnership agreements.
            </p>
          </div>

          <!-- Documentation -->
          <div class="group p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
            <div class="size-14 bg-blue-50 text-(--brand) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
              <UIcon name="i-lucide-file-text" class="text-2xl" />
            </div>
            <h3 class="text-xl font-bold text-slate-900 mb-3">Legal Drafting</h3>
            <p class="text-slate-600 leading-relaxed">
              Professional drafting of deeds, notices, and legal instruments to ensure your interests are protected.
            </p>
          </div>
        </div>
      </section>

      <!-- Hours & FAQ Section -->
      <section id="hours" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
            <div class="flex items-center gap-3 mb-8">
              <UIcon name="i-lucide-clock" class="text-2xl text-(--brand)" />
              <h2 class="text-2xl font-bold text-slate-900">Office Hours</h2>
            </div>
            <div class="space-y-4">
              <div 
                v-for="(hours, day) in b?.open_hours" 
                :key="day"
                class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                :class="{ 'text-(--brand) font-bold bg-blue-50/50 -mx-2 px-2 rounded': today === day }"
              >
                <span class="text-slate-600">{{ day }}</span>
                <span class="text-slate-900">{{ formatDayHours(hours) }}</span>
              </div>
            </div>
            <div class="mt-8 p-4 bg-blue-50 rounded-xl text-sm text-(--brand-ink) flex gap-3">
              <UIcon name="i-lucide-info" class="shrink-0 mt-0.5 text-lg" />
              <p>We recommend arriving before 2:30 PM for initial consultations to ensure sufficient time for review.</p>
            </div>
          </div>

          <!-- FAQ -->
          <div>
            <h2 class="text-2xl font-bold text-slate-900 mb-8">Common Questions</h2>
            <UAccordion 
              :items="faqItems" 
              class="border-none"
              :ui="{ 
                item: { padding: 'pb-6 pt-2 text-slate-600 text-lg' },
                trigger: { padding: 'py-4 text-slate-900 font-semibold text-lg' }
              }"
            />
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="contact" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-16 text-center">
          <h2 class="text-3xl md:text-5xl font-bold text-slate-900 mb-4">Contact Our Chamber</h2>
          <p class="text-lg text-slate-500 max-w-xl mx-auto">
            Discuss your legal requirements with our professional team. Visit us in Lahore Cantt or send an enquiry.
          </p>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-12 gap-12">
          <!-- Form -->
          <div class="lg:col-span-7 bg-slate-50 p-8 sm:p-10 rounded-3xl">
            <h3 class="text-2xl font-bold text-slate-900 mb-6">Send an Enquiry</h3>
            
            <form @submit.prevent="handleContactSubmit" class="space-y-6">
              <!-- Honeypot -->
              <input v-model="contactForm.website" type="text" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
              
              <div class="grid sm:grid-cols-2 gap-6">
                <div class="space-y-2">
                  <label for="name" class="block text-sm font-semibold text-slate-700">Full Name *</label>
                  <input 
                    id="name" 
                    v-model="contactForm.name" 
                    type="text" 
                    required 
                    maxlength="100"
                    placeholder="Enter your name"
                    class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 outline-none focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all"
                  />
                </div>
                <div class="space-y-2">
                  <label for="email" class="block text-sm font-semibold text-slate-700">Email Address *</label>
                  <input 
                    id="email" 
                    v-model="contactForm.email" 
                    type="email" 
                    required 
                    maxlength="254"
                    placeholder="name@example.com"
                    class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 outline-none focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all"
                  />
                </div>
              </div>

              <div class="space-y-2">
                <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                <input 
                  id="phone" 
                  v-model="contactForm.phone" 
                  type="tel" 
                  maxlength="30"
                  placeholder="+92 XXX XXXXXXX"
                  class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 outline-none focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all"
                />
              </div>

              <div class="space-y-2">
                <label for="message" class="block text-sm font-semibold text-slate-700">Message *</label>
                <textarea 
                  id="message" 
                  v-model="contactForm.message" 
                  required 
                  rows="5"
                  maxlength="2000"
                  placeholder="Describe your legal enquiry briefly..."
                  class="w-full bg-white border border-slate-200 rounded-xl px-4 py-3 outline-none focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) transition-all resize-none"
                ></textarea>
              </div>

              <div class="flex flex-col gap-4">
                <UButton 
                  type="submit" 
                  size="xl" 
                  block
                  :loading="formStatus === 'sending'"
                  :disabled="formStatus === 'sending'"
                  class="bg-(--brand) text-white font-bold py-4 rounded-xl shadow-md hover:shadow-lg"
                >
                  Prepare Enquiry Email
                </UButton>
                <p class="text-xs text-slate-500 text-center">
                  This form opens your email application with your message ready to send.
                </p>
              </div>

              <Transition name="fade">
                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-700 flex gap-3" aria-live="polite">
                  <UIcon name="i-lucide-check-circle" class="shrink-0 mt-0.5 text-lg" />
                  <div>
                    <p class="font-bold">Email Prepared</p>
                    <p class="text-sm">Your email application should have opened. If it did not, please email us directly at {{ b?.emails?.[0] || 'info@gzlegalnexus.example' }}.</p>
                  </div>
                </div>
              </Transition>
            </form>
          </div>

          <!-- Contact Details -->
          <div class="lg:col-span-5 space-y-8">
            <div>
              <h3 class="text-xl font-bold text-slate-900 mb-6">Contact Information</h3>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="size-12 bg-slate-50 text-(--brand) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-xl" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-500 font-medium">Call Us</p>
                    <a :href="`tel:${b?.phone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ b?.phone }}</a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 bg-slate-50 text-(--brand) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-xl" />
                  </div>
                  <div>
                    <p class="text-sm text-slate-500 font-medium">Our Chamber</p>
                    <p class="text-lg font-bold text-slate-900 leading-tight">
                      {{ b?.address }}
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-64 md:h-80 w-full rounded-2xl overflow-hidden border border-slate-100 shadow-sm relative">
              <!-- Maps Embed Fallback -->
              <iframe
                class="w-full h-full border-0"
                frameborder="0" 
                scrolling="no" 
                marginheight="0" 
                marginwidth="0" 
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${encodeURIComponent(b?.address)}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
              ></iframe>
            </div>
            <UButton 
              block 
              variant="soft" 
              size="lg" 
              icon="i-lucide-navigation"
              :to="b?.link || `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address)}`"
              target="_blank"
              class="rounded-xl"
            >
              Get Directions to Tufail Market
            </UButton>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 border-b border-slate-800 pb-12 mb-10">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12">
          <div class="space-y-4">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="text-white text-lg" />
              </div>
              <span class="font-bold text-xl tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed">
              A dedicated law firm in Lahore providing professional legal advocacy and representation to clients across Pakistan. Based at the prestigious Tufail Market near Cantt courts.
            </p>
          </div>

          <div>
            <h4 class="font-bold mb-4 uppercase tracking-wider text-xs text-slate-500">Navigation</h4>
            <ul class="space-y-2 text-slate-400 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours of Service</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Chamber</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-4 uppercase tracking-wider text-xs text-slate-500">Quick Contact</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand) text-lg shrink-0" />
                <span>{{ b?.phone }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand) text-lg shrink-0" />
                <span>{{ b?.address }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-4 uppercase tracking-wider text-xs text-slate-500">Legal</h4>
            <p class="text-slate-400 text-sm">
              All legal consultations are subject to professional confidentiality. Representation is provided under the legal framework of Pakistan.
            </p>
          </div>
        </div>
      </div>
      
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm">
        <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
        <div class="flex gap-6">
          <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
          <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-100 p-3 pb-[calc(12px+env(safe-area-inset-bottom))] shadow-[0_-4px_20px_rgba(0,0,0,0.05)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton 
          block
          size="lg"
          icon="i-lucide-phone"
          class="bg-(--brand) text-white font-bold rounded-xl"
          :to="`tel:${b?.phone}`"
        >
          Call Firm
        </UButton>
        <UButton 
          block
          size="lg"
          variant="soft"
          icon="i-lucide-navigation"
          class="bg-slate-100 text-slate-900 font-bold rounded-xl"
          to="#contact"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

/* Custom Typography */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Inter:wght@400;500;600;700&display=swap');

h1, h2:not(.sr-only), .font-serif {
  font-family: 'Playfair Display', serif;
}

body {
  font-family: 'Inter', sans-serif;
}
</style>
</template>
