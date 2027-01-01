<template>
<header id="hd" :class="{sm:isSmall,open:menuOpen}">
  <div class="bar">
    <a class="logo" :href="brandHref" @click="closeMenu" aria-label="چاپ دیجیتال شقایق"><img src="/assets/img/mobile-brand-logo.webp" alt="چاپ دیجیتال شقایق"></a>
    <nav id="site-nav">
      <a v-for="item in navItems" :key="item.href" :href="item.href" @click="closeMenu">{{item.label}}</a>
    </nav>
    <a class="btn dk" href="#contact">ارسال فایل</a>
    <button class="mnu" id="mn" type="button" aria-label="منو" aria-controls="site-nav" :aria-expanded="menuOpen" @click="toggleMenu"><i></i><i></i></button>
  </div>
</header>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const mobileQuery = window.matchMedia('(max-width:1000px)')
const isMobile = ref(mobileQuery.matches)
const menuOpen = ref(false)
const isSmall = ref(window.scrollY > 60)
const desktopLinks = [
  { label: 'خدمات', href: '#services' },
  { label: 'درباره ما', href: '#about' },
  { label: 'نمونه‌کارها', href: '#works' },
  { label: 'مراحل سفارش', href: '#flow' },
  { label: 'موقعیت مکانی', href: '#contact' },
]
const mobileLinks = [
  { label: 'خدمات', href: '#services-section' },
  { label: 'شبکه‌های اجتماعی', href: '#social' },
  { label: 'موقعیت مکانی', href: '#location' },
]
const navItems = computed(() => isMobile.value ? mobileLinks : desktopLinks)
const brandHref = computed(() => isMobile.value ? '#content' : '#top')

function updateBreakpoint() {
  isMobile.value = mobileQuery.matches
  if (!isMobile.value) menuOpen.value = false
}

function updateScroll() {
  isSmall.value = window.scrollY > 60
}

function handleKeydown(event) {
  if (event.key === 'Escape') menuOpen.value = false
}

function toggleMenu() {
  menuOpen.value = !menuOpen.value
}

function closeMenu() {
  menuOpen.value = false
}

onMounted(() => {
  mobileQuery.addEventListener('change', updateBreakpoint)
  window.addEventListener('scroll', updateScroll, { passive: true })
  document.addEventListener('keydown', handleKeydown)
})

onBeforeUnmount(() => {
  mobileQuery.removeEventListener('change', updateBreakpoint)
  window.removeEventListener('scroll', updateScroll)
  document.removeEventListener('keydown', handleKeydown)
})
</script>
