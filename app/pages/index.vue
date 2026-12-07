<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => `${b.value?.title || 'Dental Clinic'} | Dental Clinic in ${b.value?.complete_address?.city || 'Karachi'}`)
const description = computed(() => `Visit ${b.value?.title || 'our dental clinic'} in ${b.value?.complete_address?.borough || b.value?.complete_address?.city || 'Karachi'}. Quality dental care for your family.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: title.value
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// State
const mobileMenuOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Helpers
function cleanString(val: unknown) { return typeof val === 'string' ? val.trim() : '' }

// Form Submission
function submitForm() {
  if (form.value.website) return // Honeypot
  if (!form.value.name || !form.value.email || !form.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}

// Navigation Items
const navItems = [
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 [--brand:#006d77] [--brand-dark:#004f56] [--brand-soft:#e0f7f9] [--brand-ink:#004f56]">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-(--brand-ink)">{{ b?.title }}</a>
        <div class="hidden md:flex gap-8 items-center">
          <a v-for="item in navItems" :key="item.href" :href="item.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ item.label }}</a>
          <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-5 py-2 rounded-full text-sm font-semibold hover:bg-(--brand-dark) transition">Call Now</a>
        </div>
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main>
      <section id="top" class="py-20 md:py-32 px-4 text-center">
        <h1 class="text-5xl md:text-6xl font-extrabold text-balance mb-6">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Providing professional dental care services in {{ b?.complete_address?.borough || b?.complete_address?.city }}.</p>
        <div class="flex gap-4 justify-center">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-full font-semibold hover:bg-(--brand-dark)">Book Appointment</a>
          <a :href="b?.link" target="_blank" class="bg-(--brand-soft) text-(--brand-ink) px-8 py-3 rounded-full font-semibold">Get Directions</a>
        </div>
      </section>

      <section id="about" class="py-20 px-4 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto">
          <h2 class="text-3xl font-bold mb-8">About Us</h2>
          <p class="text-lg leading-relaxed text-gray-700">Located in the heart of {{ b?.complete_address?.borough || b?.complete_address?.city }}, {{ b?.title }} offers comprehensive dental services. Our clinic is dedicated to maintaining high standards of oral hygiene and professional patient care.</p>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4 max-w-4xl mx-auto">
        <h2 class="text-3xl font-bold mb-10">Selected reviews</h2>
        <div class="grid md:grid-cols-2 gap-6">
          <div v-for="rev in (b?.user_reviews || []).slice(0, 4)" :key="rev.review_id" class="p-6 border border-gray-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
              <div>
                <p class="font-semibold">{{ rev.Name }}</p>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 text-sm italic">"{{ rev.text_original || rev.Description }}"</p>
          </div>
        </div>
      </section>

      <section id="location" class="py-20 px-4 bg-gray-50">
        <div class="max-w-4xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Location</h2>
            <p class="text-lg mb-2">{{ b?.address }}</p>
            <p class="text-(--brand-ink) font-semibold mb-6">{{ b?.phone }}</p>
            <a :href="b?.link" target="_blank" class="inline-flex items-center gap-2 text-(--brand-ink) font-bold hover:underline">
              View on Google Maps <UIcon name="i-lucide-external-link" />
            </a>
          </div>
          <div class="h-64 bg-gray-200 rounded-xl overflow-hidden">
            <iframe :src="`https://www.google.com/maps/embed/v1/place?key=YOUR_API_KEY&q=${encodeURIComponent(b?.address || '')}`" width="100%" height="100%" frameborder="0" loading="lazy" />
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 max-w-2xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">Contact Us</h2>
        <form @submit.prevent="submitForm" class="space-y-4">
          <input type="text" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" />
          <div>
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="form.name" required class="w-full p-3 border border-gray-300 rounded-lg" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input type="email" v-model="form.email" required class="w-full p-3 border border-gray-300 rounded-lg" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="form.message" required rows="4" class="w-full p-3 border border-gray-300 rounded-lg"></textarea>
          </div>
          <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-lg font-bold hover:bg-(--brand-dark)">Send Enquiry</button>
          <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
        </form>
        <div v-if="status === 'success'" class="mt-4 p-4 bg-green-50 text-green-800 rounded-lg text-sm text-center">
          Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || b?.phone }}.
        </div>
      </section>
    </main>

    <footer class="py-10 bg-gray-900 text-gray-400 text-center text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-gray-200 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-gray-100 py-3 text-center rounded-lg font-bold">Call</a>
      <a :href="b?.link" target="_blank" class="flex-1 bg-(--brand) text-white py-3 text-center rounded-lg font-bold">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
