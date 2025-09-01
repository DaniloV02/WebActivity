<template>
  <div>
    <nav class="food-menu">
      <ul>
          <li>🏠 INICIO</li>
          <li>📋 MENÚ</li>
          <li>🎁 PROMOCIONES</li>
          <li>📞 CONTACTO</li>
      </ul>
    </nav>
  </div>
</template>

<script>
export default {
  name: 'FoodMenu',
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.food-menu {
  width: 100%;
  height: 80px;
  background-color: #d84315; 
  display: flex;
  justify-content: center;
  align-items: center;
}

.food-menu ul {
  display: flex;
  gap: 2rem;
  list-style: none;
  font-weight: bold;
  font-size: 1.1rem;
  color: #fff;
}

.food-menu li {
  cursor: pointer;
}

.food-menu li:hover {
  color: #ffeb3b; 
  transition: 0.3s;
}
</style>
