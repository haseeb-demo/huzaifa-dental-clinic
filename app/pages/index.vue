<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// SEO & Metadata
const title = computed(() => `${b.value?.title || 'Dental Clinic'} | Dentist in Karachi`)
const description = computed(() => `Visit ${b.value?.title || 'our dental clinic'} in Karachi for professional dental care. Located at ${b.value?.complete_address?.street || 'Karachi'}.`)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value,
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Mobile Menu
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => isMobileMenuOpen.value = !isMobileMenuOpen.value

// Contact Form State
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || ''}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

// Design Variables
const cssVars = {
  '--brand': '#0ea5e9',
  '--brand-dark': '#0284c7',
  '--brand-soft': '#f0f9ff',
  '--brand-ink': '#0369a1',
}
</script>

<template>
  <div :style="cssVars" class="min-h-dvh bg-white text-gray-900">
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold text-gray-900">{{ b?.title }}</div>
        
        <div class="hidden md:flex gap-8 items-center">
          <a href="#about" class="text-gray-600 hover:text-(--brand)">About</a>
          <a href="#contact" class="text-gray-600 hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${b?.phone}`" variant="solid" color="sky" class="bg-(--brand)">Call Now</UButton>
        </div>

        <button class="md:hidden p-2" @click="toggleMobileMenu" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="skip">
      <!-- Hero -->
      <section class="py-20 px-4 text-center">
        <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 mb-6 tracking-tight text-balance">
          {{ b?.title }}
        </h1>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl mx-auto">
          Professional dental care in {{ b?.complete_address?.borough || 'Karachi' }}. Committed to your oral health and smile.
        </p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
          <UButton to="#contact" variant="outline" size="xl">Get in touch</UButton>
        </div>
      </section>

      <!-- Highlights -->
      <section id="about" class="py-16 bg-gray-50 px-4">
        <div class="max-w-4xl mx-auto grid md:grid-cols-2 gap-8">
          <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
            <h3 class="font-bold mb-2">Location</h3>
            <p class="text-gray-600">{{ b?.address }}</p>
          </div>
          <div class="p-6 bg-white rounded-xl shadow-sm border border-gray-100">
            <h3 class="font-bold mb-2">Contact</h3>
            <p class="text-gray-600">{{ b?.phone }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 px-4">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Send us a message</h2>
            <p class="text-gray-600 mb-8">
              Have questions or need to schedule an appointment? Fill out the form and we'll get back to you.
            </p>
          </div>

          <form @submit.prevent="submitForm" class="space-y-4">
            <input type="text" v-model="contactForm.name" placeholder="Name" required class="w-full p-3 border rounded-md" />
            <input type="email" v-model="contactForm.email" placeholder="Email" required class="w-full p-3 border rounded-md" />
            <input type="tel" v-model="contactForm.phone" placeholder="Phone (optional)" class="w-full p-3 border rounded-md" />
            <textarea v-model="contactForm.message" placeholder="Message" required class="w-full p-3 border rounded-md h-32"></textarea>
            
            <input type="text" name="website" tabindex="-1" autocomplete="off" class="hidden" aria-hidden="true" />
            
            <button type="submit" class="w-full py-3 bg-(--brand) text-white font-bold rounded-md hover:bg-(--brand-dark)">
              Send Email via App
            </button>
            <p class="text-xs text-gray-500 mt-4 text-center">
              This form opens your email app with your message ready to send.
            </p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 px-4 mt-10">
      <div class="max-w-7xl mx-auto text-center">
        <p class="font-bold text-white mb-2">{{ b?.title }}</p>
        <p class="text-sm">© {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t p-3 pb-[env(safe-area-inset-bottom)] flex gap-2">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton :to="`https://www.google.com/maps/search/?api=1&query=${b?.latitude},${b?.longitude}`" target="_blank" class="flex-1 justify-center bg-gray-800">Map</UButton>
    </div>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";
</style>
