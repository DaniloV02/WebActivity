<template>
  <div>
    <main class="food-banner">
      <img class="food-banner-img" src="../assets/pancakes-1851249_1280.jpg" alt="Banner de comida">
      <div class="food-banner-overlay"></div>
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
  overflow: hidden;
}

.food-banner-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center center;
}

.food-banner-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to bottom, rgba(0,0,0,0.3), rgba(0,0,0,0.6));
}

.food-banner-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #fff;
  text-align: center;
}

.food-banner-text h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

.food-banner-text p {
  font-size: 1.2rem;
  margin-bottom: 20px;
}

</style>
