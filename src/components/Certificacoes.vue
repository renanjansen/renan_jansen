<template>
  <div class="certificacoes-premium">
    <hr class="divisor-premium" />
    <h1 class="text-center pb-2 mb-0" id="certificacoes">
      Certificações
    </h1>
    <p class="text-center subtitulo mb-4">
      Veja todas as minhas certificações no{" "}
      <a href="https://www.linkedin.com/in/renan-jansen-760808191" target="_blank" rel="noopener noreferrer">
        LinkedIn
      </a>
    </p>
    <div class="container">
      <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
        <div v-for="(cert, index) in certificacoes" :key="index" class="col">
          <div class="card h-100 shadow-sm">
            <div class="card-body">
              <h5 class="card-title">{{ cert.titulo }}</h5>
              <h6 class="card-subtitle mb-2 text-muted">{{ cert.instituicao }} • {{ cert.ano }}</h6>
              <p class="card-text">{{ cert.descricao }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const certificacoes = [
  {
    titulo: "Laravel 10 Real Time Livewire-MQTT",
    instituicao: "Udemy",
    ano: "2025",
    descricao: "Chat multilíngue em tempo real, protocolo MQTT e Livewire."
  },
  {
    titulo: "PostgreSQL: Administração Avançada",
    instituicao: "Udemy",
    ano: "2024",
    descricao: "Administração avançada de banco de dados PostgreSQL."
  },
  {
    titulo: "Projeto de Sistemas Web",
    instituicao: "IFRS",
    ano: "2024",
    descricao: "Engenharia de Requisitos, Modelagem de Dados e UML."
  },
  {
    titulo: "Dev Web Avançado PHP, Laravel e Vue.js",
    instituicao: "Udemy",
    ano: "2023",
    descricao: "APIs RESTful, JWT, Eloquent, Exports (XLSX/PDF) e Vue.js."
  },
  {
    titulo: "Pós-Graduação em Engenharia de Software",
    instituicao: "Faculdade FOCUS",
    ano: "2023 - 2024",
    descricao: "Pós-graduação concluída em Engenharia de Software."
  },
  {
    titulo: "Pós-Graduação em Administração de Banco de Dados",
    instituicao: "Faculdade FOCUS",
    ano: "2025 - 2026",
    descricao: "Pós-graduação concluída em Administração de Banco de Dados."
  }
]
</script>

<style scoped>
</style>
