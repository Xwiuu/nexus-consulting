<script setup>
import { onMounted, ref } from 'vue';
import gsap from 'gsap';

const footerRef = ref(null);
const marqueeInner = ref(null);
const ctaText = ref(null);
const btnTop = ref(null);

onMounted(() => {
  // 1. MARQUEE INFINITO (Texto que corre em baixo)
  // Duplicamos o conteúdo via CSS/HTML, aqui animamos o xPercent
  gsap.to(marqueeInner.value, {
    xPercent: -50, // Move metade do caminho
    repeat: -1,    // Repete para sempre
    duration: 10,  // Velocidade (quanto menor, mais rápido)
    ease: "linear"
  });

  // 2. TÍTULO MAGNÉTICO "LET'S WORK"
  const cta = ctaText.value;
  const xTo = gsap.quickTo(cta, "x", { duration: 0.5, ease: "power3" });
  const yTo = gsap.quickTo(cta, "y", { duration: 0.5, ease: "power3" });

  // Quando o rato mexe dentro do footer
  footerRef.value.addEventListener("mousemove", (e) => {
    const { clientX, clientY } = e;
    const { width, height, top, left } = footerRef.value.getBoundingClientRect();
    
    // Calculamos o centro
    const x = clientX - (left + width / 2);
    const y = clientY - (top + height / 2);

    // O texto move-se um pouco na direção do rato
    xTo(x * 0.1); 
    yTo(y * 0.2);
  });

  // Reset quando sai
  footerRef.value.addEventListener("mouseleave", () => {
    xTo(0);
    yTo(0);
  });
});

// Função para subir ao topo suavemente
const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' });
};
</script>

<template>
  <footer class="footer-section" ref="footerRef">
    
    <div class="footer-content">
      <div class="cta-wrapper">
        <p class="tiny-label">GOT A PROJECT?</p>
        <h2 class="giant-cta" ref="ctaText">LET'S<br>WORK</h2>
      </div>

      <div class="footer-links">
        <div class="col">
          <h3>CONTACT</h3>
          <a href="#">hello@nexus.com</a>
          <a href="#">+1 555 000 000</a>
        </div>
        <div class="col">
          <h3>SOCIALS</h3>
          <a href="#" class="link-hover">Instagram</a>
          <a href="#" class="link-hover">LinkedIn</a>
          <a href="#" class="link-hover">Twitter/X</a>
        </div>
        <div class="col">
          <button class="btn-top" @click="scrollToTop" ref="btnTop">
            ↑ TOP
          </button>
        </div>
      </div>
    </div>

    <div class="marquee-container">
      <div class="marquee-inner" ref="marqueeInner">
        <span>NEXUS CONSULTING © 2025 • FUTURE IS NOW • DESIGN STRATEGY • </span>
        <span>NEXUS CONSULTING © 2025 • FUTURE IS NOW • DESIGN STRATEGY • </span>
        <span>NEXUS CONSULTING © 2025 • FUTURE IS NOW • DESIGN STRATEGY • </span>
        <span>NEXUS CONSULTING © 2025 • FUTURE IS NOW • DESIGN STRATEGY • </span>
      </div>
    </div>

  </footer>
</template>

<style scoped>
.footer-section {
  width: 100vw;
  min-height: 100vh; /* Ocupa a tela toda */
  background-color: #050505; /* Preto Fundo */
  color: #fff;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 100px 5vw 20px 5vw;
  position: relative;
  overflow: hidden;
  z-index: 20; /* Fica acima da distorção */
}

/* --- CTA GIGANTE --- */
.cta-wrapper {
  text-align: center;
  flex-grow: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  cursor: pointer; /* Indica que é clicável (fictício) */
}

.tiny-label {
  font-family: monospace;
  color: #666;
  letter-spacing: 0.3em;
  margin-bottom: 20px;
}

.giant-cta {
  font-size: 15vw; /* Enorme */
  line-height: 0.8;
  font-weight: 800;
  margin: 0;
  transition: color 0.3s;
}

/* Efeito Hover no Título: Fica Outline (só borda) */
.giant-cta:hover {
  color: transparent;
  -webkit-text-stroke: 2px #fff;
}

/* --- LINKS --- */
.footer-links {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 100px;
  font-family: monospace;
  text-transform: uppercase;
}

.col {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.col h3 {
  color: #555;
  font-size: 0.9rem;
  margin-bottom: 10px;
}

.col a {
  color: #fff;
  text-decoration: none;
  font-size: 1.1rem;
  transition: opacity 0.3s;
}

.col a:hover {
  opacity: 0.5;
}

/* Botão Subir */
.btn-top {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  border: 1px solid #333;
  background: transparent;
  color: #fff;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.3s;
}

.btn-top:hover {
  background: #fff;
  color: #000;
  transform: scale(1.1);
}

/* --- MARQUEE INFINITO --- */
.marquee-container {
  width: 100%;
  overflow: hidden;
  border-top: 1px solid #222;
  padding-top: 20px;
  padding-bottom: 10px;
}

.marquee-inner {
  display: flex;
  white-space: nowrap; /* Impede quebra de linha */
  width: max-content; /* Largura baseada no conteúdo */
}

.marquee-inner span {
  font-size: 1rem;
  font-weight: 600;
  padding-right: 50px; /* Espaço entre repetições */
  color: #444;
}
</style>