<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const cleanString = (val: unknown): string => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? (val as T[]) : [])
const safeNumber = (val: unknown): number | null => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'Burraq Legal Inc.')
const category = computed(() => cleanString(b.value?.category) || 'Law Firm')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')

// SEO & Head
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  meta: [
    { name: 'description', content: `Professional legal advocacy and consulting services in ${city.value}. Dedicated expertise tailored to your individual needs.` }
  ]
})

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Professional legal advocacy and consulting services in ${city.value}. Dedicated expertise tailored to your individual needs.`,
  ogTitle: businessName.value,
  ogDescription: `Professional legal advocacy and consulting services in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: businessName.value,
  twitterDescription: `Professional legal advocacy and consulting services in ${city.value}.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// UI State
const isMobileMenuOpen = ref(false)
const todayHours = ref<string[] | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayName = days[new Date().getDay()]
  todayHours.value = (b.value?.open_hours as any)?.[todayName] || null
})

// Contact Form Logic
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'success'>('idle')

const submitForm = () => {
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@burraqlegal.pk'}?subject=${encodeURIComponent('Enquiry via Website')}&body=${encodeURIComponent(
    `Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`
  )}`
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e40af; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-(--brand)">{{ businessName }}</a>
        <div class="hidden md:flex gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton to="#contact" label="Get Consultation" class="bg-(--brand) hover:bg-(--brand-dark)" />
      </nav>
    </header>

    <main>
      <section id="hero" class="max-w-7xl mx-auto px-4 py-20 sm:py-32 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <UBadge color="blue" variant="soft" class="mb-4">Professional Legal Counsel</UBadge>
          <h1 class="text-5xl font-extrabold tracking-tight mb-6">{{ businessName }}</h1>
          <p class="text-xl text-gray-600 mb-8 leading-relaxed">Dedicated legal expertise and comprehensive consulting services tailored to your individual needs in Lahore.</p>
          <div class="flex gap-4">
            <UButton to="#contact" label="Contact Us" size="lg" class="bg-(--brand)" />
            <UButton to="#about" variant="outline" label="Learn More" size="lg" />
          </div>
        </div>
        <div class="aspect-video bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand)">
          <UIcon name="i-lucide-gavel" class="size-20" />
        </div>
      </section>

      <section id="about" class="bg-gray-50 py-24">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-8">Committed to Professional Excellence</h2>
          <p class="text-lg text-gray-600 leading-relaxed mb-6">Burraq Legal Inc. is a prestigious firm providing professional advocacy and consulting. Our team of experienced lawyers is dedicated to ensuring client satisfaction through timely representation and tailored legal solutions across various fields of law.</p>
          <p class="text-lg text-gray-600 leading-relaxed">We pride ourselves on our immaculate reputation and commitment to professional communication, making us a reliable choice for individuals and businesses seeking legal assistance in Lahore.</p>
        </div>
      </section>

      <section id="reviews" class="py-24 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews ({{ b?.review_rating }} ★)</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="rev in safeArray(b?.user_reviews).slice(0, 3)" :key="rev.review_id" class="p-6 border rounded-xl shadow-sm bg-white">
            <div class="flex gap-2 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" :class="i <= (rev.Rating || 0) ? 'text-amber-400' : 'text-gray-200'" />
            </div>
            <p class="text-gray-600 italic mb-4 line-clamp-4">"{{ rev.Description }}"</p>
            <p class="font-bold text-sm">— {{ rev.Name }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in touch</h2>
            <p class="text-gray-600 mb-8">Reach out to our professional team for expert legal advice. Fill out the form or use our direct contact information below.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.complete_address?.street }}, {{ city }}</div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-lg space-y-4">
            <input type="hidden" name="website" tabindex="-1" aria-hidden="true" autocomplete="off">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full p-2 border rounded-md h-32" />
            </div>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" label="Open Email App" class="w-full bg-(--brand)" />
            <div v-if="status === 'success'" class="text-sm text-green-600">Your email app should have opened. If not, contact us at info@burraqlegal.pk</div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 text-center text-sm">
      <p class="mb-2 font-bold text-white">{{ businessName }}</p>
      <p>© {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
