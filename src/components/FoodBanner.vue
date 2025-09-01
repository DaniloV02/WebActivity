<template>
  <div>
    <main class="food-banner">
      <img class="food-banner-img" src="../assets/pancakes-1851249_1280.jpg" alt="Banner de comida">
      <div class="food-banner-text">
        <h1>Comidas Deliciosas</h1>
        <p>Empieza tu día con energía</p>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: 'FoodBanner',
}
</script>

<style>
.food-banner {
  width: 100%;
  height: 400px;
  position: relative;
  border: 2px solid #000; 
  background: #f0f0f0; 
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 20px; 
}

.food-banner-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.6; 
}

.food-banner-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  color: #000; 
  background: rgba(255,255,255,0.7); 
  padding: 10px 20px;
  border: 1px solid #000;
}

.food-banner-text h1 {
  font-size: 1.8rem;
  margin-bottom: 10px;
}

.food-banner-text p {
  font-size: 1rem;
}
</style>
