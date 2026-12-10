<script setup lang="ts">
/**
 * The Poster Law Firm, PLLC - Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback for build-time safety or local dev
const staticData = {
  "title": "The Poster Law Firm, PLLC",
  "category": "Legal services",
  "phone": "(623) 261-4532",
  "address": "11024 N 28th Dr, Phoenix, AZ 85029",
  "latitude": 33.587178699999996,
  "longitude": -112.1223539,
  "review_rating": 4.2,
  "review_count": 5,
  "timezone": "America/Phoenix"
}

const b = computed(() => live.value || staticData)

// Helper: Clean and normalize strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (s.toLowerCase() === 'n/a' || !s) ? '' : s
}

// Helper: Safe arrays
function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Helper: Format phone for tel: link
const telLink = computed(() => {
  const p = clean(b.value?.phone)
  return p ? `tel:${p.replace(/\D/g, '')}` : '#'
})

// --- SEO & Meta ---

const pageTitle = computed(() => {
  const name = clean(b.value?.title) || 'The Poster Law Firm, PLLC'
  const cat = clean(b.value?.category)
  const city = clean(b.value?.complete_address?.city) || 'Phoenix'
  return `${name} | ${cat} in ${city}, AZ`
})

const pageDesc = computed(() => {
  return `Professional legal services in Phoenix, AZ. Rated ${b.value?.review_rating} stars. Dedicated attorney representation focusing on clear communication and results.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image declarations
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

// --- Schema.org ---

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'The Poster Law Firm, PLLC',
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    rating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// --- State Management ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  // Safe hydrated day check
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  // Close menu on Esc
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// --- Form Logic ---

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContact = () => {
  formError.value = ''
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name} - Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailto = `mailto:${b.value?.emails?.[0] || 'posterlaw@example.com'}?subject=${subject}&body=${body}`
  
  // Use a slight timeout to simulate a transition
  setTimeout(() => {
    window.location.href = mailto
    formStatus.value = 'success'
  }, 400)
}

// --- Image Handling ---

const heroImg = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200" // Law library
const aboutImg = "https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800" // Gavel

const handleImgError = (e: Event) => {
  const target = e.target as HTMLImageElement
  target.style.display = 'none'
}

// --- Computed Sections ---

const reviews = computed(() => {
  return safeArr<any>(b.value?.user_reviews)
    .filter(r => r.Description || r.text_original)
    .slice(0, 6)
})

const businessHours = computed(() => {
  const hours = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => ({
    day,
    time: Array.isArray(hours[day]) ? hours[day].join(', ') : 'Closed'
  }))
})

const faq = [
  {
    label: 'How can I schedule a consultation?',
    content: `You can reach us at ${b.value?.phone || 'our main line'} during office hours, or fill out the contact form below to start an enquiry.`
  },
  {
    label: 'What are your office hours?',
    content: 'We are open Monday through Friday, from 9:30 AM to 4:30 PM. We are closed on Saturdays and Sundays.'
  },
  {
    label: 'Where is the firm located?',
    content: `Our office is located at ${b.value?.address || '11024 N 28th Dr, Phoenix, AZ'}. We offer wheelchair accessible entrance and parking.`
  },
  {
    label: 'What legal services do you provide?',
    content: 'We specialize in professional legal services and attorney representation, with specific experience mentioned by clients in felony defense and serious legal charges.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900"
    style="
      --brand: #1e3a8a; 
      --brand-dark: #172554; 
      --brand-soft: #eff6ff; 
      --brand-ink: #1e40af;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 rounded-md shadow-lg border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between">
        <div class="shrink-0">
          <span class="text-xl font-bold tracking-tight text-slate-900">
            {{ b?.title || 'The Poster Law Firm' }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['Services', 'About', 'Reviews', 'Contact']" :key="link" 
            :href="`#${link.toLowerCase()}`"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link }}
          </a>
          <UButton :to="telLink" color="primary" class="rounded-full px-6 bg-(--brand) hover:bg-(--brand-dark) transition-all">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 -mr-2 text-slate-600 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-18 inset-x-0 bg-white border-b border-slate-100 shadow-xl overflow-hidden">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in ['Services', 'About', 'Reviews', 'Contact']" :key="link" 
              :href="`#${link.toLowerCase()}`"
              class="block text-lg font-medium text-slate-900 px-4 py-2 rounded-lg hover:bg-slate-50 transition-colors"
              @click="isMenuOpen = false"
            >
              {{ link }}
            </a>
            <div class="pt-4 border-t border-slate-100">
              <UButton :to="telLink" block size="lg" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl">
                Call Us Now
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-slate-50 py-16 sm:py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge v-if="b?.category" variant="soft" color="primary" class="mb-6 rounded-full px-3 py-1 text-sm font-semibold uppercase tracking-wider bg-(--brand-soft) text-(--brand-ink)">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 leading-tight text-balance">
                {{ b?.title || 'Dedicated Legal Defense' }}
              </h1>
              <p class="mt-6 text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Reliable attorney services based in Phoenix, Arizona. Focusing on clear communication, meticulous preparation, and strong representation for every client.
              </p>
              <div class="mt-10 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton size="xl" :to="telLink" class="w-full sm:w-auto rounded-full px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) shadow-lg shadow-blue-900/10 transition-transform active:scale-95">
                  Request Consultation
                </UButton>
                <UButton size="xl" to="#about" variant="ghost" color="gray" class="w-full sm:w-auto rounded-full px-8 py-4 border border-slate-200 hover:bg-white transition-all">
                  Our Firm's Approach
                </UButton>
              </div>
              
              <div v-if="b?.review_rating" class="mt-8 flex items-center justify-center lg:justify-start gap-3">
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                    :class="[i <= Math.round(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-200']" 
                    class="size-5" />
                </div>
                <span class="text-sm font-semibold text-slate-900">{{ b.review_rating }} Rating</span>
                <span class="text-sm text-slate-400">|</span>
                <span class="text-sm text-slate-500">{{ b.review_count }} Client Reviews</span>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-linear-to-tr from-(--brand) to-blue-400/20 rounded-3xl blur-2xl opacity-10 group-hover:opacity-20 transition-opacity"></div>
              <img 
                :src="heroImg" 
                alt="Law Firm Interior" 
                class="relative rounded-2xl shadow-2xl w-full object-cover aspect-16/10 lg:aspect-4/3"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImgError"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-100 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center">
              <span class="text-2xl font-bold text-slate-900">4.2+</span>
              <span class="text-sm text-slate-500 mt-1 uppercase tracking-tighter">Star Rating</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-2xl font-bold text-slate-900">Phoenix</span>
              <span class="text-sm text-slate-500 mt-1 uppercase tracking-tighter">Arizona Based</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-2xl font-bold text-slate-900">5+</span>
              <span class="text-sm text-slate-500 mt-1 uppercase tracking-tighter">Client Successes</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <span class="text-2xl font-bold text-slate-900">Professional</span>
              <span class="text-sm text-slate-500 mt-1 uppercase tracking-tighter">Legal Services</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">Comprehensive Legal Solutions</h2>
            <p class="mt-4 text-lg text-slate-600">The Poster Law Firm provides specialized attorney services with a focus on achieving the best possible outcome for every case.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 transition-all hover:shadow-xl hover:bg-white">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-scale" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Felony Defense</h3>
              <p class="text-slate-600 leading-relaxed">Dedicated representation for serious felony charges, including drug-related cases and other major offenses requiring high-level legal strategy.</p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 transition-all hover:shadow-xl hover:bg-white">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-gavel" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Attorney Representation</h3>
              <p class="text-slate-600 leading-relaxed">Direct communication and firm advocacy. Our clients highlight being consistently informed and never in the dark about their case status.</p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 transition-all hover:shadow-xl hover:bg-white">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-briefcase" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Legal Consulting</h3>
              <p class="text-slate-600 leading-relaxed">Expert advice on various legal matters in Arizona, ensuring that information provided is always firm, valid, and tailored to your situation.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Rick Poster Focus -->
      <section id="about" class="py-24 bg-slate-900 text-white overflow-hidden scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="absolute -top-12 -left-12 size-48 bg-blue-500/20 rounded-full blur-3xl"></div>
              <img 
                :src="aboutImg" 
                alt="Attorney Representation" 
                class="relative rounded-2xl shadow-2xl w-full h-96 object-cover object-top"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="handleImgError"
              />
              <div class="absolute -bottom-8 -right-8 bg-(--brand) p-8 rounded-2xl shadow-xl max-w-xs hidden sm:block">
                <p class="text-lg font-medium italic">"He's a roomshaker... communication is 100%."</p>
                <p class="mt-4 text-sm font-semibold uppercase tracking-widest text-blue-200">— Client Testimonial</p>
              </div>
            </div>

            <div>
              <h2 class="text-3xl sm:text-4xl font-bold leading-tight">Experienced Representation with a Sharp Focus</h2>
              <div class="mt-8 space-y-6 text-slate-300 text-lg">
                <p>
                  Rick Poster is recognized by clients for being phenomenal, timely, and sharp. At The Poster Law Firm, PLLC, we believe that the best outcome is achieved through meticulous preparation and a firm command of the law.
                </p>
                <p>
                  As described by those we've represented, Rick has "everything in order" and ensures clients are never left in the dark. Whether facing serious felony charges or complex legal disputes, our firm is committed to achieving the most favorable results.
                </p>
                <ul class="space-y-4 pt-4">
                  <li v-for="feat in ['100% Transparent Communication', 'Serious Felony Defense Experience', 'Wheelchair Accessible Facility', 'Phoenix Native Office']" :key="feat" class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-6 text-blue-400" />
                    <span>{{ feat }}</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between mb-16 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">What Our Clients Say</h2>
              <p class="mt-4 text-lg text-slate-600">Actual feedback from individuals who have trusted Rick Poster with their legal defense and representation.</p>
            </div>
            <div class="shrink-0 flex items-center gap-4 bg-slate-50 px-6 py-4 rounded-2xl border border-slate-100">
              <div class="text-4xl font-bold text-slate-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                    :class="[i <= Math.round(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-200']" 
                    class="size-4" />
                </div>
                <div class="text-sm text-slate-500 mt-1">Based on {{ b.review_count }} reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="p-8 rounded-2xl bg-white border border-slate-100 shadow-xs flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-slate-100 text-slate-600" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-slate-400 uppercase tracking-wide">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-0.5 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                  :class="[i <= review.Rating ? 'text-amber-400 fill-amber-400' : 'text-slate-200']" 
                  class="size-4" />
              </div>
              <blockquote class="text-slate-600 italic leading-relaxed line-clamp-6 shrink-0 mb-4">
                "{{ review.Description || review.text_original }}"
              </blockquote>
            </div>
          </div>

          <div v-if="b.link" class="mt-12 text-center">
            <UButton :to="b.link" target="_blank" variant="link" color="gray" icon="i-lucide-external-link">
              Read all reviews on Google
            </UButton>
          </div>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-5xl mx-auto px-4 text-center">
          <h2 class="text-3xl sm:text-4xl font-bold text-white leading-tight">Need Immediate Legal Assistance?</h2>
          <p class="mt-6 text-xl text-blue-100">Contact The Poster Law Firm today to discuss your case with a sharp, professional attorney.</p>
          <div class="mt-10 flex flex-col sm:flex-row justify-center gap-4">
            <UButton size="xl" :to="telLink" class="rounded-full px-10 py-4 bg-white text-(--brand-ink) hover:bg-slate-100 font-bold">
              Call (623) 261-4532
            </UButton>
            <UButton size="xl" to="#contact" variant="outline" class="rounded-full px-10 py-4 border-white text-white hover:bg-white/10">
              Send an Enquiry
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24 sm:py-32 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Office</h2>
              <div class="space-y-6 mb-12">
                <div class="flex gap-4">
                  <div class="size-10 shrink-0 bg-white rounded-lg flex items-center justify-center border border-slate-200">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Address</h4>
                    <p class="text-slate-600 mt-1">{{ b.address }}</p>
                    <p class="text-sm text-slate-500 mt-1">{{ b.complete_address?.borough }}</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-10 shrink-0 bg-white rounded-lg flex items-center justify-center border border-slate-200">
                    <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div class="grow">
                    <h4 class="font-bold text-slate-900 mb-4">Office Hours</h4>
                    <div class="space-y-2">
                      <div v-for="h in businessHours" :key="h.day" 
                        class="flex justify-between text-sm py-1 border-b border-slate-200/50"
                        :class="{'font-bold text-(--brand-ink)': h.day === todayDay}"
                      >
                        <span>{{ h.day }}</span>
                        <span>{{ h.time }}</span>
                      </div>
                    </div>
                  </div>
                </div>

                <div v-if="safeArr(b?.about).some(a => a.id === 'accessibility')" class="flex gap-4 bg-white p-4 rounded-xl border border-slate-200">
                  <UIcon name="i-lucide-accessibility" class="size-6 text-(--brand-ink) shrink-0" />
                  <div class="text-sm text-slate-600">
                    Wheelchair accessible entrance and parking available at this location.
                  </div>
                </div>
              </div>

              <!-- Map fallback or directions -->
              <UButton 
                block 
                size="lg" 
                :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
                target="_blank"
                color="primary" 
                class="rounded-xl py-4 bg-(--brand)"
                icon="i-lucide-navigation"
              >
                Get Directions
              </UButton>
            </div>

            <div class="h-full min-h-96 rounded-2xl overflow-hidden border border-slate-200 shadow-sm relative">
              <iframe
                v-if="b.latitude && (b.longitude || b.longtitude)"
                class="absolute inset-0 w-full h-full grayscale-[20%]"
                frameborder="0"
                scrolling="no"
                marginheight="0"
                marginwidth="0"
                loading="lazy"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&hl=en&z=15&output=embed`"
              ></iframe>
              <div v-else class="absolute inset-0 flex flex-col items-center justify-center bg-slate-100">
                <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                <p class="text-slate-500 font-medium">Map view currently unavailable</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 border-t border-slate-100">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion :items="faq" color="primary" variant="ghost" class="divide-y divide-slate-200">
            <template #default="{ item, open }">
              <button class="w-full flex items-center justify-between py-6 text-left group focus:outline-hidden">
                <span class="text-lg font-bold text-slate-900 group-hover:text-(--brand-ink) transition-colors">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-5 text-slate-400" />
              </button>
            </template>
            <template #item="{ item }">
              <div class="pb-6 text-slate-600 leading-relaxed">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-24 sm:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">Get In Touch</h2>
              <p class="mt-4 text-lg text-slate-600 mb-12">If you have questions about a serious legal matter, we are ready to listen and help.</p>
              
              <div class="space-y-8">
                <div class="flex gap-4 items-center">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold uppercase tracking-widest text-slate-400 mb-1">Call Us</div>
                    <a :href="telLink" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">
                      {{ b.phone || '(623) 261-4532' }}
                    </a>
                  </div>
                </div>

                <div class="flex gap-4 items-center">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold uppercase tracking-widest text-slate-400 mb-1">Email Our Office</div>
                    <div class="text-xl font-bold text-slate-900">
                      {{ b.emails?.[0] || 'Enquiry via Form' }}
                    </div>
                  </div>
                </div>

                <div class="flex gap-4 items-center">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-building-2" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-semibold uppercase tracking-widest text-slate-400 mb-1">Firm Registration</div>
                    <div class="text-xl font-bold text-slate-900">The Poster Law Firm, PLLC</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-10 rounded-3xl border border-slate-100 shadow-xl shadow-slate-200/50">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send a Message</h3>
              <p class="text-slate-500 mb-8">This form opens your email app with your message ready to send.</p>

              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Name *</label>
                    <input id="name" v-model="form.name" required type="text" maxlength="100" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all" placeholder="Your full name" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email *</label>
                    <input id="email" v-model="form.email" required type="email" maxlength="254" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all" placeholder="your@email.com" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all" placeholder="(000) 000-0000" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="form.message" required maxlength="2000" rows="4" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-none" placeholder="How can we help you?"></button>
                </div>

                <div v-if="formError" class="p-3 bg-red-50 text-red-600 text-sm rounded-lg flex items-center gap-2">
                  <UIcon name="i-lucide-alert-circle" class="size-4" />
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 text-sm rounded-xl">
                  <p class="font-bold flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" />
                    Email app should be opening...
                  </p>
                  <p class="mt-2">If your email application did not open, please contact us directly at {{ b.phone }}.</p>
                </div>

                <UButton 
                  type="submit" 
                  block 
                  size="xl" 
                  :loading="formStatus === 'sending'"
                  :disabled="formStatus === 'sending'"
                  class="rounded-xl py-4 bg-(--brand) hover:bg-(--brand-dark) shadow-md"
                >
                  Prepare Email Enquiry
                </UButton>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12 pb-12 border-b border-slate-800">
          <div class="md:col-span-2">
            <span class="text-2xl font-bold text-white tracking-tight">The Poster Law Firm</span>
            <p class="mt-6 text-slate-400 leading-relaxed max-w-sm">
              Professional attorney services in Phoenix, Arizona. Focusing on felony defense and serious legal representation with clear communication at its core.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in ['Services', 'About', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="hover:text-white transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-blue-500" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-blue-500" />
                <span>{{ b.phone }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="flex flex-col md:flex-row justify-between items-center gap-6 text-xs uppercase tracking-widest">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>Phoenix, AZ Legal Representation</span>
            <a v-if="b.link" :href="b.link" target="_blank" class="hover:text-white transition-colors">View on Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3 shadow-2xl">
      <UButton :to="telLink" block size="lg" color="primary" class="rounded-xl flex-1 bg-(--brand)" icon="i-lucide-phone">
        Call Now
      </UButton>
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" block size="lg" variant="soft" color="primary" class="rounded-xl flex-1 bg-(--brand-soft) text-(--brand-ink)" icon="i-lucide-map">
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll margins */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Ensure branding variables are applied */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Accessibility: Better focus visible for custom controls */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
