<template>
  <div id="app">
    <Transition name="fade">
      <Preloader v-if="isLoading" />
    </Transition>

    <Overlay :visible="overlayVisible" @click="closeOverlays" />

    <PriceModal :visible="priceModalVisible" :product="selectedProduct" @close="closePriceModal" @acquire="openAuth"
      @add-to-cart="addToCart" />

    <CartSidebar :visible="cartVisible" :cart-items="cart" @close="closeCart" @remove="removeFromCart"
      @update-quantity="updateQuantity" @finalize="handleFinalize" />
    <AuthModal :visible="authVisible" @close="closeAuth" />
    <StoryModal :visible="storyVisible" :story="selectedStory" @close="closeStory" />

    <Navigation @open-cart="openCart" @open-auth="openAuth" @open-search="openSearch" :cart-count="cartCount" />
    <Toast :visible="showToast" />
    <SearchModal :visible="searchVisible" @close="closeSearch" />

    <main>
      <Hero />
      <Collections @explore-price="openPriceModal" @open-auth="openAuth" />
      <Bespoke />
      <Testimonials />
      <Manifesto />
      <Stories @open-story="openStory" />
      <Club />
      <Contact />
    </main>

    <ConciergeWidget />
    <ScrollToTop />
    <Footer />
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick, computed } from 'vue'

// UI Components
import Preloader from './components/ui/Preloader.vue'
import Overlay from './components/ui/Overlay.vue'
import PriceModal from './components/ui/PriceModal.vue'
import CartSidebar from './components/ui/CartSidebar.vue'
import ConciergeWidget from './components/ui/ConciergeWidget.vue'
import ScrollToTop from './components/ui/ScrollToTop.vue'
import AuthModal from './components/ui/AuthModal.vue'
import StoryModal from './components/ui/StoryModal.vue'
import Toast from './components/ui/Toast.vue'
import SearchModal from './components/ui/SearchModal.vue'

// Layout Components
import Navigation from './components/layout/Navigation.vue'
import Footer from './components/layout/Footer.vue'

// Section Components
import Hero from './components/sections/Hero.vue'
import Collections from './components/sections/Collections.vue'
import Bespoke from './components/sections/Bespoke.vue'
import Testimonials from './components/sections/Testimonials.vue'
import Manifesto from './components/sections/Manifesto.vue'
import Stories from './components/sections/Stories.vue'
import Club from './components/sections/Club.vue'
import Contact from './components/sections/Contact.vue'

const isLoading = ref(true)
const overlayVisible = ref(false)
const priceModalVisible = ref(false)
const cartVisible = ref(false)
const authVisible = ref(false)
const storyVisible = ref(false)
const selectedProduct = ref(null)
const selectedStory = ref(null)
const cart = ref([])
const showToast = ref(false)
const searchVisible = ref(false)

const cartCount = computed(() => cart.value.reduce((acc, item) => acc + item.quantity, 0))

onMounted(() => {
  // Preloader timeout
  setTimeout(() => {
    isLoading.value = false
    nextTick(() => {
      initScrollAnimations()
    })
  }, 2500)
})

const initScrollAnimations = () => {
  const observerOptions = {
    threshold: 0.1
  }

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('active')
      }
    })
  }, observerOptions)

  // Target sections and specific elements for reveal animation
  const targets = document.querySelectorAll('section > .container, .product-card, .footer-grid, .manifesto-container')
  targets.forEach(target => {
    target.classList.add('reveal')
    observer.observe(target)
  })
}

const handleFinalize = () => {
  closeCart()
  // Small delay for smooth sidebar exit before modal entrance
  setTimeout(() => {
    openAuth()
  }, 400)
}

const openCart = () => {
  cartVisible.value = true
  overlayVisible.value = true
  document.body.style.overflow = 'hidden'
}

const closeCart = () => {
  cartVisible.value = false
  overlayVisible.value = false
  document.body.style.overflow = 'auto'
}

const openPriceModal = (product) => {
  selectedProduct.value = product
  priceModalVisible.value = true
  overlayVisible.value = true
  document.body.style.overflow = 'hidden'
}

const closePriceModal = () => {
  priceModalVisible.value = false
  overlayVisible.value = false
  document.body.style.overflow = 'auto'
}

const openAuth = () => {
  authVisible.value = true
  overlayVisible.value = true
  document.body.style.overflow = 'hidden'
}

const closeAuth = () => {
  authVisible.value = false
  overlayVisible.value = false
  document.body.style.overflow = 'auto'
}

const openSearch = () => {
  searchVisible.value = true
  document.body.style.overflow = 'hidden'
}

const closeSearch = () => {
  searchVisible.value = false
  document.body.style.overflow = 'auto'
}

const openStory = (story) => {
  selectedStory.value = story
  storyVisible.value = true
  document.body.style.overflow = 'hidden'
}

const addToCart = (product) => {
  const existing = cart.value.find(item => item.id === product.id)
  if (existing) {
    existing.quantity++
  } else {
    cart.value.push({ ...product, quantity: 1 })
  }
  closePriceModal()

  // Show premium toast
  showToast.value = true
  setTimeout(() => {
    showToast.value = false
  }, 3000)
}

const removeFromCart = (productId) => {
  cart.value = cart.value.filter(item => item.id !== productId)
}

const updateQuantity = ({ productId, delta }) => {
  const item = cart.value.find(i => i.id === productId)
  if (item) {
    const newQuantity = item.quantity + delta
    if (newQuantity >= 1) {
      item.quantity = newQuantity
    }
  }
}

const closeStory = () => {
  storyVisible.value = false
  document.body.style.overflow = 'auto'
}

const closeOverlays = () => {
  cartVisible.value = false
  priceModalVisible.value = false
  authVisible.value = false
  storyVisible.value = false
  overlayVisible.value = false
  document.body.style.overflow = 'auto'
}
</script>

<style>
/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 1s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

#app {
  overflow-x: hidden;
  width: 100%;
}

main {
  position: relative;
  overflow-x: hidden;
}
</style>
