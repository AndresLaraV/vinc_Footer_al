<template>
  <footer class="pie-pagina">
    <!-- Logos -->
    <div class="pie-logos">
      <img src="@/assets/P_Sevee.svg" alt="SEVEE" />
      <img src="@/assets/P_IAEN.svg" alt="IAEN" />
      <img src="@/assets/P_Uce.svg" alt="UCE" />
      <img src="@/assets/P_Ac.svg" alt="Ágora Ciudadana" />
    </div>

    <!-- Copyright -->
    <div class="pie-derechos">Copyright © {{ anio }} | Derechos reservados</div>
  </footer>
</template>

<script setup>
const anio = new Date().getFullYear();
</script>

<style scoped>
.pie-pagina {
  background: linear-gradient(to bottom, #1c1c1c, #2b2b2b);
  width: 100%;
  margin-top: auto;
}

.pie-logos {
  display: flex;
  align-items: center;
  justify-content: space-around;
  padding: 1.5rem 2rem;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.pie-logos img {
  max-height: 55px;
  max-width: 180px;
  object-fit: contain;
}

.pie-logos img:first-child {
  max-height: 65px;
}

.pie-logos img:not(:first-child) {
  max-height: 80px;
  max-width: 240px;
}

.pie-derechos {
  background-color: #2f2f2f;
  color: #cccccc;
  text-align: center;
  font-size: 0.8rem;
  padding: 1.5rem;
}

/* Tablets */
@media (max-width: 1024px) and (min-width: 769px) {
  .pie-logos img:first-child {
    max-height: 65px;
  }

  .pie-logos img:not(:first-child) {
    max-height: 95px;
    max-width: 280px;
  }
}

/* Dispositivos móviles */
@media (max-width: 768px) {
  .pie-logos {
    flex-direction: column;
  }

  .pie-logos img:first-child {
    max-height: 65px;
  }

  .pie-logos img:not(:first-child) {
    max-height: 100px;
    max-width: 300px;
  }
}
</style>
