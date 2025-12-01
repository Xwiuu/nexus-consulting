<script setup>
import { onMounted, ref } from 'vue';
import gsap from 'gsap';

const heroContainer = ref(null);
const titleLine1 = ref(null);
const titleLine2 = ref(null);
const subtitle = ref(null);

onMounted(() => {
  const tl = gsap.timeline();

  // 1. Animação de Entrada (Reveal)
  // O texto sai de baixo (y: 100) e a opacidade vai de 0 a 1
  tl.fromTo([titleLine1.value, titleLine2.value], 
    { y: 100, opacity: 0 },
    { 
      y: 0, 
      opacity: 1, 
      duration: 2, 
      stagger: 0.3, 
      ease: "power3.out" 
    }
  )
  .fromTo(subtitle.value, 
    { opacity: 0, y: 20 },
    { opacity: 1, y: 0, duration: 1.5, ease: "power2.out" }, 
    "-=1" // Começa 1 segundo antes da animação anterior acabar
  );

  // 2. Interatividade (Parallax Mouse Move)
  // O texto move-se subtilmente contra a direção do rato
  heroContainer.value.addEventListener('mousemove', (e) => {
    const x = (window.innerWidth - e.pageX * 2) / 50; // Dividido por 50 para ser subtil
    const y = (window.innerHeight - e.pageY * 2) / 50;

    gsap.to([titleLine1.value, titleLine2.value], {
      x: x,
      y: y,
      duration: 1,
      ease: "power2.out"
    });
    
    // O subtítulo move-se um pouco mais rápido para criar profundidade
    gsap.to(subtitle.value, {
      x: x * 1.5,
      y: y * 1.5,
      duration: 1,
      ease: "power2.out"
    });
  });
});
</script>

<template>
  <section class="hero" ref="heroContainer">
    <div class="hero-content">
      <h1 class="title">
        <span class="line" ref="titleLine1">NEXUS</span>
        <span class="line" ref="titleLine2">VISION</span>
      </h1>
      
      <div class="subtitle-wrapper" ref="subtitle">
        <p>Strategic Futures & Beyond</p>
        <div class="line-deco"></div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
  z-index: 10;
}

.hero-content {
  text-align: center;
  mix-blend-mode: difference; /* Garante visibilidade se mudarmos o fundo depois */
}

.title {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 2rem;
}

.line {
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  font-weight: 200; /* Super fino (Thin) */
  font-size: 8vw;   /* Tamanho responsivo gigante */
  letter-spacing: 0.5em; /* O espaçamento minimalista */
  line-height: 1.1;
  color: #fff;
  text-transform: uppercase;
  display: block;
  /* Nota: O display block é importante para o GSAP mover as linhas individualmente */
}

/* Ajuste fino para a segunda linha não ficar desalinhada visualmente por causa do letter-spacing */
.line:last-child {
  margin-right: -0.5em; 
}

.subtitle-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.subtitle-wrapper p {
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  color: #888;
  font-weight: 400;
}

.line-deco {
  width: 1px;
  height: 60px;
  background-color: #444;
}
</style>