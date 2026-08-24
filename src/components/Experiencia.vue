<template>
  <div class="experiencia-premium">
    <hr class="divisor-premium" />
    <h1 class="text-center pb-2 mb-0" id="experiencia">
      Experiência Profissional
    </h1>
    <div class="container py-4">
      <div class="row g-4">
        <div v-for="(exp, index) in experiencias" :key="index" class="col-12">
          <div class="card h-100 shadow-sm">
            <div class="card-body">
              <div class="d-flex flex-wrap justify-content-between align-items-start mb-2">
                <div>
                  <h5 class="card-title mb-1">{{ exp.cargo }}</h5>
                  <h6 class="card-subtitle mb-1">{{ exp.empresa }}</h6>
                </div>
                <span class="badge periodo-badge">{{ exp.periodo }}</span>
              </div>
              <ul class="mb-0">
                <li v-for="(item, i) in exp.descricao" :key="i" class="card-text">{{ item }}</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const experiencias = [
  {
    cargo: "Programador de Sistemas da Informação",
    empresa: "DBSELLER Serviços de Informática Ltda.",
    periodo: "05/2022 - Atual",
    descricao: [
      "Atuação na manutenção evolutiva e corretiva de 2 sistemas web de grande porte em PHP/Laravel.",
      "Redução de 25% no tempo médio de resolução de chamados (de 4h para 3h) mediante otimização de queries SQL e estratégias de caching com Redis.",
      "Desenvolvimento e estruturação de endpoints RESTful com autenticação JWT, realizando integração com interfaces em Vue.js.",
      "Padronização e versionamento do banco de dados PostgreSQL utilizando Migrations, Seeders e Factories."
    ]
  },
  {
    cargo: "Programador de Sistemas da Informação",
    empresa: "Bitix Serviços de Tecnologia",
    periodo: "01/2022 - 09/2022",
    descricao: [
      "Manutenção e refatoração de aplicação PHP legada, corrigindo vulnerabilidades de segurança e otimizando performance.",
      "Reestruturação de 15% da base de código para Orientação a Objetos (POO), eliminando duplicidades e aumentando a reusabilidade.",
      "Colaboração ativa com a equipe de front-end para integração contínua de APIs com JavaScript."
    ]
  },
  {
    cargo: "Estagiário em Desenvolvimento Web",
    empresa: "Bitix Serviços de Tecnologia",
    periodo: "10/2021 - 01/2022",
    descricao: [
      "Suporte na manutenção de aplicações PHP/JavaScript, resolvendo mais de 20 bugs reportados por usuários finais.",
      "Apoio na documentação técnica de processos e migração progressiva de código procedural para POO."
    ]
  }
]
</script>

<style scoped>
</style>
