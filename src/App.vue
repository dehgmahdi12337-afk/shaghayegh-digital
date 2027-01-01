<template>
  <Header v-if="!isMobile" />
  <Desktop v-if="!isMobile" />
  <Mobile v-else />
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import Header from './components/Header.vue'
import Desktop from './components/Desktop.vue'
import Mobile from './components/Mobile.vue'

const isMobile = ref(window.innerWidth < 768)

const syncVersion = () => {
  isMobile.value = window.innerWidth < 768
}

onMounted(() => {
  window.addEventListener('resize', syncVersion)
  syncVersion()
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', syncVersion)
})
</script>
