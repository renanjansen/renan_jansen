<template>
  <div class="conteiner-fluid text-center sobre-mim-premium mb-0">
    <img :src="perfil" class="border rounded-circle img-fluid border-dark border-5" alt="Foto de perfil de Renan Jansen"/>
    <h1 id="sobre-mim" class="pb-3 pt-4 fs-1">Olá, eu sou Renan Jansen</h1>
    <p class="cargo">Desenvolvedor Back-end PHP / Laravel (com Vue.js)</p>
    <p class="localizacao">Rio de Janeiro, RJ</p>
    <p>Desenvolvedor Back-end com experiência consistente em PHP e Laravel, atuando na manutenção, refatoração e evolução de sistemas de informação em produção. Especialista na aplicação de boas práticas de arquitetura de software (SOLID, Padrões de Projeto, Clean Architecture), alcançando redução de ~30% no tempo de correção de bugs.</p>
    <p>Domínio avançado de Eloquent ORM, Migrations, Middlewares, Autenticação JWT e construção de APIs RESTful. Experiência na integração de back-end Laravel com front-end reativo em Vue.js. Formação robusta com Pós-graduação em Engenharia de Software e em Administração de Banco de Dados, aliando visão arquitetural a alto desempenho em persistência de dados.</p>
  </div>
</template>

<script setup>
import perfil from '../assets/img/perfil.jpg'
</script>

<style scoped>
</style>
