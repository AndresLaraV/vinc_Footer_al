<template>
  <footer class="pie-pagina">
    <div class="contenedor-footer">
      
      <div class="logo-izq">
        <img src="@/assets/P_Sevee.svg" alt="SEVEE" class="logo-sevee" />
        
        <div class="logos-derecha">
          <img src="@/assets/P_IAEN.svg" alt="IAEN" />
          <img src="@/assets/P_Uce.svg" alt="UCE" />
          <img src="@/assets/P_Ac.svg" alt="Ágora Ciudadana" />
        </div>
      </div>

      <div class="pie-derechos">Copyright &#169; {{ anio }} | Derechos reservados</div>
      
    </div>
  </footer>
</template>

<script setup>
const anio = new Date().getFullYear();
</script>

<style scoped>
*,
*::before,
*::after {
  box-sizing: border-box;
}

.pie-pagina {
  background-color: #1c1c1c;
  width: 100%;
  margin-top: auto;
  font-family: sans-serif;
  overflow-x: hidden;
}

.logo-izq {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.9rem 5rem;
  flex-wrap: nowrap;
}

.logo-sevee {
  max-height: 90px;
  max-width: 250px;
  object-fit: contain;
  flex-shrink: 0;
}

.logos-derecha {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 3rem;
  flex-wrap: nowrap;
}

.logos-derecha img {
  max-height: 85px;
  max-width: 200px;
  object-fit: contain;
  flex-shrink: 1;
}

.pie-derechos {
  border-top: 1px solid #444;
  color: #aaa;
  text-align: center;
  font-size: 0.8rem;
  padding: 1.5rem 0;
}

@media (max-width: 768px) {
  .logo-izq {
    flex-direction: column;
    padding: 2rem 1rem;
    justify-content: center;
    gap: 2rem;
  }

  .logos-derecha {
    flex-wrap: wrap;
    justify-content: center;
    gap: 2rem;
  }
}
</style>