<template>
  <div class="contenedor">

    <div v-for="comida in comidas" :key="comida.id" class="carta">
      <div class="imagen-wireframe">
        <img :src="require(`@/assets/${comida.url}`)" alt="" class="imagen-contenedor" />
      </div>

      <div @click="mostrarComida(comida.nombre)" class="nombre-contenedor">
        {{ comida.nombre }}
      </div>

      <div v-if="comida.calorias > caloriasMinimas" class="calorias-contenedor rojo">
        {{ comida.calorias }} Calorías
      </div>
      <div v-else class="calorias-contenedor verde">
        {{ comida.calorias }} Calorías
      </div>
    </div>

  </div>
</template>

<script>
export default {
  name: 'FoodCards',

  data() {
    return {
      caloriasMinimas: 500,
      comidas: [
        { id: 1, nombre: "Pizza", url: "Pizza.jpg", calorias: 800 },
        { id: 2, nombre: "Ensalada", url: "ensalada.jpg", calorias: 300 },
        { id: 3, nombre: "Hamburguesa", url: "Burger.jpg", calorias: 950 },
        { id: 4, nombre: "Sushi", url: "Sushi.jpg", calorias: 400 },
        { id: 5, nombre: "Tacos", url: "Tacos.jpg", calorias: 650 },
        { id: 6, nombre: "Helado", url: "Helado.jpg", calorias: 350 }
      ]
    }
  },

  methods: {
    mostrarComida(nombre) {
      alert("Has hecho clic en: " + nombre);
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.contenedor {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  gap: 1rem;
  justify-content: center;
  align-items: flex-start;
  margin-top: 1rem;
}

.carta {
  width: 200px;
  height: 300px;
  border: 2px solid #000; 
  background-color: #f5f5f5; 
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.imagen-wireframe {
  width: 100%;
  height: 70%;
  border-bottom: 2px solid #000;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #ddd; 
}

.imagen-contenedor {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.nombre-contenedor {
  height: 15%;
  border-top: 2px solid #000;
  border-bottom: 2px solid #000;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #eee;
  cursor: pointer;
  font-weight: bold;
}

.calorias-contenedor {
  height: 15%;
  display: flex;
  justify-content: center;
  align-items: center;
  color: #000;
  font-weight: bold;
  border-top: 2px solid #000;
}

.verde {
  background-color: #b5e7b5; 
}

.rojo {
  background-color: #f5b5b5; 
}
</style>
