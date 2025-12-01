<script setup>
import { onMounted, ref } from 'vue';
import gsap from 'gsap';

const cursor = ref(null);

onMounted(() => {
  // Centraliza o cursor no ponto inicial
  gsap.set(cursor.value, { xPercent: -50, yPercent: -50 });

  // quickTo é uma função nova do GSAP otimizada para performance extrema (evita lag)
  const xTo = gsap.quickTo(cursor.value, "x", { duration: 0.2, ease: "power3" });
  const yTo = gsap.quickTo(cursor.value, "y", { duration: 0.2, ease: "power3" });

  window.addEventListener("mousemove", (e) => {
    xTo(e.clientX);
    yTo(e.clientY);
  });
});
</script>

<template>
  <div ref="cursor" class="custom-cursor"></div>
</template>

<style scoped>
.custom-cursor {
  position: fixed;
  top: 0;
  left: 0;
  width: 20px;
  height: 20px;
  background-color: white;
  border-radius: 50%;
  pointer-events: none; /* Deixa clicar através dele */
  z-index: 9999;
  mix-blend-mode: difference; /* O segredo: inverte a cor do fundo */
}
</style>