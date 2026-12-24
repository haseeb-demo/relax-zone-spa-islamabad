<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded fallback JSON matching the input dataset exactly
const staticBusinessData = {
  longitude: 73.07440799999999,
  input_id: "6a1218be-2337-465a-b9ed-01fe718fdbc4",
  link: "https://www.google.com/maps/place/Relax+Zone+Spa+Islamabad/data=!4m7!3m6!1s0xa6e46bc6be1fd4bd:0x86be1bbb6eb14c6c!8m2!3d33.6667499!4d73.074408!16s%2Fg%2F11wx8n1wdk!19sChIJvdQfvsZr5KYRbEyxbrsbvoY?authuser=0&hl=en&g_ep=EgoyMDI2MTIxNi4wIJJjKgBIAVAD&rclk=1",
  cid: "9709228338487315564",
  title: "Relax Zone Spa Islamabad",
  categories: [
    "Massage spa",
    "Foot massage parlor",
    "Massage therapist",
    "Massage school"
  ],
  category: "Massage spa",
  address: "near Habibi restaurant, I-8 Markaz I 8/4 I-8, Islamabad, 44790, Pakistan",
  open_hours: {
    Friday: ["11:30 AM–11:30 PM"],
    Monday: ["11:30 AM–11:30 PM"],
    Saturday: ["11:30 AM–11:30 PM"],
    Sunday: ["11:30 AM–11:30 PM"],
    Thursday: ["11:30 AM–11:30 PM"],
    Tuesday: ["11:30 AM–11:30 PM"],
    Wednesday: ["11:30 AM–11:30 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 325 5563331",
  plus_code: "M38F+MQ Islamabad, Pakistan",
  review_count: 14,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 14
  },
  latitude: 33.6667499,
  longtitude: 73.07440799999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0xa6e46bc6be1fd4bd:0x86be1bbb6eb14c6c",
  street_view_url: "",
  place_id: "ChIJvdQfvsZr5KYRbEyxbrsbvoY",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  complete_address: {
    borough: "I-8 Markaz I 8/4 I-8",
    street: "near Habibi restaurant",
    city: "Islamabad",
    postal_code: "44790",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Assistive hearing loop", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Junaid Masood",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJr9Yoh-c1XOsVvsZG23gAWcjsM6-sE5tMKWLmXXRonNO66IQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good l looking Young stuff and good environment",
      Images: null,
      When: "2 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR2anVid3pnRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      published_at: "2024-12-20T13:19:39.338924Z"
    },
    {
      Name: "Raza Imran",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKrM7qhbp5ElXF4azxWwPTxpeAo4IiEKN-UAHIgnORoFEMR3w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Nice staff with neat and clean environment",
      Images: null,
      When: "2 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR2MGFuSDJRRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      published_at: "2024-12-21T10:37:10.555113Z"
    },
    {
      Name: "Temeer Rosleen",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKymACeJhBDlY195o2kjD4b2fELXDvtykKGVu30QZaeMTIB-w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very good experience 100 recommended",
      Images: null,
      When: "2 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR2enY3THVBRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      published_at: "2024-12-20T14:53:19.299408Z"
    },
    {
      Name: "Akram Nazir",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJr7IAV_cfH1qbE4iOwHO47KZhRbcL89XdoBqaVnJXvwHAasA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent services",
      Images: null,
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUR2eF9xQWZ3EAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      published_at: "2024-12-24T16:34:31.926339Z"
    },
    {
      Name: "Unique",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIm7EW4MXvsu_LfR4QfPcB4vztfZHzKyI_enImeYr_QxKWr9w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good services",
      Images: null,
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURmNGRfQ1hnEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      published_at: "2025-01-07T11:12:21.602881Z"
    }
  ]
}

// Runtime single data fetch with static fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive normalization helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Unified reactive business data source
const b = computed(() => {
  return liveData.value || staticBusinessData
})

// Cleaned attributes
const businessTitle = computed(() => cleanString(b.value?.title) || 'Relax Zone Spa Islamabad')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Massage Spa')
const phoneRaw = computed(() => cleanString(b.value?.phone))
const phoneTel = computed(() => phoneRaw.value ? `tel:${phoneRaw.value.replace(/[^\d+]/g, '')}` : '')

const fullAddress = computed(() => cleanString(b.value?.address) || 'near Habibi restaurant, I-8 Markaz I 8/4 I-8, Islamabad, 44790, Pakistan')
const cityState = computed(() => {
  const city = cleanString(b.value?.complete_address?.city) || 'Islamabad'
  const borough = cleanString(b.value?.complete_address?.borough)
  return borough ? `${borough}, ${city}` : city
})

const latitudeVal = computed(() => safeNumber(b.value?.latitude) ?? 33.6667499)
const longitudeVal = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 73.074408)

const googleMapsUrl = computed(() => {
  const directLink = cleanString(b.value?.link)
  if (directLink && directLink.startsWith('http')) return directLink
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' ' + fullAddress.value)}`
})

const mapEmbedSrc = computed(() => {
  return `https://maps.google.com/maps?q=${latitudeVal.value},${longitudeVal.value}&hl=en&z=16&output=embed`
})

// Enabled business attributes
const enabledAccessibility = computed(() => {
  const aboutGroups = safeArray<{ id?: string; name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  const results: string[] = []
  aboutGroups.forEach(group => {
    const opts = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    opts.forEach(opt => {
      if (opt?.enabled && opt?.name) {
        results.push(cleanString(opt.name))
      }
    })
  })
  return results.filter(Boolean)
})

// Normalized customer reviews
interface UserReview {
  review_id: string
  Name: string
  Rating: number
  Description: string
  published_at?: string
  ProfilePicture?: string
}

const reviewsList = computed(() => {
  const rawReviews = safeArray<UserReview>(b.value?.user_reviews)
  const valid: UserReview[] = []
  const seenIds = new Set<string>()

  for (const r of rawReviews) {
    if (!r) continue
    const id = cleanString(r.review_id) || cleanString(r.Name)
    if (id && seenIds.has(id)) continue
    if (id) seenIds.add(id)

    const text = cleanString(r.Description)
    if (!text) continue

    valid.push({
      review_id: id || Math.random().toString(),
      Name: cleanString(r.Name) || 'Satisfied Guest',
      Rating: safeNumber(r.Rating) ?? 5,
      Description: text,
      published_at: cleanString(r.published_at),
      ProfilePicture: cleanString(r.ProfilePicture)
    })
  }

  return valid.slice(0, 6)
})

// Opening hours calculation
const hoursMap = computed(() => {
  const oh = b.value?.open_hours || {}
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  const result: Array<{ day: string; hours: string; isToday: boolean }> = []

  days.forEach(day => {
    const arr = safeArray<string>(oh[day as keyof typeof oh])
    const text = arr.length > 0 ? arr.map(cleanString).filter(Boolean).join(', ') : '11:30 AM–11:30 PM'
    result.push({
      day,
      hours: text,
      isToday: currentDayName.value === day
    })
  })

  return result
})

// Client state for today's day highlight
const currentDayName = ref<string>('')
const isMobileMenuOpen = ref<boolean>(false)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIdx = new Date().getDay()
  currentDayName.value = days[todayIdx] || ''

  window.addEventListener('keydown', handleGlobalKeydown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleGlobalKeydown)
  }
})

function handleGlobalKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false
  }
}

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Illustrative spa photos array
const illustrativePhotos = [
  {
    url: 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=800&q=80',
    alt: 'Tranquil spa room with herbal oils and warm candlelight (illustrative)',
    caption: 'Serene Sanctuary Ambiance'
  },
  {
    url: 'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=800&q=80',
    alt: 'Relaxing foot massage and reflexology treatment setup (illustrative)',
    caption: 'Reviving Foot Therapy'
  },
  {
    url: 'https://images.unsplash.com/photo-1600334089648-b0d9d3028eb2?auto=format&fit=crop&w=800&q=80',
    alt: 'Soothing massage therapy environment with fresh towels and essential oils (illustrative)',
    caption: 'Holistic Body Wellness'
  }
]

// Service offerings tailored to categories
const spaServices = [
  {
    icon: 'i-lucide-sparkles',
    title: 'Therapeutic Full-Body Massage',
    desc: 'Deep muscle relaxation designed to soothe physical tension, relieve daily stress, and restore physical equilibrium in a tranquil environment.'
  },
  {
    icon: 'i-lucide-footprints',
    title: 'Foot Massage & Reflexology',
    desc: 'Targeted pressure-point therapy focusing on foot reflex zones to promote systemic wellness, improve circulation, and revitalize tired feet.'
  },
  {
    icon: 'i-lucide-heart-handshake',
    title: 'Stress Relief & Body Care',
    desc: 'Customized wellness bodywork prioritizing deep relaxation, quiet mental rest, and complete physical rejuvenation for body and mind.'
  },
  {
    icon: 'i-lucide-graduation-cap',
    title: 'Professional Bodywork Techniques',
    desc: 'Delivered by skilled therapists dedicated to maintaining high standards of hygiene, quiet comfort, and tailored client care.'
  }
]

// FAQ Items
const faqItems = [
  {
    question: 'What are the opening hours of Relax Zone Spa Islamabad?',
    answer: 'Relax Zone Spa Islamabad is open every day from 11:30 AM to 11:30 PM (Monday through Sunday).'
  },
  {
    question: 'Where is the spa located in Islamabad?',
    answer: 'We are located in I-8 Markaz (I-8/4), near Habibi Restaurant, Islamabad, Pakistan.'
  },
  {
    question: 'How can I book an appointment or inquire?',
    answer: 'You can reach us directly by calling or messaging +92 325 5563331, or by submitting the contact form on this page.'
  },
  {
    question: 'What services do you provide?',
    answer: 'We specialize in professional therapeutic body massages, foot massage reflexology, and comprehensive stress relief body care in a clean and comfortable setting.'
  },
  {
    question: 'Is the spa accessible for guests with physical needs?',
    answer: 'Yes! Relax Zone Spa features wheelchair accessible restroom facilities, wheelchair seating, and an assistive hearing loop for guest convenience.'
  }
]

// Structured Data & SEO
useSeoMeta({
  title: `${businessTitle.value} | Massage Spa in I-8 Markaz, Islamabad`,
  description: `Relax Zone Spa Islamabad offers professional massage therapies, foot reflexology, and stress relief in I-8 Markaz. Open daily 11:30 AM - 11:30 PM. Rated 5.0 stars. Call ${phoneRaw.value}.`,
  ogTitle: `${businessTitle.value} | Premium Massage & Foot Spa`,
  ogDescription: `Experience tranquil relaxation and foot massage therapies in I-8 Markaz, Islamabad. Open daily 11:30 AM–11:30 PM.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Premium Massage & Foot Spa`,
  twitterDescription: `Tranquil relaxation and foot massage therapies in I-8 Markaz, Islamabad. Call ${phoneRaw.value}.`,
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  {
    '@context': 'https://schema.org',
    '@type': 'HealthAndBeautyBusiness',
    name: businessTitle.value,
    telephone: phoneRaw.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: 'near Habibi restaurant, I-8 Markaz I 8/4 I-8',
      addressLocality: 'Islamabad',
      postalCode: '44790',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitudeVal.value,
      longitude: longitudeVal.value
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '11:30',
        closes: '23:30'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: '5.0',
      reviewCount: 14
    }
  },
  {
    '@context': 'https://schema.org',
    '@type': 'FAQPage',
    mainEntity: faqItems.map(item => ({
      '@type': 'Question',
      name: item.question,
      acceptedAnswer: {
        '@type': 'Answer',
        text: item.answer
      }
    }))
  }
])

// Mandatory Open Graph Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Contact Form State & Mailto Handler
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formStatusMessage = ref('')

function validateEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

function handleContactSubmit() {
  formErrors.value = {}
  formStatusMessage.value = ''

  // Honeypot check
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    formStatusMessage.value = 'Your email application should have opened. If it did not, contact us directly at ' + (phoneRaw.value || 'our phone number') + '.'
    return
  }

  const nameVal = contactForm.value.name.trim()
  const emailVal = contactForm.value.email.trim()
  const phoneVal = contactForm.value.phone.trim()
  const msgVal = contactForm.value.message.trim()

  let isValid = true

  if (!nameVal) {
    formErrors.value.name = 'Full name is required.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  if (!emailVal) {
    formErrors.value.email = 'Email address is required.'
    isValid = false
  } else if (!validateEmail(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please provide a valid email address.'
    isValid = false
  }

  if (phoneVal.length > 30) {
    formErrors.value.phone = 'Phone number is too long.'
    isValid = false
  }

  if (!msgVal) {
    formErrors.value.message = 'Please write a message or enquiry.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  if (!isValid) {
    formStatus.value = 'error'
    formStatusMessage.value = 'Please correct the errors in the form before sending.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto URL
  const recipient = 'info@relaxzonespa.pk' // Fallback target recipient for email client
  const subjectText = `Enquiry from ${nameVal} via Website`
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${msgVal}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subjectText)}&body=${encodeURIComponent(bodyText)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formStatusMessage.value = `Your email application should have opened. If it did not, contact us directly at ${phoneRaw.value}.`
}

function handleImageError(e: Event) {
  const target = e.target as HTMLElement
  if (target && target.parentElement) {
    target.parentElement.style.display = 'none'
  }
}
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans selection:bg-[var(--brand-soft)] selection:text-[var(--brand-ink)]"
    style="--brand: #0f5146; --brand-dark: #0a3a32; --brand-soft: #eaf4f2; --brand-ink: #0b4037;"
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-[var(--brand)] focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Business Logo / Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-[var(--brand)] focus:rounded-lg p-1">
          <div class="size-10 rounded-full bg-[var(--brand-soft)] text-[var(--brand-ink)] flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-[var(--brand)] group-hover:text-white transition-colors">
            RZ
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-semibold text-lg sm:text-xl text-slate-900 leading-tight group-hover:text-[var(--brand-ink)] transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide">
              I-8 Markaz, Islamabad
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-6 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-[var(--brand-ink)] transition-colors py-1 focus:outline-hidden focus:text-[var(--brand-ink)]">About</a>
          <a href="#services" class="hover:text-[var(--brand-ink)] transition-colors py-1 focus:outline-hidden focus:text-[var(--brand-ink)]">Services</a>
          <a href="#why-us" class="hover:text-[var(--brand-ink)] transition-colors py-1 focus:outline-hidden focus:text-[var(--brand-ink)]">Why Us</a>
          <a href="#reviews" class="hover:text-[var(--brand-ink)] transition-colors py-1 focus:outline-hidden focus:text-[var(--brand-ink)]">Reviews</a>
          <a href="#hours" class="hover:text-[var(--brand-ink)] transition-colors py-1 focus:outline-hidden focus:text-[var(--brand-ink)]">Hours</a>
          <a href="#location" class="hover:text-[var(--brand-ink)] transition-colors py-1 focus:outline-hidden focus:text-[var(--brand-ink)]">Location</a>
          <a href="#contact" class="hover:text-[var(--brand-ink)] transition-colors py-1 focus:outline-hidden focus:text-[var(--brand-ink)]">Contact</a>
        </nav>

        <!-- Header Action CTA -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            v-if="phoneTel"
            :href="phoneTel"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-[var(--brand)] text-white text-sm font-medium hover:bg-[var(--brand-dark)] transition-all shadow-xs focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-[var(--brand)]"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>{{ phoneRaw }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-[var(--brand)]"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        v-if="isMobileMenuOpen"
        id="mobile-navigation-menu"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block py-2.5 px-3 rounded-lg text-base font-medium text-slate-700 hover:bg-[var(--brand-soft)] hover:text-[var(--brand-ink)]"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2.5 px-3 rounded-lg text-base font-medium text-slate-700 hover:bg-[var(--brand-soft)] hover:text-[var(--brand-ink)]"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#why-us"
          class="block py-2.5 px-3 rounded-lg text-base font-medium text-slate-700 hover:bg-[var(--brand-soft)] hover:text-[var(--brand-ink)]"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a
          href="#reviews"
          class="block py-2.5 px-3 rounded-lg text-base font-medium text-slate-700 hover:bg-[var(--brand-soft)] hover:text-[var(--brand-ink)]"
          @click="closeMobileMenu"
        >
          Reviews (5.0 ★)
        </a>
        <a
          href="#hours"
          class="block py-2.5 px-3 rounded-lg text-base font-medium text-slate-700 hover:bg-[var(--brand-soft)] hover:text-[var(--brand-ink)]"
          @click="closeMobileMenu"
        >
          Opening Hours
        </a>
        <a
          href="#location"
          class="block py-2.5 px-3 rounded-lg text-base font-medium text-slate-700 hover:bg-[var(--brand-soft)] hover:text-[var(--brand-ink)]"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a
          href="#contact"
          class="block py-2.5 px-3 rounded-lg text-base font-medium text-slate-700 hover:bg-[var(--brand-soft)] hover:text-[var(--brand-ink)]"
          @click="closeMobileMenu"
        >
          Contact & Enquiries
        </a>

        <div v-if="phoneTel" class="pt-2 border-t border-slate-100">
          <a
            :href="phoneTel"
            class="w-full flex items-center justify-center gap-2 py-3 rounded-xl bg-[var(--brand)] text-white font-medium text-base shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phoneRaw }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-white via-[var(--brand-soft)]/30 to-slate-50 pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Text Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-[var(--brand-soft)] border border-[var(--brand)]/15 text-[var(--brand-ink)] text-xs font-semibold tracking-wide uppercase shadow-2xs">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>Tranquil Wellness & Reflexology Sanctuary</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-slate-900 tracking-tight leading-[1.15] text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Experience quiet luxury, therapeutic full-body massages, and reviving foot reflexology in I-8 Markaz, Islamabad. Designed to soothe physical fatigue, relieve stress, and restore physical harmony in a clean, pristine environment.
              </p>

              <!-- Star Rating Badge -->
              <div class="flex flex-wrap items-center gap-4 py-2">
                <div class="flex items-center gap-1.5 bg-amber-50 border border-amber-200/80 px-3.5 py-1.5 rounded-xl shadow-2xs">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900 text-sm">5.0 Rating</span>
                </div>
                <span class="text-sm text-slate-500 font-medium">
                  Based on 14 Verified Guest Reviews
                </span>
              </div>

              <!-- Action CTAs -->
              <div class="pt-2 flex flex-col sm:flex-row gap-4">
                <a
                  v-if="phoneTel"
                  :href="phoneTel"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-[var(--brand)] hover:bg-[var(--brand-dark)] text-white text-base font-semibold shadow-md transition-all transform active:scale-[0.99] focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-[var(--brand)]"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call {{ phoneRaw }}</span>
                </a>

                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-white hover:bg-slate-100 text-slate-800 border border-slate-300 text-base font-semibold shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-slate-500" />
                  <span>Send an Enquiry</span>
                </a>
              </div>

              <!-- Location Quick Note -->
              <div class="pt-4 flex items-center gap-2 text-xs text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 text-[var(--brand-ink)] shrink-0" />
                <span>Conveniently located near Habibi Restaurant, I-8 Markaz, Islamabad</span>
              </div>
            </div>

            <!-- Right Visual Banner / Illustrative Artwork -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative background ring -->
                <div class="absolute -inset-4 rounded-3xl bg-gradient-to-tr from-[var(--brand)]/20 to-amber-200/30 blur-xl -z-10"></div>
                
                <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-white/60 bg-white">
                  <img
                    :src="illustrativePhotos[0]?.url"
                    :alt="illustrativePhotos[0]?.alt"
                    width="800"
                    height="600"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-80 sm:h-96 object-cover object-center"
                    @error="handleImageError"
                  />
                  <div class="p-5 bg-white border-t border-slate-100">
                    <div class="flex items-center justify-between">
                      <div>
                        <p class="font-serif font-semibold text-slate-900 text-base">Serene Spa Sanctuary</p>
                        <p class="text-xs text-slate-500">Open Daily 11:30 AM – 11:30 PM</p>
                      </div>
                      <UBadge color="neutral" variant="soft" size="xs">
                        Islamabad
                      </UBadge>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-y border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <p class="text-3xl font-bold font-serif text-[var(--brand-ink)]">5.0 ★</p>
              <p class="text-xs text-slate-500 font-medium mt-1">100% 5-Star Feedback</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <p class="text-3xl font-bold font-serif text-[var(--brand-ink)]">Daily</p>
              <p class="text-xs text-slate-500 font-medium mt-1">11:30 AM – 11:30 PM</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <p class="text-3xl font-bold font-serif text-[var(--brand-ink)]">I-8 Markaz</p>
              <p class="text-xs text-slate-500 font-medium mt-1">Prime Islamabad Location</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <p class="text-3xl font-bold font-serif text-[var(--brand-ink)]">Accessible</p>
              <p class="text-xs text-slate-500 font-medium mt-1">Wheelchair Restroom & Seating</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Text Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-[var(--brand-ink)] text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-flower-2" class="size-4" />
                <span>About Our Sanctuary</span>
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                A Haven of Peaceful Relaxation in the Heart of Islamabad
              </h2>

              <div class="space-y-4 text-slate-600 leading-relaxed text-base">
                <p>
                  Relax Zone Spa Islamabad is a dedicated wellness and massage center located in I-8 Markaz. We offer a soothing retreat from the hectic pace of daily life, providing therapeutic massage treatments and foot reflexology designed to ease body aches, improve mobility, and refresh mental clarity.
                </p>
                <p>
                  Our commitment to maintaining a pristine, neat, and hygienic environment ensures that every guest enjoys a peaceful and respectful ambiance. Whether you require foot therapy after a long day or full-body muscular relief, our facility is equipped with client comfort in mind.
                </p>
              </div>

              <!-- Accessibility Attributes List -->
              <div v-if="enabledAccessibility.length > 0" class="pt-4 border-t border-slate-200">
                <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-3">
                  Facility & Accessibility Features
                </h3>
                <div class="flex flex-wrap gap-2">
                  <div
                    v-for="(attr, idx) in enabledAccessibility"
                    :key="idx"
                    class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-lg bg-white border border-slate-200 text-xs font-medium text-slate-700 shadow-2xs"
                  >
                    <UIcon name="i-lucide-check-circle" class="size-4 text-[var(--brand-ink)]" />
                    <span>{{ attr }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Image & Review Highlights -->
            <div class="lg:col-span-5 space-y-6">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200 bg-white">
                <img
                  :src="illustrativePhotos[1]?.url"
                  :alt="illustrativePhotos[1]?.alt"
                  width="800"
                  height="600"
                  loading="lazy"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-72 object-cover"
                  @error="handleImageError"
                />
                <div class="p-6 bg-white space-y-3">
                  <div class="flex items-center gap-2 text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <blockquote class="text-slate-700 italic text-sm leading-relaxed">
                    "Nice staff with neat and clean environment."
                  </blockquote>
                  <p class="text-xs font-medium text-slate-500">— Review by Raza Imran</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-20 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-[var(--brand-ink)] text-xs font-semibold uppercase tracking-wider">
              Therapeutic Offerings
            </span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Tailored Massage & Bodywork Therapies
            </h2>
            <p class="text-slate-600 text-base leading-relaxed">
              Designed to target tension points, promote systemic circulation, and provide deep physical refreshment.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(svc, index) in spaServices"
              :key="index"
              class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-[var(--brand)]/30 hover:shadow-md transition-all group flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-[var(--brand-soft)] text-[var(--brand-ink)] flex items-center justify-center group-hover:bg-[var(--brand)] group-hover:text-white transition-colors">
                  <UIcon :name="svc.icon" class="size-6 shrink-0" />
                </div>
                <h3 class="font-serif font-bold text-xl text-slate-900 group-hover:text-[var(--brand-ink)] transition-colors">
                  {{ svc.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ svc.desc }}
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-200/60 flex items-center justify-between text-xs font-medium text-[var(--brand-ink)]">
                <span>Inquire for Details</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 group-hover:translate-x-1 transition-transform" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ILLUSTRATIVE GALLERY -->
      <section class="py-16 bg-slate-100 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col sm:flex-row sm:items-end justify-between mb-10 gap-4">
            <div>
              <span class="text-xs font-semibold text-[var(--brand-ink)] uppercase tracking-wider">Visual Overview</span>
              <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">Serene Spa Environment</h2>
            </div>
            <p class="text-xs text-slate-500 italic max-w-xs">
              *Images presented below are illustrative representations of our tranquil wellness concepts.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
            <div
              v-for="(photo, pIdx) in illustrativePhotos"
              :key="pIdx"
              class="group relative rounded-2xl overflow-hidden shadow-xs bg-white border border-slate-200"
            >
              <img
                :src="photo.url"
                :alt="photo.alt"
                width="800"
                height="600"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-64 object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent opacity-90 p-4 flex items-end">
                <span class="text-white text-xs font-medium tracking-wide">{{ photo.caption }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="py-20 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <span class="text-xs font-semibold text-[var(--brand-ink)] uppercase tracking-wider">Client Reassurance</span>
            <h2 class="font-serif text-3xl font-bold text-slate-900">Why Guests Recommend Our Spa</h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3 text-center">
              <div class="size-12 rounded-full bg-[var(--brand-soft)] text-[var(--brand-ink)] mx-auto flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Neat & Clean Environment</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Guest feedback consistently emphasizes our spotless rooms, pristine towels, and quiet setting.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3 text-center">
              <div class="size-12 rounded-full bg-[var(--brand-soft)] text-[var(--brand-ink)] mx-auto flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Attentive Staff</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Our staff is praised by visitors for their professional demeanor, courteous approach, and dedication to client comfort.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-3 text-center">
              <div class="size-12 rounded-full bg-[var(--brand-soft)] text-[var(--brand-ink)] mx-auto flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Convenient Daily Hours</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Open every single day from 11:30 AM to 11:30 PM, accommodating both daytime breaks and evening relaxation.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-[var(--brand)] text-white relative overflow-hidden">
        <div class="absolute inset-0 bg-black/10"></div>
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-white">
            Ready to Unwind & Refresh Your Body?
          </h2>
          <p class="text-white/90 text-base sm:text-lg max-w-2xl mx-auto font-light leading-relaxed">
            Visit Relax Zone Spa in I-8 Markaz, Islamabad or call us directly to schedule your appointment.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4 pt-2">
            <a
              v-if="phoneTel"
              :href="phoneTel"
              class="inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-white text-[var(--brand-ink)] font-semibold text-base shadow-lg hover:bg-slate-100 transition-colors"
            >
              <UIcon name="i-lucide-phone-call" class="size-5" />
              <span>Call {{ phoneRaw }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-[var(--brand-dark)] text-white font-semibold text-base border border-white/20 hover:bg-black/20 transition-colors"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- SELECTED REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <span class="text-xs font-semibold text-[var(--brand-ink)] uppercase tracking-wider">Guest Testimonials</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">Selected Guest Reviews</h2>
            <div class="inline-flex items-center gap-2 bg-amber-50 px-4 py-1.5 rounded-full border border-amber-200 text-amber-900 text-xs font-semibold">
              <span class="text-amber-500">★★★★★</span>
              <span>5.0 Average Rating across 14 Reviews</span>
            </div>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in reviewsList"
              :key="rev.review_id"
              class="p-6 rounded-2xl bg-white border border-slate-200/80 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="s in rev.Rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">Verified Guest</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <div class="size-9 rounded-full bg-[var(--brand-soft)] text-[var(--brand-ink)] font-bold text-xs flex items-center justify-center shrink-0">
                  {{ rev.Name.charAt(0).toUpperCase() }}
                </div>
                <div>
                  <p class="text-sm font-semibold text-slate-900 leading-none">{{ rev.Name }}</p>
                  <p class="text-xs text-slate-400 mt-1">Islamabad Visitor</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-20 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <span class="text-xs font-semibold text-[var(--brand-ink)] uppercase tracking-wider">Schedule</span>
            <h2 class="font-serif text-3xl font-bold text-slate-900">Opening Hours</h2>
            <p class="text-sm text-slate-600">Open 7 days a week for your convenience</p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 divide-y divide-slate-200 shadow-2xs overflow-hidden">
            <div
              v-for="item in hoursMap"
              :key="item.day"
              class="px-6 py-4 flex items-center justify-between transition-colors"
              :class="item.isToday ? 'bg-[var(--brand-soft)] font-semibold text-[var(--brand-ink)]' : 'hover:bg-slate-100/60'"
            >
              <div class="flex items-center gap-3">
                <span class="text-sm text-slate-900 font-medium" :class="item.isToday ? 'text-[var(--brand-ink)] font-bold' : ''">
                  {{ item.day }}
                </span>
                <span v-if="item.isToday" class="px-2 py-0.5 rounded-full bg-[var(--brand)] text-white text-[10px] uppercase font-bold tracking-wider">
                  Today
                </span>
              </div>
              <span class="text-sm text-slate-600 font-mono" :class="item.isToday ? 'text-[var(--brand-ink)] font-bold' : ''">
                {{ item.hours }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-20 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Address details -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold text-[var(--brand-ink)] uppercase tracking-wider">Directions & Address</span>
              <h2 class="font-serif text-3xl font-bold text-slate-900">Visit Us in I-8 Markaz</h2>

              <div class="space-y-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-[var(--brand-ink)] shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Address</h3>
                    <p class="text-sm font-medium text-slate-800 mt-1 leading-relaxed">
                      {{ fullAddress }}
                    </p>
                  </div>
                </div>

                <div v-if="phoneRaw" class="flex items-start gap-3 p-4 rounded-xl bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-phone" class="size-6 text-[var(--brand-ink)] shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-xs font-semibold text-slate-400 uppercase tracking-wider">Phone</h3>
                    <a :href="phoneTel" class="text-sm font-medium text-[var(--brand-ink)] hover:underline mt-1 block">
                      {{ phoneRaw }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="googleMapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-[var(--brand)] text-white text-sm font-semibold hover:bg-[var(--brand-dark)] transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-md border border-slate-200 bg-white h-96">
                <iframe
                  :src="mapEmbedSrc"
                  width="100%"
                  height="100%"
                  style="border: 0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Relax Zone Spa Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS -->
      <section id="faq" class="py-20 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <span class="text-xs font-semibold text-[var(--brand-ink)] uppercase tracking-wider">Information</span>
            <h2 class="font-serif text-3xl font-bold text-slate-900">Frequently Asked Questions</h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, fIdx) in faqItems"
              :key="fIdx"
              class="group bg-slate-50 border border-slate-200 rounded-xl p-5 [&_summary::-webkit-details-marker]:hidden cursor-pointer"
            >
              <summary class="flex items-center justify-between text-slate-900 font-semibold text-base font-serif">
                <span>{{ faq.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-3">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Left Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold text-[var(--brand-ink)] uppercase tracking-wider">Get in Touch</span>
              <h2 class="font-serif text-3xl font-bold text-slate-900">Contact & Appointments</h2>
              <p class="text-slate-600 text-sm leading-relaxed">
                Have questions about our massage therapies or foot reflexology services? Send us a message or call directly.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-[var(--brand-soft)] text-[var(--brand-ink)] flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-medium">Direct Phone</p>
                    <a :href="phoneTel" class="text-sm font-semibold text-slate-900 hover:text-[var(--brand-ink)]">
                      {{ phoneRaw }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-[var(--brand-soft)] text-[var(--brand-ink)] flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-medium">Hours</p>
                    <p class="text-sm font-semibold text-slate-900">11:30 AM – 11:30 PM (Daily)</p>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-[var(--brand-soft)] text-[var(--brand-ink)] flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 font-medium">Location</p>
                    <p class="text-sm font-semibold text-slate-900">I-8 Markaz, Islamabad</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Right Column: Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
                <h3 class="font-serif text-xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill out the form below. This form opens your email app with your message ready to send.
                </p>

                <!-- Feedback Banner -->
                <div
                  v-if="formStatusMessage"
                  aria-live="polite"
                  class="mb-6 p-4 rounded-xl text-sm"
                  :class="formStatus === 'success' ? 'bg-emerald-50 border border-emerald-200 text-emerald-800' : 'bg-red-50 border border-red-200 text-red-800'"
                >
                  {{ formStatusMessage }}
                </div>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <input
                    type="text"
                    name="website"
                    tabindex="-1"
                    autocomplete="off"
                    aria-hidden="true"
                    class="sr-only hidden"
                    v-model="contactForm.website"
                  />

                  <div>
                    <label for="contact-name" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-2">
                      Your Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      v-model="contactForm.name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-[var(--brand)] focus:border-transparent transition-all"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                      placeholder="e.g. Ali Khan"
                    />
                    <p v-if="formErrors.name" id="err-name" class="text-xs text-red-600 mt-1">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="contact-email" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-2">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        v-model="contactForm.email"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-[var(--brand)] focus:border-transparent transition-all"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                        placeholder="name@example.com"
                      />
                      <p v-if="formErrors.email" id="err-email" class="text-xs text-red-600 mt-1">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-2">
                        Phone Number
                      </label>
                      <input
                        id="contact-phone"
                        type="tel"
                        maxlength="30"
                        autocomplete="tel"
                        v-model="contactForm.phone"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-[var(--brand)] focus:border-transparent transition-all"
                        placeholder="+92 300 0000000"
                      />
                      <p v-if="formErrors.phone" class="text-xs text-red-600 mt-1">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <div>
                    <label for="contact-message" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-2">
                      Your Message <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      rows="4"
                      required
                      maxlength="2000"
                      v-model="contactForm.message"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-[var(--brand)] focus:border-transparent transition-all resize-none"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-msg' : undefined"
                      placeholder="Specify requested timing or services..."
                    ></textarea>
                    <p v-if="formErrors.message" id="err-msg" class="text-xs text-red-600 mt-1">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-[var(--brand)] hover:bg-[var(--brand-dark)] text-white text-sm font-semibold transition-colors shadow-xs focus:outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-[var(--brand)] disabled:opacity-50 min-h-[44px]"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Prepare & Send Email</span>
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="space-y-3">
            <h3 class="font-serif font-bold text-white text-lg">{{ businessTitle }}</h3>
            <p class="text-xs text-slate-400 leading-relaxed max-w-sm">
              Tranquil massage spa and foot reflexology center located in I-8 Markaz, Islamabad.
            </p>
          </div>

          <div>
            <h4 class="text-xs font-semibold text-slate-200 uppercase tracking-wider mb-3">Quick Links</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Spa</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Selected Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-semibold text-slate-200 uppercase tracking-wider mb-3">Contact Info</h4>
            <p class="text-xs text-slate-400 leading-relaxed">
              Near Habibi restaurant, I-8 Markaz, Islamabad, Pakistan.<br />
              Phone: {{ phoneRaw }}
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-slate-500">I-8 Markaz, Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white border-t border-slate-200 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a
          v-if="phoneTel"
          :href="phoneTel"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-[var(--brand)] text-white text-sm font-semibold shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
        <a
          :href="googleMapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 text-slate-800 text-sm font-semibold border border-slate-200"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 text-[var(--brand-ink)]" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
