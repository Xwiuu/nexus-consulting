<script setup>
import { ref, onMounted } from 'vue';
import gsap from 'gsap';

// Dados dos "experimentos" do Lab
const projects = [
  { id: 1, name: "QUANTUM CORE", category: "Hardware", img: "https://images.unsplash.com/photo-1635070041078-e363dbe005cb?q=80&w=600&auto=format&fit=crop" },
  { id: 2, name: "NEURAL SYNC", category: "R&D", img: "https://images.unsplash.com/photo-1550751827-4bd374c3f58b?q=80&w=600&auto=format&fit=crop" },
  { id: 3, name: "SILENT DATA", category: "Encryption", img: "https://images.unsplash.com/photo-1518770660439-4636190af475?q=80&w=600&auto=format&fit=crop" },
  { id: 4, name: "VOID WALKER", category: "Mobility", img: "https://images.unsplash.com/photo-1534972195531-d756b9bfa9f2?q=80&w=600&auto=format&fit=crop" }
];

const revealContainer = ref(null);
const revealImg = ref(null);

// Guarda qual imagem deve ser mostrada
const currentImg = ref(projects[0].img);

onMounted(() => {
  // Configura a movimentação rápida da imagem (performance pura)
  const xTo = gsap.quickTo(revealContainer.value, "left", { duration: 0.4, ease: "power3" });
  const yTo = gsap.quickTo(revealContainer.value, "top", { duration: 0.4, ease: "power3" });

  // Move a imagem oculta seguindo o rato
  window.addEventListener('mousemove', (e) => {
    xTo(e.clientX);
    yTo(e.clientY);
  });
});

// Quando entra no item da lista
const onHover = (imgUrl) => {
  currentImg.value = imgUrl; // Troca a URL da imagem
  
  // Anima a aparição da imagem
  gsap.to(revealContainer.value, {
    opacity: 1,
    scale: 1,
    rotation: Math.random() * 10 - 5, // Leve rotação aleatória para dar dinamismo
    duration: 0.4,
    ease: "power2.out"
  });
};

// Quando sai da lista
const onLeave = () => {
  // Esconde a imagem
  gsap.to(revealContainer.value, {
    opacity: 0,
    scale: 0.5,
    duration: 0.3,
    ease: "power2.in"
  });
};
</script>

<template>
  <section class="lab-section">
    <div class="lab-header">
      <h2>NEXUS LABS</h2>
      <span class="lab-id">[CLASSIFIED]</span>
    </div>

    <div class="reveal-image-wrapper" ref="revealContainer">
      <div class="reveal-image-inner" :style="{ backgroundImage: `url(${currentImg})` }" ref="revealImg"></div>
    </div>

    <ul class="project-list" @mouseleave="onLeave">
      <li v-for="project in projects" :key="project.id" class="project-item" @mouseenter="onHover(project.img)">
        <div class="project-info">
          <span class="project-name">{{ project.name }}</span>
          <span class="project-cat">{{ project.category }}</span>
        </div>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.lab-section {
  padding: 100px 40px;
  background-color: #050505;
  color: #fff;
  position: relative;
  z-index: 1; /* Garante que fique acima de fundos simples */
}

.lab-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 60px;
  border-bottom: 1px solid #333;
  padding-bottom: 20px;
}

h2 {
  font-size: 2rem;
  font-weight: 300;
  letter-spacing: -1px;
}

.lab-id {
  font-family: monospace;
  color: #555;
}

/* A Lista Minimalista */
.project-list {
  list-style: none;
  padding: 0;
}

.project-item {
  border-bottom: 1px solid #222;
  padding: 40px 0;
  cursor: pointer;
  transition: opacity 0.3s;
}

/* Quando passa o mouse na lista, os itens NÃO focados ficam transparentes */
.project-list:hover .project-item {
  opacity: 0.3;
}
.project-list:hover .project-item:hover {
  opacity: 1; /* O item focado fica 100% visível */
}

.project-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.project-name {
  font-size: 4vw; /* Texto Grande */
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: -2px;
  transition: transform 0.3s;
}

.project-item:hover .project-name {
  transform: translateX(20px); /* Move levemente para a direita */
}

.project-cat {
  font-family: monospace;
  color: #666;
}

/* O Container da Imagem Flutuante */
.reveal-image-wrapper {
  position: fixed; /* Fixo na tela para seguir o mouse livremente */
  top: 0;
  left: 0;
  width: 300px;
  height: 400px;
  pointer-events: none; /* O mouse ignora a imagem, senão pisca */
  opacity: 0;
  transform: translate(-50%, -50%) scale(0.5); /* Centraliza no cursor */
  z-index: 10;
  overflow: hidden;
}

.reveal-image-inner {
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
}
</style>