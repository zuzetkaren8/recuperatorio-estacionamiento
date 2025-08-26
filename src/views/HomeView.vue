<template>
  <section class="hero">
    <div class="container">
      <h2>Bienvenido al Estacionamiento Corporativo</h2>
      <p>Un espacio exclusivo para funcionarios de la empresa, con seguridad y comodidad.</p>
      <a href="/registro" class="btn">Reservar espacio</a>
    </div>
  </section>
  <!-- Beneficios -->
  <section id="beneficios" class="beneficios">
    <div class="container">
      <h3>¿Por qué usar nuestro estacionamiento?</h3>
      <ul>
        <li>✔️ Acceso exclusivo para funcionarios</li>
        <li>✔️ Monitoreo de seguridad 24/7</li>
        <li>✔️ Espacios techados y señalizados</li>
        <li>✔️ Gestión de reservas en línea</li>
      </ul>
    </div>
  </section>

  <!-- Testimonios -->
  <section id="testimonios" class="testimonios">
    <div class="container">
      <h3>Lo que opinan nuestros funcionarios</h3>
      <blockquote>
        "Antes era un problema encontrar estacionamiento, ahora reservo en segundos desde la web."
        <cite>- Carlos Ramírez</cite>
      </blockquote>
      <blockquote>
        "La seguridad y la organización mejoraron mucho. Me da confianza dejar mi auto aquí."
        <cite>- María Torres</cite>
      </blockquote>
    </div>
  </section>
</template>

<script>
// @ is an alias to /src
import HelloWorld from '@/components/HelloWorld.vue'

export default {
  name: 'HomeView',
  components: {
    HelloWorld
  }
}
</script>
<style>
.hero {
  background: #eee;
  text-align: center;
  padding: 4rem 1rem;
}

.hero h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.hero .btn {
  display: inline-block;
  background: #000;
  color: #fff;
  padding: 0.8rem 1.5rem;
  text-decoration: none;
  margin-top: 1rem;
  border-radius: 5px;
}

/* Beneficios */
.beneficios ul {
  list-style: none;
  padding: 1rem 0;
}

.beneficios li {
  margin-bottom: 0.5rem;
}

/* Testimonios */
.testimonios blockquote {
  background: #f9f9f9;
  padding: 1rem;
  margin: 1rem 0;
  border-left: 5px solid #ccc;
}

footer {
  background: #f0f0f0;
  text-align: center;
  padding: 2rem 1rem;
  font-size: 0.9rem;
}

/* ====== RESPONSIVE ====== */
@media (max-width: 768px) {
  .hero h2 {
    font-size: 1.5rem;
  }

  .beneficios ul {
    padding-left: 1rem;
  }

  .testimonios blockquote {
    font-size: 0.95rem;
  }
}
</style>
