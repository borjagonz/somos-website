<template>
  <HomeComponent/>
<ScrollToTopButton></ScrollToTopButton>

</template>

<script setup>
import { ref } from 'vue'
import HomeComponent from './components/HomeComponent.vue';
import ScrollToTopButton from './components/ScrollToTopButton.vue';


const menuOpen = ref(false)
const closeMenu = () => { menuOpen.value = false }
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Clarity City';
}
</style>
