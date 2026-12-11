<script setup lang="ts">
import { computed, ref, onMounted } from '#imports'
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg, defineOgImage, useSeoMeta, useHead, useFetch, definePageMeta } from '#imports'

/**
 * ARCHETYPE: Dental Clinic / Medical Professional
 * BRAND IDENTITY: Clinical, Trustworthy, Gentle, Precise
 * ACCENT COLOR: Teal (Healing & Professional)
 */

definePageMeta({
  colorMode: 'light'
})

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Data Source
const b = computed(() => {
  const data = live.value
  if (!data) return null
  return data
})

// 3. Helper Functions & Normalization
const cleanStr = (v: unknown) => (typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : '')
const isValid = (v: unknown) => {
  const s = cleanStr(v)
  return s && s.toLowerCase() !== 'n/a'
}
const safeArr = <T>(v: unknown): T[] => (Array.isArray(v) ? v : [])

const businessName = computed(() => cleanStr(b.value?.title) || 'Dr Ayesha (Oh My Dentist_)')
const category = computed(() => cleanStr(b.value?.category) || 'Dentist')
const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanStr(b.value?.complete_address?.borough) || 'DHA Phase 6')

// 4. SEO & Metadata
useSeoMeta({
  title: `${businessName.value} | Expert Dental Care in ${city.value}`,
  description: `Gentle, painless, and ethical dental treatments by Dr. Ayesha in ${borough.value}, ${city.value}. Specialized in scaling, root canals, and cosmetic dentistry.`,
  ogTitle: `${businessName.value} | 5-Star Rated Dental Clinic`,
  ogDescription: `Visit Oh My Dentist for high-quality, honest dental procedures. Trusted by the ${city.value} community for gentle scaling and expert root canal treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// 5. Schema.org Structured Data
useSchemaOrg([
  defineWebSite({ name: businessName.value }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanStr(b.value?.address),
      addressLocality: city.value,
      postalCode: cleanStr(b.value?.complete_address?.postal_code),
      addressCountry: cleanStr(b.value?.complete_address?.country) || 'PK'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: cleanStr(b.value?.phone),
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 27
    }
  })
])

// 6. Component State
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const isMounted = ref(false)

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// 7. Contact Form Logic
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const validateForm = () => {
  if (!form.value.name.trim()) return 'Name is required'
  if (!form.value.email.trim() || !form.value.email.includes('@')) return 'Valid email is required'
  if (!form.value.message.trim()) return 'Message is required'
  return null
}

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  const error = validateForm()
  if (error) {
    formError.value = error
    return
  }

  if (form.value.website) {
    formStatus.value = 'success' // Silent honeypot trap
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Oh My Dentist Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:${cleanStr(b.value?.phone ? 'ayesha@example.com' : 'info@example.com')}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// 8. Derived Content Lists
const services = computed(() => safeArr<string>(b.value?.categories).map(cat => ({
  title: cat,
  desc: `Professional ${cat.toLowerCase()} services tailored to your specific dental needs.`
})))

const reviews = computed(() => {
  const items = safeArr<any>(b.value?.user_reviews)
  return items.filter(r => r.Rating >= 4 && (r.text_original || r.Description)).slice(0, 6)
})

const attributes = computed(() => {
  const list: string[] = []
  safeArr<any>(b.value?.about).forEach(group => {
    safeArr<any>(group.options).forEach(opt => {
      if (opt.enabled) list.push(opt.name)
    })
  })
  return list
})

// 9. Images (Deduplicated)
const galleryImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  safeArr<string>(b.value?.images).forEach(url => imgs.add(url))
  return Array.from(imgs).slice(0, 9)
})

const stockImages = {
  hero: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop',
  dentist: 'https://images.unsplash.com/photo-1588776814546-1ffce47267a5?q=80&w=800&auto=format&fit=crop',
  care: 'https://images.unsplash.com/photo-1593054366952-4753063f2b60?q=80&w=800&auto=format&fit=crop'
}
</script>

<template>
  <div v-if="b" class="min-h-screen font-sans text-slate-900 selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Header -->
    <header class="fixed top-0 z-50 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex h-20 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <a href="#" class="flex items-center gap-2 text-xl font-bold tracking-tight text-slate-900">
          <span class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white">
            <UIcon name="i-lucide-sparkles" class="size-6" />
          </span>
          <span class="hidden sm:inline">{{ businessName }}</span>
          <span class="sm:hidden">Dr. Ayesha</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">Contact</a>
          <UButton
            v-if="b.phone"
            :to="`tel:${b.phone}`"
            size="lg"
            class="rounded-full bg-(--brand) px-6 font-semibold text-white shadow-md hover:bg-(--brand-dark)"
          >
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="flex size-10 items-center justify-center rounded-md md:hidden"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-label="Toggle Menu"
          :aria-expanded="mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-2 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-2 opacity-0"
      >
        <div v-if="mobileMenuOpen" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-6 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="mobileMenuOpen = false" class="text-lg font-medium">About</a>
            <a href="#services" @click="mobileMenuOpen = false" class="text-lg font-medium">Services</a>
            <a href="#reviews" @click="mobileMenuOpen = false" class="text-lg font-medium">Reviews</a>
            <a href="#contact" @click="mobileMenuOpen = false" class="text-lg font-medium">Contact</a>
            <UButton
              v-if="b.phone"
              :to="`tel:${b.phone}`"
              block
              size="xl"
              class="mt-2 bg-(--brand) text-white"
            >
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main class="pt-20">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-(--brand-soft) py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="text-center lg:text-left">
              <div class="mb-4 inline-flex items-center gap-2 rounded-full bg-white px-4 py-1.5 shadow-sm">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-700">{{ b.review_rating }} Rating ({{ b.review_count }} Reviews)</span>
              </div>
              <h1 class="text-pretty text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                Gentle, Ethical Dental Care in <span class="text-(--brand-ink)">{{ city }}</span>
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-slate-600">
                Experience the highest standards of oral health care with Dr. Ayesha. We specialize in painless treatments, meticulous dental hygiene, and personalized cosmetic dentistry in the heart of {{ borough }}.
              </p>
              <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row lg:justify-start">
                <UButton
                  v-if="b.phone"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="rounded-full bg-(--brand) px-8 font-bold text-white shadow-lg hover:bg-(--brand-dark) w-full sm:w-auto"
                >
                  Book Appointment
                </UButton>
                <UButton
                  variant="ghost"
                  to="#services"
                  size="xl"
                  class="rounded-full px-8 font-bold text-slate-700 hover:bg-white/50 w-full sm:w-auto"
                >
                  Explore Services
                </UButton>
              </div>
            </div>
            <div class="relative lg:block">
              <div class="aspect-square overflow-hidden rounded-3xl bg-slate-200 shadow-2xl">
                <img 
                  :src="b.thumbnail || stockImages.hero" 
                  :alt="businessName"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.src = stockImages.hero"
                />
              </div>
              <!-- Floating Highlight -->
              <div class="absolute -bottom-6 -left-6 rounded-2xl bg-white p-6 shadow-xl hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-full bg-teal-100 text-(--brand)">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Ethical Practice</p>
                    <p class="text-xs text-slate-500">No unnecessary treatments</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-slate-100 bg-white py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">5.0</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Perfect Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">{{ b.review_count }}+</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Happy Patients</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">Painless</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Procedure Focus</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">{{ borough }}</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Local Clinic</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-16 lg:flex-row lg:items-center">
            <div class="lg:w-1/2">
              <h2 class="text-base font-bold tracking-wider text-(--brand) uppercase">Dedicated Care</h2>
              <p class="mt-4 text-4xl font-extrabold tracking-tight text-slate-900">Your Trusted Dentist in Karachi</p>
              <div class="mt-8 space-y-6 text-lg text-slate-600">
                <p>
                  At <strong>Oh My Dentist</strong>, Dr. Ayesha provides more than just dental treatments; she offers a calming and patient-centered experience. Recognized across {{ city }} for her meticulous attention to detail and honest approach, her clinic has become the go-to destination for those seeking ethical and high-quality oral healthcare.
                </p>
                <p>
                  Whether you are visiting for routine scaling or complex root canal surgery, our focus remains on ensuring your comfort. We pride ourselves on creating a painless environment, especially for patients who have previously experienced dental anxiety.
                </p>
                <div v-if="attributes.length > 0" class="flex flex-wrap gap-3 pt-4">
                  <span v-for="attr in attributes" :key="attr" class="inline-flex items-center gap-1.5 rounded-full bg-slate-100 px-4 py-1.5 text-sm font-medium text-slate-700">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-teal-600" />
                    {{ attr }}
                  </span>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2">
              <div class="grid grid-cols-2 gap-4">
                <img :src="stockImages.dentist" alt="Professional dental tools" class="rounded-2xl shadow-lg" loading="lazy" />
                <img :src="stockImages.care" alt="Patient consultation" class="mt-12 rounded-2xl shadow-lg" loading="lazy" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">Specialized Dental Offerings</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-600">
              From preventative hygiene to advanced cosmetic procedures, we offer a comprehensive range of dental services.
            </p>
          </div>

          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in services" :key="service.title" class="group relative rounded-3xl bg-white p-8 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand) group-hover:bg-(--brand) group-hover:text-white">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="mt-4 text-slate-600">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us (Reviews-driven) -->
      <section class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="rounded-3xl bg-(--brand-ink) p-8 text-white sm:p-16">
            <div class="grid gap-12 lg:grid-cols-3">
              <div>
                <h2 class="text-3xl font-bold">Why Our Patients Trust Us</h2>
                <p class="mt-4 text-teal-100/80">
                  Consistently rated 5 stars for our dedication to patient comfort and clinical excellence.
                </p>
              </div>
              <div class="space-y-8 lg:col-span-2">
                <div class="grid gap-8 sm:grid-cols-2">
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-heart" class="size-8 shrink-0 text-teal-400" />
                    <div>
                      <h3 class="font-bold">Gentle & Precise</h3>
                      <p class="mt-1 text-sm text-teal-100/70">Reviewers frequently highlight Dr. Ayesha's gentle hand during scaling and surgeries.</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-smile" class="size-8 shrink-0 text-teal-400" />
                    <div>
                      <h3 class="font-bold">Honest Diagnosis</h3>
                      <p class="mt-1 text-sm text-teal-100/70">We never recommend unnecessary treatments, focusing strictly on your health.</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-message-circle" class="size-8 shrink-0 text-teal-400" />
                    <div>
                      <h3 class="font-bold">Excellent Aftercare</h3>
                      <p class="mt-1 text-sm text-teal-100/70">Detailed instructions and responsiveness to patient concerns post-treatment.</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <UIcon name="i-lucide-zap" class="size-8 shrink-0 text-teal-400" />
                    <div>
                      <h3 class="font-bold">Painless Procedures</h3>
                      <p class="mt-1 text-sm text-teal-100/70">Making dental visits anxiety-free even for complex root canals.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-6 sm:flex-row">
            <div>
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900">Patient Testimonials</h2>
              <p class="mt-2 text-slate-600">Hear from our community of satisfied patients.</p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl border border-slate-100 bg-slate-50 px-6 py-3">
              <span class="text-2xl font-bold text-slate-900">5.0</span>
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium text-slate-500">{{ b.review_count }} Reviews</span>
            </div>
          </div>

          <div class="mt-16 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="rev in reviews" :key="rev.review_id" class="flex flex-col rounded-3xl border border-slate-100 p-8 shadow-sm">
              <div class="mb-6 flex items-center gap-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" :ui="{ rounded: 'rounded-xl' }" />
                <div>
                  <p class="font-bold text-slate-900">{{ rev.Name }}</p>
                  <p class="text-xs text-slate-500">{{ rev.When }}</p>
                </div>
              </div>
              <div class="mb-4 flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <blockquote class="text-sm leading-relaxed text-slate-600 line-clamp-6 italic">
                "{{ rev.text_original || rev.Description }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Location and Hours -->
      <section class="bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold">Visit the Clinic</h2>
              <p class="mt-4 text-slate-400">Conveniently located in DHA Karachi, serving patients with professional dental care.</p>
              
              <div class="mt-12 space-y-8">
                <div class="flex gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-2xl bg-white/10 text-teal-400">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold">Address</h3>
                    <p class="mt-1 text-slate-400">{{ b.address }}</p>
                    <a 
                      v-if="b.link" 
                      :href="b.link" 
                      target="_blank" 
                      rel="noopener noreferrer"
                      class="mt-2 inline-flex items-center gap-1 text-sm font-bold text-teal-400 hover:text-teal-300"
                    >
                      Get Directions <UIcon name="i-lucide-external-link" class="size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-2xl bg-white/10 text-teal-400">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold">Opening Hours</h3>
                    <div class="mt-4 grid grid-cols-1 gap-y-2">
                      <div 
                        v-for="(hours, day) in b.open_hours" 
                        :key="day"
                        class="flex justify-between border-b border-white/5 py-1 text-sm"
                        :class="{ 'font-bold text-teal-400': isMounted && todayDay === day }"
                      >
                        <span class="w-24">{{ day }}</span>
                        <span class="text-slate-400">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="overflow-hidden rounded-3xl bg-slate-800 shadow-2xl">
              <iframe
                v-if="b.latitude && (b.longitude || b.longtitude)"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0; min-height: 450px;"
                :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&hl=en&z=15&output=embed`"
                allowfullscreen
                loading="lazy"
              ></iframe>
              <div v-else class="flex h-full min-h-[450px] flex-col items-center justify-center bg-slate-800 p-8 text-center">
                <UIcon name="i-lucide-map" class="mb-4 size-16 text-slate-700" />
                <p class="text-slate-400">Location map view available at the clinic address in {{ borough }}.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold text-slate-900">Send an Enquiry</h2>
            <p class="mt-4 text-lg text-slate-600">Have a question about a procedure or want to book? Use the form below and we will open your email application.</p>
          </div>

          <form @submit.prevent="handleContactSubmit" class="mt-12 space-y-6">
            <div class="grid gap-6 sm:grid-cols-2">
              <div class="space-y-2">
                <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                <input 
                  v-model="form.name"
                  type="text" 
                  id="name" 
                  required
                  maxlength="100"
                  placeholder="Amna Ansari"
                  class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden transition focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                />
              </div>
              <div class="space-y-2">
                <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                <input 
                  v-model="form.email"
                  type="email" 
                  id="email" 
                  required
                  maxlength="254"
                  placeholder="amna@example.com"
                  class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden transition focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                />
              </div>
            </div>
            
            <div class="space-y-2">
              <label for="phone_input" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
              <input 
                v-model="form.phone"
                type="tel" 
                id="phone_input" 
                maxlength="30"
                placeholder="+92 3XX XXXXXXX"
                class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden transition focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
              />
            </div>

            <!-- Honeypot -->
            <div class="hidden" aria-hidden="true">
              <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
            </div>

            <div class="space-y-2">
              <label for="message" class="text-sm font-bold text-slate-700">Message</label>
              <textarea 
                v-model="form.message"
                id="message" 
                rows="4" 
                required
                maxlength="2000"
                placeholder="I would like to ask about scaling and root canal procedure..."
                class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden transition focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
              ></textarea>
            </div>

            <div class="text-center">
              <p class="mb-4 text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
              <UButton
                type="submit"
                size="xl"
                block
                class="rounded-xl bg-(--brand) font-bold text-white shadow-md hover:bg-(--brand-dark)"
                :loading="formStatus === 'sending'"
              >
                {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
              </UButton>
            </div>

            <Transition
              enter-active-class="transition duration-300 ease-out"
              enter-from-class="scale-95 opacity-0"
              enter-to-class="scale-100 opacity-100"
            >
              <div v-if="formStatus === 'success'" class="mt-6 rounded-2xl bg-emerald-50 p-6 text-center text-emerald-800" role="alert">
                <UIcon name="i-lucide-check-circle" class="mb-2 size-8 text-emerald-600" />
                <p class="font-bold">Email App Opened</p>
                <p class="text-sm">Your email application should have opened. If not, please reach out to us at our clinic number directly.</p>
              </div>
            </Transition>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-100 bg-white py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <a href="#" class="flex items-center gap-2 text-xl font-bold tracking-tight text-slate-900">
              <span class="flex size-8 items-center justify-center rounded bg-(--brand) text-white">
                <UIcon name="i-lucide-sparkles" class="size-5" />
              </span>
              {{ businessName }}
            </a>
            <p class="mt-4 text-sm leading-relaxed text-slate-500">
              Ethical, painless, and professional dental healthcare provider based in DHA Phase 6, Karachi. Committed to excellence in every smile.
            </p>
          </div>
          
          <div>
            <h3 class="text-sm font-bold tracking-wider text-slate-900 uppercase">Quick Links</h3>
            <ul class="mt-4 space-y-2 text-sm text-slate-500">
              <li><a href="#about" class="hover:text-(--brand)">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand)">Treatments</a></li>
              <li><a href="#reviews" class="hover:text-(--brand)">Patient Stories</a></li>
              <li><a href="#contact" class="hover:text-(--brand)">Get in Touch</a></li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold tracking-wider text-slate-900 uppercase">Contact info</h3>
            <ul class="mt-4 space-y-3 text-sm text-slate-500">
              <li v-if="b.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                <a :href="`tel:${b.phone}`" class="hover:text-(--brand)">{{ b.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="mt-0.5 size-4" />
                <span>{{ borough }}, {{ city }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold tracking-wider text-slate-900 uppercase">Clinic Hours</h3>
            <p class="mt-4 text-sm text-slate-500">
              Mon - Fri: 4:30 PM - 9:30 PM<br />
              Saturday: 4:30 PM - 6:30 PM<br />
              Sunday: Closed
            </p>
          </div>
        </div>
        
        <div class="mt-16 border-t border-slate-100 pt-8 text-center text-xs text-slate-400">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-40 border-t border-slate-100 bg-white p-4 pb-[env(safe-area-inset-bottom,16px)] shadow-2xl md:hidden">
      <div class="flex gap-3">
        <UButton
          v-if="b.phone"
          :to="`tel:${b.phone}`"
          size="xl"
          class="grow rounded-xl bg-(--brand) text-white"
        >
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
        <UButton
          v-if="b.link"
          :to="b.link"
          target="_blank"
          size="xl"
          variant="outline"
          class="grow rounded-xl border-slate-200 text-slate-900"
        >
          <UIcon name="i-lucide-map" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>

  </div>

  <!-- Error / Missing State -->
  <div v-else class="flex min-h-screen flex-col items-center justify-center p-8 text-center">
    <UIcon name="i-lucide-alert-circle" class="size-12 text-slate-300" />
    <h1 class="mt-4 text-xl font-bold">Business Information Unavailable</h1>
    <p class="mt-2 text-slate-500">Please verify the business data source and try again.</p>
  </div>
</template>

<style>
/* Nuxt 4 Tailwind v4 Utility Variables */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

[data-enter] {
  animation: fadeIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.line-clamp-6 {
  display: -webkit-box;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
