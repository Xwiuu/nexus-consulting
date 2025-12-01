<script setup>
import { ref, onMounted } from 'vue';
import gsap from 'gsap';

const textRef = ref(null);
const displacementMap = ref(null); // A referência para o filtro de distorção
const turbulence = ref(null);      // A referência para o filtro de turbulência

onMounted(() => {
  // 1. O "TREMILIQUE" DE ENTRADA (JÁ FUNCIONAVA)
  const tl = gsap.timeline();
  tl.to(displacementMap.value, { 
      attr: { scale: 150 }, // Distorce muito no início
      duration: 0.5, 
      ease: "power2.out" 
  })
  .to(displacementMap.value, { 
      attr: { scale: 0 }, // Volta a zero (normal)
      duration: 1.5, 
      ease: "elastic.out(1, 0.3)" 
  });

  // 2. INTERATIVIDADE DO RATO (CORRIGIDA 🔧)
  // Criamos um objeto proxy para guardar os valores de velocidade
  let proxy = { scale: 0, freq: 0.01 };

  window.addEventListener("mousemove", (e) => {
    // Calculamos a velocidade do rato
    const speedX = Math.abs(e.movementX);
    const speedY = Math.abs(e.movementY);
    const totalSpeed = speedX + speedY;

    // A MÁGICA:
    // Se a velocidade for alta, definimos um valor alto para a distorção.
    // Multiplicamos por 20 para ser MUITO sensível.
    const targetScale = Math.min(totalSpeed * 20, 300); 
    const targetFreq = 0.01 + (totalSpeed * 0.005);

    // Animamos o filtro SVG usando 'attr' (Crucial para funcionar)
    gsap.to(displacementMap.value, {
      attr: { scale: targetScale }, 
      duration: 0.3, // Um pouco de atraso para parecer água
      overwrite: true, // Garante que a nova animação substitui a antiga instantaneamente
      ease: "power2.out"
    });

    // Animamos também a turbulência para a água "ferver"
    gsap.to(turbulence.value, {
      attr: { baseFrequency: targetFreq },
      duration: 0.3,
      overwrite: true
    });
  });

  // Se o rato parar, temos de garantir que a água acalma (volta a zero)
  // Usamos um timeout simples para detetar "paragem"
  let timeout;
  window.addEventListener("mousemove", () => {
    clearTimeout(timeout);
    timeout = setTimeout(() => {
        gsap.to(displacementMap.value, {
            attr: { scale: 0 },
            duration: 1,
            ease: "elastic.out(1, 0.3)"
        });
        gsap.to(turbulence.value, {
            attr: { baseFrequency: 0.01 },
            duration: 1
        });
    }, 100); // Se ficar 100ms sem mexer, reseta
  });
});
</script>

<template>
  <section class="distortion-container">
    
    <svg class="hidden-svg">
      <defs>
        <filter id="liquidFilter">
          <feTurbulence ref="turbulence" baseFrequency="0.01" numOctaves="2" result="warp" />
          <feDisplacementMap ref="displacementMap" in="SourceGraphic" in2="warp" scale="0" xChannelSelector="R" yChannelSelector="G" />
        </filter>
      </defs>
    </svg>

    <div class="content-wrapper">
      <p class="subtitle">THE FUTURE IS FLUID</p>
      <h1 class="liquid-text" ref="textRef">NEXUS</h1>
    </div>

  </section>
</template>

<style scoped>
.distortion-container {
  width: 100vw;
  height: 100vh;
  background-color: #000;
  color: #fff;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
  z-index: 10;
}

/* Esconde o SVG visualmente mas mantém no DOM */
.hidden-svg {
  position: absolute;
  width: 0;
  height: 0;
  overflow: hidden;
}

.content-wrapper {
  text-align: center;
  position: relative;
  z-index: 2;
  /* Garante que o container não bloqueia o rato */
  pointer-events: none; 
}

.subtitle {
  font-family: monospace;
  color: #666;
  letter-spacing: 0.5em;
  margin-bottom: 2rem;
  font-size: 1rem;
  text-transform: uppercase;
}

.liquid-text {
  font-size: 20vw;
  font-weight: 900;
  margin: 0;
  color: #fff;
  text-transform: uppercase;
  line-height: 0.8;
  
  /* LIGAÇÃO DO FILTRO */
  filter: url(#liquidFilter); 
  
  /* Melhora a performance de renderização */
  will-change: filter;
  transform: translateZ(0); 
  
  /* Permitir interação do rato */
  pointer-events: auto; 
}
</style>