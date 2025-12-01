<script setup>
import HeroSection from './components/HeroSection.vue';
import AboutSection from './components/AboutSection.vue';
import LabSection from './components/LabSection.vue';
import ServicesSection from './components/ServicesSection.vue';
import DistortionSection from './components/DistortionSection.vue';
import FooterSection from './components/FooterSection.vue'; // <--- O Final
import TheCursor from './components/TheCursor.vue';
</script>

<template>
  <TheCursor />
  
  <main class="main-container">
    <HeroSection />
    <AboutSection />
    <LabSection />
    <ServicesSection />
    <DistortionSection />
    <FooterSection /> </main>
</template>

<style>
/* CSS GLOBAL (Se já tens o do passo anterior, mantém. Senão, usa este básico) */
:root {
  background-color: #050505;
  color: #fff;
}
#app {
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  width: 100vw;
  overflow-x: hidden;
}
body {
  margin: 0; padding: 0; min-width: 320px; min-height: 100vh; overflow-x: hidden;
}
* { box-sizing: border-box; }
</style>