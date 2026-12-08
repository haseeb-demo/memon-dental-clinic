<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness,
  defineWebPage,
  defineWebSite
} from '#imports'

/**
 * Technical Requirements & Meta
 */
definePageMeta({
  colorMode: 'light'
})

// Business Data Source
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

// Normalization Helpers
const clean = (v: any) => (typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : '')
const isValidStr = (v: any) => typeof v === 'string' && v.trim().length > 0 && v.toLowerCase() !== 'n/a'
const safeArr = (v: any) => (Array.isArray(v) ? v : [])
const safeNum = (v: any) => {
  const n = Number(v)
  return Number.isFinite(n) ? n : null
}

const b = computed(() => {
  const d = info.value || {}
  return {
    title: clean(d.title) || 'Memon Dental Clinic',
    category: clean(d.category) || 'Dental clinic',
    categories: safeArr(d.categories).map(clean).filter(Boolean),
    address: clean(d.address),
    phone: clean(d.phone),
    rating: safeNum(d.review_rating),
    reviewCount: safeNum(d.review_count),
    reviews: safeArr(d.user_reviews),
    hours: d.open_hours || {},
    lat: safeNum(d.latitude),
    lng: safeNum(d.longitude ?? d.longtitude),
    city: clean(d.complete_address?.city) || 'Karachi',
    borough: clean(d.complete_address?.borough),
    website: clean(d.web_site),
    email: safeArr(d.emails)[0] || '',
    images: safeArr(d.images).filter(isValidStr),
    googleMapsLink: clean(d.link)
  }
})

/**
 * SEO & OG Metadata
 */
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const pageDesc = `Experience professional dental care at ${b.value.title} in ${b.value.borough || b.value.city}. Open late until 1:30 AM daily. Rated ${b.value.rating}/5 by our patients.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressCountry: 'PK'
    },
    geo: b.value.lat && b.value.lng ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    openingHoursSpecification: Object.entries(b.value.hours).map(([day, times]: [string, any]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: safeArr(times)[0]?.split('–')[0]?.trim(),
      closes: safeArr(times)[0]?.split('–')[1]?.trim()
    })),
    aggregateRating: b.value.rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

/**
 * UI State
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.ref = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = computed(() => {
  const links = [
    { name: 'About', href: '#about' },
    { name: 'Reviews', href: '#reviews' },
    { name: 'Hours', href: '#hours' },
    { name: 'Location', href: '#location' },
    { name: 'Contact', href: '#contact' }
  ]
  return links
})

const handleContact = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  // Primary email from data or fallback
  const recipient = b.value.email || 'memondentalclinic@example.com'
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

/**
 * Visual Assets
 */
const customerPhotos = computed(() => {
  const photos: string[] = []
  b.value.reviews.forEach(r => {
    if (Array.isArray(r.Images)) {
      r.Images.forEach((img: string) => {
        if (isValidStr(img) && !photos.includes(img)) photos.push(img)
      })
    }
  })
  return photos.slice(0, 9)
})
</script>

<template>
  <div 
    class="min-h-screen bg-white font-sans text-slate-900 selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:items-center md:gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.name" 
            :href="link.href"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)"
          >
            {{ link.name }}
          </a>
          <UButton 
            v-if="b.phone"
            :to="`tel:${b.phone}`"
            color="primary"
            class="bg-(--brand) hover:bg-(--brand-dark) motion-safe:transition-all"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="inline-flex size-10 items-center justify-center rounded-md text-slate-600 md:hidden"
          @click="isMenuOpen = !isMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-[-10px] opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-[-10px] opacity-0"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="absolute inset-x-0 top-16 z-30 border-b border-slate-100 bg-white p-4 shadow-xl md:hidden"
        >
          <div class="flex flex-col gap-2">
            <a 
              v-for="link in navLinks" 
              :key="link.name" 
              :href="link.href"
              @click="isMenuOpen = false"
              class="rounded-lg px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 active:bg-slate-100"
            >
              {{ link.name }}
            </a>
            <div class="mt-2 border-t border-slate-100 pt-4">
              <UButton 
                v-if="b.phone"
                :to="`tel:${b.phone}`"
                block
                size="lg"
                class="bg-(--brand) hover:bg-(--brand-dark)"
              >
                Call Clinic
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="max-w-2xl">
              <UBadge 
                v-if="b.category"
                color="primary" 
                variant="subtle" 
                class="mb-6 rounded-full bg-(--brand-soft) px-4 py-1 text-(--brand-ink)"
              >
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl text-pretty">
                {{ b.title }}
              </h1>
              <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
                Professional dental care for the residents of {{ b.borough || 'Korangi' }}. 
                Providing expert treatments including tooth cleaning and general dentistry, 
                led by experienced practitioners in a modern environment.
              </p>
              
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton 
                  v-if="b.phone"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="rounded-full bg-(--brand) px-8 hover:bg-(--brand-dark) shadow-lg shadow-teal-500/20"
                >
                  <template #leading>
                    <UIcon name="i-lucide-phone" />
                  </template>
                  Book Appointment
                </UButton>
                <UButton 
                  v-if="b.googleMapsLink"
                  :to="b.googleMapsLink"
                  target="_blank"
                  variant="outline"
                  size="xl"
                  class="rounded-full border-slate-200 text-slate-700 hover:bg-slate-50"
                >
                  Get Directions
                </UButton>
              </div>

              <!-- Rating highlight -->
              <div v-if="b.rating" class="mt-10 flex items-center gap-4">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-medium text-slate-900">
                  {{ b.rating }} / 5 rating from {{ b.reviewCount }} happy patients
                </span>
              </div>
            </div>

            <!-- Hero Visual -->
            <div class="relative lg:ml-auto">
              <div class="relative overflow-hidden rounded-3xl bg-slate-100 shadow-2xl ring-1 ring-slate-200 aspect-4/3 flex items-center justify-center">
                <!-- Abstract Medical Pattern fallback -->
                <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" class="absolute inset-0 size-full text-teal-500/5 opacity-50">
                  <path fill="currentColor" d="M45,-76.3C58.3,-69.1,69.1,-58.3,77.5,-45.5C85.8,-32.8,91.7,-18.1,91.8,-3.2C91.9,11.7,86.2,26.8,77.4,40C68.6,53.2,56.7,64.5,43,72.4C29.3,80.3,13.8,84.8,-1.5,87.4C-16.7,89.9,-33.5,90.4,-47.9,84.1C-62.3,77.7,-74.3,64.4,-82.1,49.2C-89.9,34,-93.4,17,-93.6,-0.1C-93.7,-17.2,-90.4,-34.4,-81.2,-48.1C-71.9,-61.8,-56.6,-71.9,-41.2,-77.9C-25.7,-83.8,-12.8,-85.7,0.8,-87.1C14.5,-88.4,28.9,-89.2,45,-76.3Z" transform="translate(100 100)" />
                </svg>
                <div class="relative z-10 flex flex-col items-center p-8 text-center">
                  <UIcon name="i-lucide-smile" class="size-24 text-(--brand) opacity-20" />
                  <div class="mt-6 flex flex-col gap-2">
                    <span class="text-lg font-semibold text-slate-800">Your Smile, Our Priority</span>
                    <p class="text-sm text-slate-500 max-w-xs">Professional clinical environment for safe and effective dental care.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Quick Highlights -->
      <section class="border-y border-slate-100 bg-slate-50/50 py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
              <span class="mt-3 block text-sm font-semibold text-slate-900">Late Night Hours</span>
              <span class="text-xs text-slate-500">Open until 1:30 AM daily</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
              <span class="mt-3 block text-sm font-semibold text-slate-900">{{ b.city }}</span>
              <span class="text-xs text-slate-500">{{ b.borough || 'Sector 31D' }}</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-star" class="size-6 text-amber-400" />
              <span class="mt-3 block text-sm font-semibold text-slate-900">5.0 Patient Rating</span>
              <span class="text-xs text-slate-500">6 Verified Reviews</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand)" />
              <span class="mt-3 block text-sm font-semibold text-slate-900">Professional Care</span>
              <span class="text-xs text-slate-500">General Dentistry</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-16">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Expert Care for Your Teeth</h2>
              <div class="mt-6 space-y-4 text-lg text-slate-600">
                <p>
                  At {{ b.title }}, we focus on providing high-quality dental treatments that prioritize patient comfort and long-term oral health. 
                  Our clinic is established in the heart of {{ b.borough || 'Korangi' }} to serve the local community with professional expertise.
                </p>
                <p>
                  Patients frequently highlight the skill of Dr. Iftekhar and the noticeable results of our treatments. 
                  Whether it is routine cleaning or specific dental issues, we aim for excellence in every procedure.
                </p>
              </div>
              <ul class="mt-8 space-y-3">
                <li v-for="item in ['Professional Tooth Cleaning', 'Comprehensive Dental Exams', 'Expert Consultations', 'Late Night Appointments']" :key="item" class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-500 shrink-0" />
                  <span>{{ item }}</span>
                </li>
              </ul>
            </div>
            <div class="mt-12 lg:mt-0 lg:w-1/2">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-8">
                  <div class="overflow-hidden rounded-2xl bg-teal-50 p-6 shadow-xs">
                    <UIcon name="i-lucide-sparkles" class="size-8 text-(--brand)" />
                    <h3 class="mt-4 font-semibold text-slate-900">Modern Hygiene</h3>
                    <p class="mt-2 text-sm text-slate-600">Advanced tools for thorough and painless cleaning results.</p>
                  </div>
                  <div class="overflow-hidden rounded-2xl bg-slate-50 p-6 shadow-xs">
                    <UIcon name="i-lucide-user-check" class="size-8 text-(--brand)" />
                    <h3 class="mt-4 font-semibold text-slate-900">Expert Staff</h3>
                    <p class="mt-2 text-sm text-slate-600">Experienced doctors dedicated to patient well-being.</p>
                  </div>
                </div>
                <div class="space-y-4">
                  <div class="overflow-hidden rounded-2xl bg-slate-50 p-6 shadow-xs">
                    <UIcon name="i-lucide-moon" class="size-8 text-(--brand)" />
                    <h3 class="mt-4 font-semibold text-slate-900">Convenient Hours</h3>
                    <p class="mt-2 text-sm text-slate-600">Available late into the night for busy professionals.</p>
                  </div>
                  <div class="overflow-hidden rounded-2xl bg-teal-50 p-6 shadow-xs">
                    <UIcon name="i-lucide-heart" class="size-8 text-(--brand)" />
                    <h3 class="mt-4 font-semibold text-slate-900">Patient First</h3>
                    <p class="mt-2 text-sm text-slate-600">Caring approach ensuring a comfortable visit for all ages.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="customerPhotos.length >= 3" class="bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900">Gallery</h2>
            <p class="mt-4 text-slate-600">Patient shared moments and clinical insights.</p>
          </div>
          <div class="grid grid-cols-2 gap-4 sm:grid-cols-3 md:gap-6">
            <div v-for="(photo, i) in customerPhotos" :key="i" class="group relative aspect-square overflow-hidden rounded-2xl bg-slate-200">
              <img 
                :src="photo" 
                alt="Clinic photo from patient review" 
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="size-full object-cover transition duration-300 group-hover:scale-105"
                @error="(e: any) => e.target.style.display = 'none'"
              >
              <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent opacity-0 transition duration-300 group-hover:opacity-100" />
            </div>
          </div>
          <p class="mt-6 text-center text-xs text-slate-400">Photos shared by our patients via Google Reviews.</p>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 flex flex-col items-center justify-between gap-6 md:flex-row">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Patient Experiences</h2>
              <p class="mt-4 text-slate-600">Join our community of satisfied patients in Karachi.</p>
            </div>
            <div class="flex items-center gap-6 rounded-2xl border border-slate-100 bg-white p-6 shadow-sm">
              <div class="text-center">
                <span class="block text-4xl font-bold text-slate-900">{{ b.rating || '5.0' }}</span>
                <div class="mt-1 flex items-center justify-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-100" />
              <div class="text-center">
                <span class="block text-xl font-semibold text-slate-900">{{ b.reviewCount || '6' }}</span>
                <span class="text-xs text-slate-500 uppercase tracking-wider">Reviews</span>
              </div>
            </div>
          </div>

          <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="review in b.reviews.slice(0, 6)" 
              :key="review.review_id"
              class="flex flex-col rounded-3xl border border-slate-100 bg-white p-8 shadow-xs transition-shadow hover:shadow-md"
            >
              <div class="flex items-center gap-4">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="md"
                  class="bg-slate-100"
                />
                <div>
                  <span class="block font-semibold text-slate-900">{{ review.Name || 'Patient' }}</span>
                  <span class="text-xs text-slate-500">{{ review.When || 'Recently' }}</span>
                </div>
              </div>
              <div class="mt-4 flex items-center gap-1 text-amber-400">
                <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <blockquote class="mt-6 flex-grow text-slate-600 italic leading-relaxed text-pretty">
                "{{ review.text_original || review.Description || 'Professional care.' }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <!-- Opening Hours -->
            <div class="rounded-3xl bg-white p-8 shadow-sm lg:p-12">
              <div class="flex items-center gap-3 mb-8">
                <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-calendar" class="size-6" />
                </div>
                <h2 class="text-2xl font-bold text-slate-900">Opening Hours</h2>
              </div>
              <div class="space-y-4">
                <div 
                  v-for="(times, day) in b.hours" 
                  :key="day"
                  class="flex items-center justify-between border-b border-slate-50 pb-4 last:border-0"
                  :class="{ 'text-(--brand-ink) font-semibold': day === todayDay }"
                >
                  <span class="text-slate-700">{{ day }}</span>
                  <span class="text-slate-600">
                    {{ safeArr(times).join(', ') || 'Closed' }}
                  </span>
                </div>
              </div>
              <div class="mt-8 rounded-xl bg-teal-50 p-4 text-center">
                <p class="text-sm font-medium text-(--brand-ink)">
                  Late night dental care available until 1:30 AM every day.
                </p>
              </div>
            </div>

            <!-- Map / Location -->
            <div id="location" class="scroll-mt-24 flex flex-col">
              <div class="flex items-center gap-3 mb-8">
                <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <h2 class="text-2xl font-bold text-slate-900">Find Us</h2>
              </div>
              
              <div v-if="b.lat && b.lng" class="relative flex-grow overflow-hidden rounded-3xl bg-slate-200 shadow-sm min-h-80">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY&q=${b.lat},${b.lng}`"
                  v-if="false"
                ></iframe>
                <!-- Simple Fallback Visual since no API key is assumed -->
                <div class="absolute inset-0 flex flex-col items-center justify-center bg-slate-100 p-8 text-center">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300" />
                  <p class="mt-4 text-sm font-medium text-slate-900">{{ b.address }}</p>
                  <UButton 
                    v-if="b.googleMapsLink"
                    :to="b.googleMapsLink"
                    target="_blank"
                    class="mt-6 bg-(--brand)"
                  >
                    Open in Google Maps
                  </UButton>
                </div>
              </div>
              
              <div class="mt-6 flex flex-col gap-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-home" class="mt-1 size-5 text-slate-400" />
                  <span class="text-slate-600">{{ b.address }}</span>
                </div>
                <div v-if="b.phone" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-slate-400" />
                  <a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-(--brand-ink)">{{ b.phone }}</a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Get in Touch</h2>
              <p class="mt-6 text-lg text-slate-600">
                Have questions or want to schedule an appointment? Use the form or contact us directly. 
                Our clinic is ready to help you with your dental needs.
              </p>
              
              <div class="mt-10 space-y-8">
                <div class="flex gap-6">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone-forwarded" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone</h3>
                    <p class="mt-1 text-slate-600">Direct bookings and enquiries.</p>
                    <a v-if="b.phone" :href="`tel:${b.phone}`" class="mt-2 block text-lg font-semibold text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>
                
                <div class="flex gap-6">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-message-square" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Email</h3>
                    <p class="mt-1 text-slate-600">Send us a detailed enquiry.</p>
                    <span class="mt-2 block text-lg font-semibold text-slate-900">{{ b.email || 'memondentalclinic@example.com' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="rounded-3xl border border-slate-100 bg-white p-8 shadow-lg lg:p-10">
              <div v-if="formStatus === 'success'" class="flex flex-col items-center justify-center py-12 text-center">
                <div class="flex size-16 items-center justify-center rounded-full bg-green-100 text-green-600">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h3 class="mt-6 text-xl font-bold text-slate-900">Check Your Email App</h3>
                <p class="mt-4 text-slate-600">Your email application should have opened with your message ready.</p>
                <p class="mt-2 text-sm text-slate-500">If it didn't open, please email us directly at {{ b.email || 'memondentalclinic@example.com' }}</p>
                <UButton @click="formStatus = 'idle'" class="mt-8" variant="ghost">Send Another Message</UButton>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true">
                </div>

                <div class="grid gap-6 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-medium text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="block w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition focus:border-(--brand) focus:bg-white focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-medium text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="block w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition focus:border-(--brand) focus:bg-white focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-medium text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    class="block w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition focus:border-(--brand) focus:bg-white focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
                  >
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-medium text-slate-700">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="block w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 transition focus:border-(--brand) focus:bg-white focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block
                    class="rounded-xl bg-(--brand) py-4 font-bold shadow-lg shadow-teal-500/20 hover:bg-(--brand-dark)"
                  >
                    Send Message
                  </UButton>
                  <p class="mt-4 text-center text-xs text-slate-500">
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
    <footer class="border-t border-slate-100 bg-white py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="flex size-8 items-center justify-center rounded-md bg-(--brand) text-white">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="text-lg font-bold text-slate-900">{{ b.title }}</span>
            </div>
            <p class="text-sm leading-relaxed text-slate-500">
              Professional dental clinic in Karachi providing expert care and hygiene treatments with flexible late-night hours.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900">Navigation</h4>
            <ul class="mt-6 space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="text-sm text-slate-600 transition-colors hover:text-(--brand-ink)">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900">Contact Details</h4>
            <ul class="mt-6 space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="mt-1 size-5 text-slate-400" />
                <span class="text-sm text-slate-600">{{ b.address }}</span>
              </li>
              <li v-if="b.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-slate-400" />
                <a :href="`tel:${b.phone}`" class="text-sm text-slate-600 hover:text-(--brand-ink)">{{ b.phone }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900">Quick Hours</h4>
            <p class="mt-6 text-sm text-slate-600">Open Daily: 3:00 PM – 1:30 AM</p>
            <div v-if="b.googleMapsLink" class="mt-6">
              <UButton :to="b.googleMapsLink" target="_blank" color="white" variant="outline" size="sm">
                View on Google Maps
              </UButton>
            </div>
          </div>
        </div>
        
        <div class="mt-16 flex flex-col items-center justify-between gap-6 border-t border-slate-100 pt-8 md:flex-row">
          <p class="text-xs text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div class="flex gap-4 text-xs text-slate-400">
            <span>Verified Professional Clinic</span>
            <span class="h-4 w-px bg-slate-200" />
            <span>Karachi, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed bottom-0 inset-x-0 z-50 md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="mx-auto flex h-16 max-w-lg items-center gap-2 border-t border-slate-100 bg-white/95 px-4 shadow-2xl backdrop-blur-md">
        <UButton 
          v-if="b.phone"
          :to="`tel:${b.phone}`"
          class="grow bg-(--brand) font-bold"
          size="lg"
        >
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call
        </UButton>
        <UButton 
          v-if="b.googleMapsLink"
          :to="b.googleMapsLink"
          target="_blank"
          class="grow bg-slate-900 font-bold"
          size="lg"
        >
          <template #leading>
            <UIcon name="i-lucide-map" />
          </template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}
</style>
