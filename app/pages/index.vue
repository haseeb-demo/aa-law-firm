<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: b } = await useFetch('/api/info.json', {
  default: () => ({
    title: 'AA Law Firm',
    category: 'Law firm',
    phone: '+92 315 4211601',
    review_rating: 5,
    review_count: 13,
    timezone: 'Asia/Karachi',
    user_reviews: []
  })
})

// Helper Functions
const clean = (val: any): string => (typeof val === 'string' ? val.trim() : '')
const getToday = () => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  return days[new Date().getDay()]
}

// State
const isMenuOpen = ref(false)
const today = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  today.value = getToday()
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Business Details Computed
const businessTitle = computed(() => b.value?.title || 'AA Law Firm')
const phoneNumber = computed(() => b.value?.phone || '')
const formattedPhone = computed(() => phoneNumber.value.replace(/\s+/g, ''))
const addressStr = computed(() => {
  const addr = b.value?.address
  const comp = b.value?.complete_address
  if (clean(addr)) return addr
  const parts = [comp?.street, comp?.city, comp?.state, comp?.country].filter(Boolean)
  return parts.length ? parts.join(', ') : 'Lahore, Pakistan'
})

// Reviews Logic
const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.slice(0, 6).filter(r => r?.text_original || r?.Description)
})

// Form Handler
const handleContact = () => {
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!formData.value.name || !formData.value.email || !formData.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Enquiry from ${formData.value.name}`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )
  
  const recipient = 'info@aalawfirm.example.com' // Placeholder as emails is null in JSON
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessTitle.value} | Professional Legal Consultation in Lahore`,
  description: `AA Law Firm provides expert legal services and consultation. Highly recommended professional team with 5-star expertise in property and corporate law.`,
  ogTitle: businessTitle.value,
  ogDescription: 'Trusted legal experts providing professional consultation and guidance.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema Org
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: { streetAddress: addressStr.value },
    telephone: phoneNumber.value,
    aggregateRating: {
      ratingValue: b.value?.review_rating || 5,
      reviewCount: b.value?.review_count || 13
    }
  })
])
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 antialiased" style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-2xl font-bold tracking-tight text-slate-900">AA<span class="text-(--brand-ink)">Law</span></span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="px-5 py-2.5 bg-(--brand) text-white text-sm font-semibold rounded-lg hover:bg-(--brand-dark) transition-all shadow-sm">Consultation</a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2 text-slate-600" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 space-y-4 shadow-xl">
        <a href="#about" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-700">About Us</a>
        <a href="#services" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-700">Legal Services</a>
        <a href="#reviews" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-700">Client Reviews</a>
        <a href="#contact" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-700">Contact Us</a>
      </div>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative bg-slate-50 pt-16 pb-24 lg:pt-32 lg:pb-40 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <UBadge color="blue" variant="soft" class="mb-6 rounded-full px-3 py-1">Expert Legal Counsel</UBadge>
              <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6 text-balance">
                Professional Legal Services & Expert Consultation
              </h1>
              <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
                AA Law Firm provides competent and dedicated legal representation. Our specialized team handles complex property, corporate, and civil matters with integrity and expertise in Lahore.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <a :href="`tel:${formattedPhone}`" class="inline-flex items-center justify-center px-8 py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-blue-200/50">
                  <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                  Call Now
                </a>
                <a href="#services" class="inline-flex items-center justify-center px-8 py-4 bg-white text-slate-900 border border-slate-200 font-bold rounded-xl hover:bg-slate-50 transition-all shadow-sm">
                  View Practice Areas
                </a>
              </div>
              <div class="mt-10 flex items-center gap-4 text-sm text-slate-500">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
                </div>
                <span>Trusted by 13+ Satisfied Clients</span>
              </div>
            </div>
            <div class="relative lg:h-[500px]">
              <img 
                src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200" 
                alt="Law firm office interior" 
                class="w-full h-full object-cover rounded-3xl shadow-2xl"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              >
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="p-3 bg-blue-50 rounded-full">
                    <UIcon name="i-lucide-award" class="size-8 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-xl font-bold text-slate-900">5.0 Rating</div>
                    <div class="text-sm text-slate-500">Exceptional Legal Care</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 border-y border-slate-100 bg-white">
        <div class="max-w-7xl mx-auto px-4 flex flex-wrap justify-center gap-8 md:gap-16">
          <div class="flex items-center gap-3">
            <UIcon name="i-lucide-check-circle" class="size-6 text-green-600" />
            <span class="font-medium text-slate-700">Expert Consultation</span>
          </div>
          <div class="flex items-center gap-3">
            <UIcon name="i-lucide-shield" class="size-6 text-blue-600" />
            <span class="font-medium text-slate-700">Professional Team</span>
          </div>
          <div class="flex items-center gap-3">
            <UIcon name="i-lucide-message-square" class="size-6 text-purple-600" />
            <span class="font-medium text-slate-700">Regular Case Updates</span>
          </div>
          <div class="flex items-center gap-3">
            <UIcon name="i-lucide-map-pin" class="size-6 text-red-600" />
            <span class="font-medium text-slate-700">Lahore Based</span>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Committed to Legal Excellence</h2>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                AA Law Firm is built on a foundation of professional competence and dedication. Our legal team is recognized by clients for providing clear, honest, and expert guidance across a variety of legal landscapes. 
              </p>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                Whether you're dealing with property disputes, corporate restructuring, or civil litigation, we prioritize understanding your unique situation to deliver the most effective legal solutions. Our clients consistently highlight our ability to explain complex legal processes in simple, actionable terms.
              </p>
              <ul class="space-y-4">
                <li class="flex items-start gap-3 text-slate-700">
                  <UIcon name="i-lucide-search" class="size-6 text-(--brand-ink) shrink-0" />
                  <span><strong>Thorough Research:</strong> Every case is supported by deep legal precedent analysis.</span>
                </li>
                <li class="flex items-start gap-3 text-slate-700">
                  <UIcon name="i-lucide-users" class="size-6 text-(--brand-ink) shrink-0" />
                  <span><strong>Client-Centric Approach:</strong> We keep you informed and involved at every stage.</span>
                </li>
              </ul>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <img src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=600" alt="Legal documents" class="rounded-2xl shadow-md mt-8" loading="lazy">
              <img src="https://images.unsplash.com/photo-1521791055366-0d553872125f?auto=format&fit=crop&q=80&w=600" alt="Consultation" class="rounded-2xl shadow-md" loading="lazy">
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Our Practice Areas</h2>
            <p class="text-slate-600 max-w-2xl mx-auto">Specialized legal expertise to protect your interests and provide peace of mind.</p>
          </div>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-building" class="size-6 text-blue-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Property Law</h3>
              <p class="text-slate-600">Expert consultation for property disputes, title verifications, and real estate transactions.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-indigo-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-briefcase" class="size-6 text-indigo-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Corporate Services</h3>
              <p class="text-slate-600">Legal support for business formation, contracts, and regulatory compliance matters.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-purple-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-gavel" class="size-6 text-purple-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Civil Litigation</h3>
              <p class="text-slate-600">Strong advocacy and representation in civil court proceedings and legal disputes.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row gap-12 items-center">
            <div class="w-full md:w-1/2">
              <img src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800" alt="Law books" class="rounded-3xl shadow-xl" loading="lazy">
            </div>
            <div class="w-full md:w-1/2">
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Why Clients Trust Us</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="shrink-0 p-3 bg-blue-100 rounded-full h-fit">
                    <UIcon name="i-lucide-star" class="size-5 text-blue-700" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">5-Star Reputation</h4>
                    <p class="text-slate-600">100% positive feedback highlighting our team's professional competence and helpful nature.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 p-3 bg-green-100 rounded-full h-fit">
                    <UIcon name="i-lucide-clock" class="size-5 text-green-700" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Timely Communication</h4>
                    <p class="text-slate-600">Dedicated case managers who keep you updated on progress and legal milestones.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="shrink-0 p-3 bg-amber-100 rounded-full h-fit">
                    <UIcon name="i-lucide-book-open" class="size-5 text-amber-700" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Expert Consultation</h4>
                    <p class="text-slate-600">In-depth guidance tailored to the specific legal frameworks of Punjab and Pakistan.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Client Feedback</h2>
              <p class="text-slate-600">Hear directly from those we've successfully represented.</p>
            </div>
            <div class="bg-white p-4 rounded-xl border border-slate-200 flex items-center gap-6">
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">5.0</div>
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-3 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div class="text-sm text-slate-500 font-medium">13 Reviews</div>
            </div>
          </div>
          
          <div v-if="reviews.length" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-6 rounded-2xl border border-slate-100 flex flex-col shadow-sm">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900 text-sm">{{ review.Name }}</div>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed mb-4 grow italic">"{{ review.text_original || review.Description }}"</p>
              <div class="text-xs text-slate-400">{{ review.When }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Info -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Get in Touch</h2>
              <p class="text-lg text-slate-600 mb-10">
                Ready to discuss your legal needs? Contact us for a professional consultation. Our team is here to provide the support and guidance you deserve.
              </p>
              
              <div class="space-y-6">
                <div v-if="phoneNumber" class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-blue-50 flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-medium text-slate-500">Phone Number</div>
                    <a :href="`tel:${formattedPhone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">{{ phoneNumber }}</a>
                  </div>
                </div>
                
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-blue-50 flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-medium text-slate-500">Legal Office</div>
                    <address class="not-italic text-lg font-bold text-slate-900">{{ addressStr }}</address>
                  </div>
                </div>

                <div v-if="b?.timezone" class="flex items-center gap-4">
                  <div class="size-12 rounded-full bg-blue-50 flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-medium text-slate-500">Serving Since</div>
                    <div class="text-lg font-bold text-slate-900">Standard Business Hours</div>
                  </div>
                </div>
              </div>

              <!-- Map Fallback -->
              <div v-if="b?.latitude" class="mt-12 rounded-2xl overflow-hidden shadow-inner h-64 bg-slate-100 border border-slate-200">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longtitude || b.longitude}`"
                ></iframe>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-white p-8 md:p-10 rounded-3xl border border-slate-200 shadow-xl">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">Briefly describe your case and we'll get back to you.</p>
              
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="formData.website" type="text" name="website" tabindex="-1" autocomplete="off">
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-700 mb-1">Full Name *</label>
                  <input id="name" v-model="formData.name" type="text" required maxlength="100" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-100 focus:border-(--brand-ink) outline-hidden transition-all" placeholder="John Doe">
                </div>

                <div>
                  <label for="email" class="block text-sm font-semibold text-slate-700 mb-1">Email Address *</label>
                  <input id="email" v-model="formData.email" type="email" required maxlength="254" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-100 focus:border-(--brand-ink) outline-hidden transition-all" placeholder="john@example.com">
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-1">Message *</label>
                  <textarea id="message" v-model="formData.message" required rows="4" maxlength="2000" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-blue-100 focus:border-(--brand-ink) outline-hidden transition-all resize-none" placeholder="How can we help you?"></textarea>
                </div>

                <div class="pt-4">
                  <button type="submit" :disabled="formStatus === 'sending'" class="w-full py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg flex items-center justify-center gap-2 disabled:opacity-70">
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin size-5" />
                    {{ formStatus === 'sending' ? 'Opening Email Client...' : 'Send Message' }}
                  </button>
                  <p class="text-[10px] text-center text-slate-400 mt-4">Note: This form opens your email app with your message ready to send.</p>
                </div>
              </form>

              <!-- Success State -->
              <div v-else class="text-center py-12 px-6">
                <div class="size-16 bg-green-50 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-8 text-green-600" />
                </div>
                <h4 class="text-xl font-bold text-slate-900 mb-2">Message Ready</h4>
                <p class="text-slate-600 mb-8 leading-relaxed">
                  Your email application should have opened. If it didn't, please contact us directly at <span class="font-bold text-(--brand-ink)">info@aalawfirm.example.com</span>
                </p>
                <button @click="formStatus = 'idle'" class="text-sm font-semibold text-(--brand-ink) hover:underline">Start over</button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">What legal services do you specialize in?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Our primary practice areas include Property Law, Corporate Consultation, and Civil Litigation. We have extensive experience in handling property title verifications and business legal compliance.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">How can I book a consultation?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                You can call us directly at {{ phoneNumber }} or use the contact form on this website to send an initial enquiry. We typically respond within standard business hours to schedule an appointment.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">Do you offer property verification services?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Yes, property law is one of our key specialties. We provide comprehensive legal verification for property documents to ensure safe and legitimate transactions for our clients.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2">
            <div class="text-white text-2xl font-bold mb-6">AA Law Firm</div>
            <p class="max-w-md text-balance leading-relaxed">
              Professional legal representation and expert consultation services based in Lahore. Committed to providing competent guidance for civil, property, and corporate legal matters.
            </p>
          </div>
          <div>
            <h5 class="text-white font-bold mb-6 uppercase tracking-wider text-xs">Quick Links</h5>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Consultation</a></li>
            </ul>
          </div>
          <div>
            <h5 class="text-white font-bold mb-6 uppercase tracking-wider text-xs">Contact</h5>
            <ul class="space-y-4 text-sm">
              <li class="flex gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-blue-500 shrink-0" />
                <span>{{ addressStr }}</span>
              </li>
              <li class="flex gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-blue-500 shrink-0" />
                <span>{{ phoneNumber }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>Professional Legal Practice</span>
            <span>Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-4 left-4 right-4 z-50 flex gap-3 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${formattedPhone}`" class="flex-1 bg-(--brand) text-white h-14 rounded-2xl shadow-2xl flex items-center justify-center font-bold gap-2">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Us
      </a>
      <a href="#contact" class="flex-1 bg-white text-slate-900 border border-slate-200 h-14 rounded-2xl shadow-2xl flex items-center justify-center font-bold gap-2">
        <UIcon name="i-lucide-mail" class="size-5" />
        Consult
      </a>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Custom transitions */
.fade-up-enter-active {
  transition: all 0.6s ease-out;
}
.fade-up-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
</style>
