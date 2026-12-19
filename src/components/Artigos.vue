<template>
  <div>
    <div class="artigos-premium">
      <hr class="divisor-premium" />
      <h1 class="text-center pb-2 mb-0" id="projetos">
        Projetos
      </h1>
      <p class="text-center subtitulo mb-4">
        Confira meus projetos em destaque no
        <a href="https://github.com/renanjansen" target="_blank" rel="noopener noreferrer">
          GitHub
        </a>
      </p>
      <div class="container">
        <div class="row row-cols-1 row-cols-md-2 g-4 justify-content-center">
          <div v-for="(projeto, index) in projetos" :key="index" class="col">
            <a :href="projeto.link" target="_blank" rel="noopener noreferrer" class="text-decoration-none">
              <div class="card h-100 shadow-sm">
                <div class="card-body">
                  <h5 class="card-title">{{ projeto.titulo }}</h5>
                  <p class="card-text">{{ projeto.descricao }}</p>
                  <div class="d-flex flex-wrap gap-2 mb-3">
                    <span v-for="(tech, i) in projeto.tecnologias" :key="i" class="badge bg-secondary">
                      {{ tech }}
                    </span>
                  </div>
                  <span class="badge bg-primary">Ver no GitHub</span>
                </div>
              </div>
            </a>
          </div>
        </div>
      </div>
    </div>

    <div class="artigos-premium">
      <hr class="divisor-premium" />
      <h1 class="text-center pb-2 mb-0" id="artigos">
        Artigos
      </h1>
      <p class="text-center subtitulo mb-4">
        Compartilho meus conhecimentos e experiências no
        <a href="https://www.linkedin.com/in/renan-jansen-760808191" target="_blank" rel="noopener noreferrer">
          LinkedIn
        </a>
      </p>
      <div class="container">
        <div class="row row-cols-1 row-cols-md-2 g-4">
          <div v-for="(artigo, index) in artigos" :key="index" class="col">
            <a :href="artigo.link" target="_blank" rel="noopener noreferrer" class="text-decoration-none">
              <div class="card h-100 shadow-sm">
                <div class="card-body">
                  <h5 class="card-title">{{ artigo.titulo }}</h5>
                  <h6 class="card-subtitle mb-2 text-muted">{{ artigo.data }}</h6>
                  <p class="card-text">{{ artigo.resumo }}</p>
                  <span class="badge bg-primary">Ler artigo</span>
                </div>
              </div>
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const projetos = [
  {
    titulo: "Ranking SICONFI",
    descricao: "Plataforma SaaS multi-tenant e agnóstica a ERP para auditoria preventiva (Pré-Envio) e monitoramento oficial (Pós-Envio) do Ranking STN/SICONFI, com motor de regras CDD e busca full-text no PostgreSQL.",
    tecnologias: ["Laravel 11", "Vue 3", "PostgreSQL 16", "CDD"],
    link: "https://github.com/renanjansen/ranking-siconfi-showcase"
  }
]

const artigos = [
  {
    titulo: "Normalizar ou Isolar: O que um Code Review me Ensinou",
    resumo: "Reflexões sobre code review, normalização de dados e boas práticas de arquitetura de software.",
    data: "2025",
    link: "https://www.linkedin.com/pulse/normalizar-ou-isolar-o-que-um-code-review-me-ensinou-sobre-jansen-f5d7f/"
  },
  {
    titulo: "Além do Front-end: Como Usamos Configuration-Driven (CDD)",
    resumo: "Explorando a abordagem Configuration-Driven Development para construir aplicações mais flexíveis e escaláveis.",
    data: "2025",
    link: "https://www.linkedin.com/pulse/al%C3%A9m-do-front-end-como-usamos-configuration-driven-cdd-renan-jansen-1maaf/"
  },
  {
    titulo: "Por que Decidimos Reescrever o Coração do Governança",
    resumo: "O processo de decisão e os desafios de reescrever um sistema crítico de governança.",
    data: "2025",
    link: "https://www.linkedin.com/pulse/por-que-decidimos-reescrever-o-cora%C3%A7%C3%A3o-do-governan%C3%A7a-de-renan-jansen-dwdlf/"
  },
  {
    titulo: "O Código da Harmonia: Por que Tantos Programadores Também...",
    resumo: "Uma reflexão sobre a relação entre programação, música e harmonia no desenvolvimento de software.",
    data: "2025",
    link: "https://www.linkedin.com/pulse/o-c%C3%B3digo-da-harmonia-por-que-tantos-programadores-tamb%C3%A9m-renan-jansen-tqejf/"
  },
  {
    titulo: "De Planilhas a uma Rotina 100% Automatizada: Evolução do Ajuste",
    resumo: "Como evoluímos de planilhas manuais para uma rotina 100% automatizada de ajuste, ganhando eficiência e redução de erros operacionais.",
    data: "2025",
    link: "https://www.linkedin.com/pulse/de-planilhas-uma-rotina-100-automatizada-evolu%C3%A7%C3%A3o-do-ajuste-jansen-b8huf/"
  },
  {
    titulo: "Centralização de Retenções na EFD REINF Como Orientada",
    resumo: "Abordagem sobre a centralização de retenções na EFD REINF, com foco em orientação e conformidade fiscal.",
    data: "2025",
    link: "https://www.linkedin.com/pulse/centraliza%C3%A7%C3%A3o-de-reten%C3%A7%C3%B5es-na-efd-reinf-como-orientada-renan-jansen-6qyif/"
  }
]
</script>

<style scoped>
</style>
