<template>
  <div class="habilidades-premium">
    <hr class="divisor-premium" />
    <h1 class="text-center pb-2 mb-0" id="habilidades">
      Habilidades Técnicas
    </h1>
    <div class="container py-4">
      <div class="row g-4">
        <div class="col-md-6">
          <div class="card h-100 shadow-sm">
            <div class="card-body">
              <h5 class="card-title">Back-end</h5>
              <div class="d-flex flex-wrap gap-2">
                <span v-for="(skill, i) in habilidades.backend" :key="i" class="badge skill-badge">{{ skill }}</span>
              </div>
            </div>
          </div>
        </div>
        <div class="col-md-6">
          <div class="card h-100 shadow-sm">
            <div class="card-body">
              <h5 class="card-title">Front-end</h5>
              <div class="d-flex flex-wrap gap-2">
                <span v-for="(skill, i) in habilidades.frontend" :key="i" class="badge skill-badge">{{ skill }}</span>
              </div>
            </div>
          </div>
        </div>
        <div class="col-md-6">
          <div class="card h-100 shadow-sm">
            <div class="card-body">
              <h5 class="card-title">Banco de Dados</h5>
              <div class="d-flex flex-wrap gap-2">
                <span v-for="(skill, i) in habilidades.banco" :key="i" class="badge skill-badge">{{ skill }}</span>
              </div>
            </div>
          </div>
        </div>
        <div class="col-md-6">
          <div class="card h-100 shadow-sm">
            <div class="card-body">
              <h5 class="card-title">Ferramentas & Práticas</h5>
              <div class="d-flex flex-wrap gap-2">
                <span v-for="(skill, i) in habilidades.ferramentas" :key="i" class="badge skill-badge">{{ skill }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const habilidades = {
  backend: ["PHP (7/8)", "Laravel", "Eloquent ORM", "Livewire", "MQTT", "REST APIs", "JWT", "Middlewares", "Blade", "Migrations", "Seeders", "Factories", "Tinker"],
  frontend: ["Vue.js", "JavaScript (ES6+)", "HTML5", "CSS3", "Bootstrap"],
  banco: ["PostgreSQL", "Redis (Caching)", "SQLite", "Modelagem de Dados", "Otimização de Queries SQL"],
  ferramentas: ["Git", "GitHub", "Scrum/Kanban", "Clean Architecture", "TDD", "Docker", "UML", "Linux/Windows"]
}
</script>

<style scoped>
</style>
