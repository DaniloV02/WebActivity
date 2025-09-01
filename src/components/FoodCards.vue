<template>
  <div class="contenedor">

    <div v-for="comida in comidas" :key="comida.id" class="carta">
      <img :src="require(`@/assets/${comida.url}`)" alt="" class="imagen-contenedor">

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
        {
          id: 1,
          nombre: "Pizza",
          url: "Pizza.jpg",
          calorias: 800
        },
        {
          id: 2,
          nombre: "Ensalada",
          url: "ensalada.jpg",
          calorias: 300
        },
        {
          id: 3,
          nombre: "Hamburguesa",
          url: "Burger.jpg",
          calorias: 950
        },
        {
          id: 4,
          nombre: "Sushi",
          url: "Sushi.jpg",
          calorias: 400
        },
        {
          id: 5,
          nombre: "Tacos",
          url: "Tacos.jpg",
          calorias: 650
        },
        {
          id: 6,
          nombre: "Helado",
          url: "Helado.jpg",
          calorias: 350
        }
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
  box-shadow: rgba(0, 0, 0, 0.35) 0px 5px 15px;
  border-radius: 5% 5% 0 0;
}

.imagen-contenedor {
  width: 100%;
  height: 70%;
  object-fit: cover;
  border-radius: 5% 5% 0 0;
}

.nombre-contenedor {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 15%;
  background-color: darkgreen;
  color: white;
  cursor: pointer;
}

.calorias-contenedor {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 15%;
  color: white;
}

.verde {
  background-color: rgb(0, 100, 0);
}

.rojo {
  background-color: rgb(200, 0, 0);
}
</style>
