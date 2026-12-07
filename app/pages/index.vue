<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  definePageMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebSite, 
  defineWebPage,
  defineOgImage 
} from '#imports'

/**
 * TECHNICAL REQUIREMENTS: Nuxt 4, Vue 3, Nuxt UI, Tailwind CSS v4.
 * SSR Safe: No direct window/document access.
 * Null Safety: Extensive optional chaining.
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null,
  onResponseError: async () => {
    // Fallback for different environment paths
    const { data } = await useFetch('api/info.json')
    if (data.value) liveData.value = data.value
  }
})

// Single data source for the business facts
const b = computed(() => liveData.value || {})

// Formatting Helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const cleaned = val.trim().replace(/\s+/g, ' ')
  return cleaned.toLowerCase() === 'n/a' ? '' : cleaned
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const businessTitle = computed(() => cleanString(b.value?.title) || 'Huzaifa Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const businessEmail = computed(() => safeArray<string>(b.value?.emails)?.[0] || '')
const addressStr = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')

// SEO & Metadata
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const seoTitle = `${businessTitle.value} | ${businessCategory.value} in ${city.value}`
const seoDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc.slice(0, 160)
  return `Visit ${businessTitle.value}, your trusted ${businessCategory.value} in ${city.value}. Professional dental care services located at ${addressStr.value || 'Karachi'}.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription.value,
  ogTitle: seoTitle,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription.value
})

// Local Business Schema
useSchemaOrg([
  defineWebSite({
    name: businessTitle.value
  }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    } : undefined,
    telephone: phoneNumber.value,
    url: b.value?.web_site || undefined,
    image: b.value?.thumbnail || undefined,
    priceRange: b.value?.price_range || undefined
  })
])

// Mandatory Open Graph Images (Nuxt SEO)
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

// State Management
const isMenuOpen = ref(false)
const isMounted = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const errors = ref({
  name: '',
  email: '',
  message: ''
})

onMounted(() => {
  isMounted.value = true
  
  // Close menu on ESC
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Form Logic
const validateForm = () => {
  let valid = true
  errors.value = { name: '', email: '', message: '' }

  if (!form.value.name.trim()) {
    errors.value.name = 'Name is required'
    valid = false
  }
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) {
    errors.value.email = 'Valid email is required'
    valid = false
  }
  if (!form.value.message.trim()) {
    errors.value.message = 'Message is required'
    valid = false
  }

  return valid
}

const handleContact = () => {
  if (form.value.website) {
    // Honeypot triggered
    contactStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  contactStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const recipient = businessEmail.value || 'info@example.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    contactStatus.value = 'success'
  } catch (e) {
    contactStatus.value = 'error'
  }
}

// Navigation items
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Dental Services (Inferred from category)
const dentalServices = [
  { title: 'General Dentistry', description: 'Comprehensive check-ups, cleanings, and preventive care for all ages.' },
  { title: 'Restorative Care', description: 'Fillings, crowns, and bridges to restore the health and function of your smile.' },
  { title: 'Emergency Treatment', description: 'Prompt care for dental pain, injuries, or urgent oral health issues.' }
]

// Directions Link
const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  if (addressStr.value) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addressStr.value)}`
  return null
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900" 
       style="--brand: #0f766e; --brand-dark: #0d9488; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Accessibility Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:border-2 focus:border-(--brand) focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center shrink-0">
            <UIcon name="i-lucide-stethoscope" class="size-6 text-white" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 hidden sm:block">{{ businessTitle }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" color="neutral" variant="solid" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6">
            Call Clinic
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-none focus:ring-2 focus:ring-(--brand) rounded-md"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          @click="toggleMenu"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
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
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="block text-lg font-medium text-slate-700 hover:text-(--brand-ink)">
              {{ link.name }}
            </a>
            <div v-if="phoneNumber" class="pt-4 border-t border-slate-100">
              <a :href="`tel:${phoneNumber}`" class="flex items-center justify-center gap-2 w-full py-3 bg-(--brand) text-white rounded-lg font-bold">
                <UIcon name="i-lucide-phone" class="size-5" />
                {{ phoneNumber }}
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 xl:col-span-6 text-center lg:text-left">
              <UBadge variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink) font-semibold px-3 py-1 rounded-full border border-teal-100">
                Professional Dental Care
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance">
                Your Health, Our Priority at <span class="text-(--brand-ink)">{{ businessTitle }}</span>
              </h1>
              <p class="mt-6 text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Experience expert dental services tailored to your needs. Located in {{ city }}, we are dedicated to providing the Karachi community with professional oral healthcare.
              </p>
              
              <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8 py-4 rounded-xl shadow-lg shadow-teal-700/20 flex items-center justify-center gap-2">
                  <UIcon name="i-lucide-calendar-plus" class="size-5" />
                  Contact for Appointment
                </UButton>
                <UButton v-if="directionsUrl" :to="directionsUrl" target="_blank" variant="outline" size="xl" color="neutral" class="font-bold px-8 py-4 rounded-xl flex items-center justify-center gap-2 border-2">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                  Get Directions
                </UButton>
              </div>

              <!-- Social Proof / Trust -->
              <div class="mt-10 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 3" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-100 flex items-center justify-center text-slate-400">
                    <UIcon name="i-lucide-user" class="size-6" />
                  </div>
                </div>
                <div class="text-sm text-slate-500 font-medium">
                  Trusted by patients in Landhi Town
                </div>
              </div>
            </div>

            <!-- Hero Image (SVG Decorative as fallback for missing images) -->
            <div class="mt-12 lg:mt-0 lg:col-span-5 xl:col-span-6 flex justify-center relative">
              <div class="relative size-full max-w-lg aspect-square bg-linear-to-br from-teal-50 to-white rounded-3xl overflow-hidden border border-teal-100 flex items-center justify-center shadow-2xl">
                 <UIcon name="i-lucide-smile" class="size-48 text-teal-200/50 absolute" />
                 <div class="z-10 text-center p-8">
                    <UIcon name="i-lucide-heart-pulse" class="size-16 text-(--brand) mb-6 mx-auto" />
                    <h2 class="text-2xl font-bold text-(--brand-ink)">Dental Excellence</h2>
                    <p class="mt-2 text-slate-500">Quality care in Karachi</p>
                 </div>
                 <!-- Decorative elements -->
                 <div class="absolute -top-12 -right-12 size-48 bg-(--brand-soft) rounded-full blur-3xl opacity-50"></div>
                 <div class="absolute -bottom-12 -left-12 size-48 bg-teal-200 rounded-full blur-3xl opacity-30"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center p-4">
              <UIcon name="i-lucide-activity" class="size-8 text-(--brand) mb-3" />
              <div class="text-2xl font-bold text-slate-900">{{ businessCategory }}</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Specialization</div>
            </div>
            <div class="flex flex-col items-center text-center p-4 border-l border-slate-200">
              <UIcon name="i-lucide-navigation" class="size-8 text-(--brand) mb-3" />
              <div class="text-2xl font-bold text-slate-900">{{ city }}</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Location</div>
            </div>
            <div class="flex flex-col items-center text-center p-4 border-l border-slate-200">
              <UIcon name="i-lucide-credit-card" class="size-8 text-(--brand) mb-3" />
              <div class="text-2xl font-bold text-slate-900">Contact Us</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Availability</div>
            </div>
            <div v-if="phoneNumber" class="flex flex-col items-center text-center p-4 border-l border-slate-200">
              <UIcon name="i-lucide-phone-forwarded" class="size-8 text-(--brand) mb-3" />
              <div class="text-2xl font-bold text-slate-900">Direct Care</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">Support</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-8">About the Clinic</h2>
            <div class="prose prose-lg prose-teal mx-auto text-slate-600">
              <p v-if="b.description">{{ b.description }}</p>
              <p v-else>
                Located in the heart of {{ city }}, <strong>{{ businessTitle }}</strong> is dedicated to serving the residents of Landhi Town and beyond. As a professional {{ businessCategory }} practice, we focus on providing high-quality dental care with a commitment to patient comfort and clinical excellence.
              </p>
              <p class="mt-4">
                Our clinic at {{ addressStr }} is equipped to handle your essential dental needs, from routine examinations to restorative procedures. We understand the importance of a healthy smile and work tirelessly to ensure our community receives the best possible oral health support.
              </p>
            </div>

            <!-- Features Grid -->
            <div class="mt-16 grid grid-cols-1 sm:grid-cols-3 gap-8">
              <div class="p-6 bg-white rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
                <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mx-auto mb-4">
                  <UIcon name="i-lucide-check-circle" class="size-6" />
                </div>
                <h3 class="font-bold text-slate-900">Professional</h3>
                <p class="text-sm text-slate-500 mt-2">Expert care from a qualified Karachi dentist.</p>
              </div>
              <div class="p-6 bg-white rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
                <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mx-auto mb-4">
                  <UIcon name="i-lucide-home" class="size-6" />
                </div>
                <h3 class="font-bold text-slate-900">Local</h3>
                <p class="text-sm text-slate-500 mt-2">Proudly serving the Landhi Town community.</p>
              </div>
              <div class="p-6 bg-white rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
                <div class="size-12 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mx-auto mb-4">
                  <UIcon name="i-lucide-shield-check" class="size-6" />
                </div>
                <h3 class="font-bold text-slate-900">Trustworthy</h3>
                <p class="text-sm text-slate-500 mt-2">Safe, clinical environment for your dental health.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-slate-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="absolute top-0 right-0 p-12 opacity-10">
          <UIcon name="i-lucide-stethoscope" class="size-96" />
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Our Dental Services</h2>
            <p class="mt-4 text-slate-400 max-w-2xl mx-auto">Providing a range of essential oral health services to keep your smile healthy and bright.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="service in dentalServices" :key="service.title" class="bg-slate-800/50 backdrop-blur-sm p-8 rounded-2xl border border-slate-700 hover:border-teal-500 transition-colors group">
              <div class="size-14 bg-(--brand) rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-sparkles" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-slate-400 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <p class="text-teal-400 font-semibold mb-6">Need something specific?</p>
            <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" size="lg" class="bg-white text-(--brand-ink) hover:bg-slate-100 font-bold rounded-full px-10">
              Call to Inquire
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location/Map Section -->
      <section id="location" class="py-20 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-start">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Find Our Clinic</h2>
              <p class="text-slate-600 mb-8">We are conveniently located at {{ addressStr || 'Karachi' }}. Use the map below to find the best route to our dental practice.</p>
              
              <div class="space-y-6">
                <div v-if="addressStr" class="flex gap-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600">{{ addressStr }}</p>
                  </div>
                </div>
                <div v-if="phoneNumber" class="flex gap-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <p class="text-slate-600">{{ phoneNumber }}</p>
                  </div>
                </div>
              </div>

              <div class="mt-10">
                <UButton v-if="directionsUrl" :to="directionsUrl" target="_blank" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold w-full sm:w-auto px-10 py-4 rounded-xl flex items-center justify-center gap-2">
                  <UIcon name="i-lucide-external-link" class="size-5" />
                  Open in Google Maps
                </UButton>
              </div>
            </div>

            <div class="bg-slate-100 rounded-3xl overflow-hidden shadow-inner border border-slate-200 aspect-video lg:aspect-square relative">
              <iframe
                v-if="b.latitude && (b.longitude || b.longtitude)"
                class="absolute inset-0 size-full"
                frameborder="0"
                scrolling="no"
                marginheight="0"
                marginwidth="0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&t=&z=16&ie=UTF8&iwloc=&output=embed`"
                title="Business Location Map"
              ></iframe>
              <div v-else class="flex flex-col items-center justify-center size-full p-8 text-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-16 mb-4 opacity-50" />
                <p>Location details available at our clinic address.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-4xl mx-auto bg-white rounded-3xl shadow-xl overflow-hidden border border-slate-100">
            <div class="grid grid-cols-1 md:grid-cols-5">
              <div class="md:col-span-2 bg-(--brand) p-8 lg:p-12 text-white">
                <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
                <p class="text-teal-100 mb-10">Have questions or want to book an appointment? Send us a message and we'll get back to you.</p>
                
                <div class="space-y-8">
                  <div class="flex items-center gap-4">
                    <UIcon name="i-lucide-message-square" class="size-6 text-teal-200" />
                    <span class="font-medium">Direct Enquiry</span>
                  </div>
                  <div v-if="phoneNumber" class="flex items-center gap-4">
                    <UIcon name="i-lucide-phone" class="size-6 text-teal-200" />
                    <span class="font-medium">{{ phoneNumber }}</span>
                  </div>
                  <div class="flex items-center gap-4">
                    <UIcon name="i-lucide-clock" class="size-6 text-teal-200" />
                    <span class="font-medium">Karachi, Pakistan</span>
                  </div>
                </div>
              </div>

              <div class="md:col-span-3 p-8 lg:p-12">
                <div v-if="contactStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center py-12" aria-live="polite">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <h3 class="text-2xl font-bold text-slate-900 mb-4">Email App Opened</h3>
                  <p class="text-slate-600 max-w-xs mx-auto">Your default email application should have opened with your enquiry ready. Please click send in your app to complete the process.</p>
                  <UButton @click="contactStatus = 'idle'" variant="link" class="mt-8 text-(--brand-ink) font-bold">Send another message</UButton>
                </div>

                <form v-else @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="name"
                        v-model="form.name"
                        type="text"
                        required
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 bg-slate-50 border-2 border-transparent focus:border-(--brand) focus:bg-white rounded-xl outline-hidden transition-all"
                        :aria-invalid="!!errors.name"
                        :aria-describedby="errors.name ? 'name-error' : undefined"
                      />
                      <p v-if="errors.name" id="name-error" class="text-xs text-red-500 font-medium">{{ errors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email"
                        v-model="form.email"
                        type="email"
                        required
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 bg-slate-50 border-2 border-transparent focus:border-(--brand) focus:bg-white rounded-xl outline-hidden transition-all"
                        :aria-invalid="!!errors.email"
                        :aria-describedby="errors.email ? 'email-error' : undefined"
                      />
                      <p v-if="errors.email" id="email-error" class="text-xs text-red-500 font-medium">{{ errors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      placeholder="+92..."
                      class="w-full px-4 py-3 bg-slate-50 border-2 border-transparent focus:border-(--brand) focus:bg-white rounded-xl outline-hidden transition-all"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-bold text-slate-700">How can we help? *</label>
                    <textarea 
                      id="message"
                      v-model="form.message"
                      required
                      maxlength="2000"
                      rows="4"
                      placeholder="Tell us about your dental concerns..."
                      class="w-full px-4 py-3 bg-slate-50 border-2 border-transparent focus:border-(--brand) focus:bg-white rounded-xl outline-hidden transition-all resize-none"
                      :aria-invalid="!!errors.message"
                      :aria-describedby="errors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="errors.message" id="message-error" class="text-xs text-red-500 font-medium">{{ errors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit" 
                      :disabled="contactStatus === 'sending'"
                      class="w-full py-4 bg-(--brand) hover:bg-(--brand-dark) disabled:bg-slate-400 text-white font-bold rounded-xl shadow-lg transition-all flex items-center justify-center gap-2 group"
                    >
                      <UIcon :name="contactStatus === 'sending' ? 'i-lucide-loader-2' : 'i-lucide-send'" class="size-5 group-hover:translate-x-1 transition-transform" :class="{ 'animate-spin': contactStatus === 'sending' }" />
                      {{ contactStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                    </button>
                    <p class="mt-4 text-center text-xs text-slate-400 font-medium">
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
    <footer class="bg-white border-t border-slate-100 pt-16 pb-8 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-5 text-white" />
              </div>
              <span class="font-bold text-lg tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-500 max-w-sm mb-6">Dedicated to professional dental healthcare and community service in {{ city }}, Landhi Town.</p>
            <div v-if="phoneNumber" class="text-xl font-bold text-(--brand-ink)">{{ phoneNumber }}</div>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-xs">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-500 hover:text-(--brand-ink) transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-xs">Clinic Info</h4>
            <ul class="space-y-4 text-slate-500">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-300" />
                <span>{{ addressStr }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-info" class="size-5 shrink-0 text-slate-300" />
                <span>Karachi, Pakistan</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-sm text-slate-400">© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
             <a v-if="directionsUrl" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-(--brand-ink) transition-colors">
               <UIcon name="i-lucide-map" class="size-5" />
               <span class="sr-only">Maps</span>
             </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 shadow-[0_-8px_30px_rgb(0,0,0,0.12)] px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3 translate-y-0 transition-transform">
      <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="flex-1 bg-(--brand) text-white font-bold h-12 rounded-xl flex items-center justify-center gap-2">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Clinic
      </a>
      <a v-if="directionsUrl" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex-1 bg-slate-900 text-white font-bold h-12 rounded-xl flex items-center justify-center gap-2">
        <UIcon name="i-lucide-map-pin" class="size-5" />
        Directions
      </a>
    </div>
  </div>
</template>

<style>
/* Base Transitions */
.v-enter-active, .v-leave-active {
  transition: opacity 0.3s ease;
}
.v-enter-from, .v-leave-to {
  opacity: 0;
}

/* Reduced Motion Support */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Typography Enhancements */
h1, h2, h3, h4 {
  text-wrap: balance;
}
p {
  text-wrap: pretty;
}
</style>
