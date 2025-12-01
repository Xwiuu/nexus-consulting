<script setup>
import { onMounted, ref } from 'vue';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

const textContainer = ref(null);

onMounted(() => {
  // Seleciona todos os parágrafos dentro desta sessão
  const paragraphs = textContainer.value.querySelectorAll('p');

  paragraphs.forEach((p) => {
    gsap.fromTo(p, 
      { 
        color: "#333", // Começa cinza escuro (quase invisível)
        opacity: 0.5 
      },
      { 
        color: "#fff", // Vira branco puro
        opacity: 1,
        scrollTrigger: {
          trigger: p,
          start: "top 75%", // Começa quando o topo do texto está a 75% da tela
          end: "top 40%",   // Termina quando está mais acima
          scrub: true,      // A animação segue o dedo no scroll (vai e volta)
          // markers: true  // Descomenta se quiseres ver as linhas de debug
        }
      }
    );
  });
});
</script>

<template>
  <section class="about-section" ref="textContainer">
    <div class="content">
      <p class="highlight-text">Nós não prevemos o futuro.</p>
      <p class="highlight-text">Nós construímo-lo.</p>
      <p class="body-text">
        A Nexus é uma consultoria desenhada para o caos digital. 
        Num mundo onde a atenção é a moeda mais valiosa, 
        o silêncio é a nossa estratégia e o impacto é a nossa voz.
      </p>
      <p class="body-text">
        Minimalismo não é ausência. É a remoção do desnecessário 
        para que o essencial possa gritar.
      </p>
    </div>
  </section>
</template>

<style scoped>
.about-section {
  min-height: 100vh; /* Ocupa pelo menos uma tela inteira */
  width: 100%;
  background-color: #050505;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 100px 20px;
}

.content {
  max-width: 800px;
  text-align: left; /* Alinhamento à esquerda estilo editorial */
}

.highlight-text {
  font-size: 3rem; /* Títulos grandes */
  font-weight: 700;
  line-height: 1.2;
  margin-bottom: 30px;
  letter-spacing: -1px;
}

.body-text {
  font-size: 1.5rem; /* Texto de corpo grande e legível */
  line-height: 1.6;
  margin-bottom: 40px;
  font-weight: 300;
}
</style>