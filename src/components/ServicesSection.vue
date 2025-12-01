<script setup>
import { onMounted, ref } from 'vue';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

const sectionRef = ref(null);
const triggerRef = ref(null);
const introContent = ref(null);

// Refs para o Botão Magnético
const magneticBtn = ref(null);
const btnText = ref(null);
const btnFill = ref(null);

onMounted(() => {
  const pinWrap = sectionRef.value;
  const horizontalScrollLength = pinWrap.scrollWidth - window.innerWidth;

  // 1. Animação de Entrada
  gsap.from(introContent.value.children, {
    y: 100, opacity: 0, duration: 1.5, stagger: 0.2, ease: "power3.out",
    scrollTrigger: {
      trigger: triggerRef.value, start: "top 60%", toggleActions: "play none none reverse"
    }
  });

  // 2. Scroll Horizontal
  gsap.to(pinWrap, {
    x: -horizontalScrollLength, ease: "none",
    scrollTrigger: {
      trigger: triggerRef.value, pin: true, scrub: 1, start: "top top", end: "+=4000", invalidateOnRefresh: true
    }
  });

  // 3. LÓGICA DO BOTÃO MAGNÉTICO (Física Apple)
  const btn = magneticBtn.value;
  const text = btnText.value;
  const fill = btnFill.value;

  // GSAP QuickTo para performance máxima (sem lag)
  const xTo = gsap.quickTo(btn, "x", { duration: 1, ease: "elastic.out(1, 0.3)" });
  const yTo = gsap.quickTo(btn, "y", { duration: 1, ease: "elastic.out(1, 0.3)" });
  
  // Move o texto um pouco menos para criar profundidade (Parallax dentro do botão)
  const xToText = gsap.quickTo(text, "x", { duration: 1, ease: "elastic.out(1, 0.3)" });
  const yToText = gsap.quickTo(text, "y", { duration: 1, ease: "elastic.out(1, 0.3)" });

  btn.addEventListener("mousemove", (e) => {
    const { clientX, clientY } = e;
    const { left, top, width, height } = btn.getBoundingClientRect();
    
    // Calcula a distância do mouse ao centro do botão
    const x = clientX - (left + width / 2);
    const y = clientY - (top + height / 2);

    // Aplica o movimento magnético
    xTo(x * 0.5); // O botão move-se 50% da distância do mouse
    yTo(y * 0.5);
    xToText(x * 0.3); // O texto move-se um pouco menos
    yToText(y * 0.3);
  });

  btn.addEventListener("mouseleave", () => {
    // Solta o ímã (volta pro centro)
    xTo(0); yTo(0);
    xToText(0); yToText(0);
  });

  // Efeito de Hover (Preencher cor + Trocar Texto)
  btn.addEventListener("mouseenter", () => {
    gsap.to(fill, { scale: 1, duration: 0.4, ease: "power2.out" }); // Círculo preto cresce
    gsap.to(text, { color: "#fff", duration: 0.2 }); // Texto vira branco
    
    // Troca o texto animado
    gsap.to(text, { 
        y: -20, opacity: 0, duration: 0.2, 
        onComplete: () => {
            text.innerText = "LET'S TALK";
            gsap.set(text, { y: 20 });
            gsap.to(text, { y: 0, opacity: 1, duration: 0.2 });
        }
    });
  });

  btn.addEventListener("mouseleave", () => {
    gsap.to(fill, { scale: 0, duration: 0.4, ease: "power2.out" }); // Círculo preto encolhe
    gsap.to(text, { color: "#000", duration: 0.2 }); // Texto vira preto

    // Destroca o texto
    gsap.to(text, { 
        y: -20, opacity: 0, duration: 0.2, 
        onComplete: () => {
            text.innerText = "START";
            gsap.set(text, { y: 20 });
            gsap.to(text, { y: 0, opacity: 1, duration: 0.2 });
        }
    });
  });
});
</script>

<template>
  <div class="scroll-trigger-wrap" ref="triggerRef">
    <section class="horizontal-scroll-section" ref="sectionRef">
      
      <div class="card intro-card">
        <div class="intro-content-wrapper" ref="introContent">
          <p class="tiny-label">(OUR EXPERTISE)</p>
          <h2 class="giant-title">SERVICES</h2>
          
          <div class="scroll-instruction-v2">
            <div class="scroll-circle">
                <div class="scroll-dot"></div>
            </div>
            <span>SCROLL TO EXPLORE</span>
          </div>
        </div>
      </div>

      <div class="card service-card">
        <div class="content-box">
          <div class="card-header"><span class="num">01</span><span class="label">STRATEGY</span></div>
          <h3 class="service-title">FOUNDATION</h3>
          <p class="service-desc">Transformamos incerteza em planos de batalha precisos.</p>
        </div>
      </div>

      <div class="card service-card">
        <div class="content-box">
          <div class="card-header"><span class="num">02</span><span class="label">DESIGN</span></div>
          <h3 class="service-title">AESTHETICS</h3>
          <p class="service-desc">O invisível torna-se visível. Interfaces que são sentidas.</p>
        </div>
      </div>

      <div class="card service-card">
        <div class="content-box">
          <div class="card-header"><span class="num">03</span><span class="label">ENGINEERING</span></div>
          <h3 class="service-title">TECHNOLOGY</h3>
          <p class="service-desc">Código limpo e escalável para um mundo complexo.</p>
        </div>
      </div>

       <div class="card end-card">
          <div class="cta-container">
            <h2 class="giant-title white">READY?</h2>
            
            <div class="magnetic-area" ref="magneticBtn">
                <div class="btn-fill" ref="btnFill"></div>
                <span class="btn-text" ref="btnText">START</span>
            </div>
          </div>
       </div>

    </section>
  </div>
</template>

<style scoped>
/* RESET & LAYOUT */
.scroll-trigger-wrap { width: 100vw; height: 100vh; background-color: #e8e8e8; color: #111; position: relative; overflow: hidden; margin: 0; padding: 0; left: 0; }
.horizontal-scroll-section { display: flex; flex-wrap: nowrap; height: 100vh; width: fit-content; will-change: transform; }
.card { width: 100vw; height: 100vh; display: flex; flex-direction: column; justify-content: center; padding: 0 10vw; position: relative; box-sizing: border-box; }
.tiny-label { font-size: 0.9rem; letter-spacing: 0.3em; margin-bottom: 2rem; color: #666; text-transform: uppercase; }
.giant-title { font-size: 15vw; font-weight: 800; letter-spacing: -0.05em; line-height: 0.8; margin: 0 0 4rem 0; color: #000; }
.content-box { max-width: 1400px; width: 100%; }
.card-header { display: flex; justify-content: space-between; border-bottom: 2px solid #000; padding-bottom: 20px; margin-bottom: 40px; font-family: monospace; font-size: 1.2rem; }
.service-title { font-size: 10vw; font-weight: 400; letter-spacing: -0.04em; line-height: 1; margin-bottom: 30px; }
.service-desc { font-size: 1.8rem; line-height: 1.5; color: #444; max-width: 600px; margin-left: auto; }

/* --- NOVO: SCROLL INDICATOR V2 --- */
.scroll-instruction-v2 { display: flex; align-items: center; gap: 20px; font-size: 0.9rem; letter-spacing: 0.2em; color: #888; }
.scroll-circle { width: 40px; height: 40px; border: 1px solid #999; border-radius: 50%; display: flex; justify-content: center; align-items: center; }
.scroll-dot { width: 4px; height: 4px; background-color: #000; border-radius: 50%; animation: scrollAnim 1.5s infinite; }

@keyframes scrollAnim {
    0% { transform: translateY(-5px); opacity: 0; }
    50% { opacity: 1; }
    100% { transform: translateY(5px); opacity: 0; }
}

/* --- NOVO: BOTÃO MAGNÉTICO --- */
.end-card { background-color: #000; color: #fff; align-items: center; justify-content: center; }
.giant-title.white { color: #fff; margin-bottom: 2rem; }

/* Área invisível grande para capturar o mouse mais cedo */
.magnetic-area {
    width: 180px; 
    height: 180px;
    background-color: #fff; /* Fundo Branco Padrão */
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    position: relative;
    overflow: hidden; /* Importante para o efeito de fill */
    z-index: 10;
}

/* O circulo preto que cresce dentro */
.btn-fill {
    position: absolute;
    top: 50%; left: 50%;
    width: 200%; height: 200%; /* Maior que o botão para cobrir tudo */
    background-color: #000; /* Cor do Hover */
    border-radius: 50%;
    transform: translate(-50%, -50%) scale(0); /* Começa invisível */
    transform-origin: center;
    pointer-events: none;
    z-index: 0;
}

.btn-text {
    position: relative;
    z-index: 1;
    color: #000;
    font-weight: 700;
    font-size: 1.2rem;
    pointer-events: none;
    user-select: none;
}
</style>