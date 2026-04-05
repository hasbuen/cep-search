<template>
  <div id="app" class="app-shell">
    <section class="hero is-primary is-bold">
      <div class="hero-body">
        <div class="container">
          <h1 class="title">Consulta CEP</h1>
          <p class="subtitle">Busque endereços no ViaCEP com uma experiência simples e rápida.</p>
        </div>
      </div>
    </section>

    <section class="section app-content">
      <div class="container is-max-desktop">
        <div class="tabs is-boxed is-fullwidth app-tabs">
          <ul>
            <li :class="{ 'is-active': $route.path === '/' }">
              <router-link to="/">Consultar</router-link>
            </li>
            <li :class="{ 'is-active': $route.path === '/sobre' }">
              <router-link to="/sobre">Sobre</router-link>
            </li>
          </ul>
        </div>

        <router-view />
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'App',
}
</script>

<style scoped>
.app-shell {
  min-height: 100vh;
  background: linear-gradient(180deg, #f5f7fb 0%, #eef2ff 100%);
}

.hero {
  box-shadow: 0 2px 14px rgba(0, 0, 0, 0.1);
}

.app-content {
  padding-top: 1.5rem;
}

.app-tabs {
  margin-bottom: 1rem;
}
</style>
