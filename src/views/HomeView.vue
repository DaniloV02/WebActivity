<template>
  <div class="home">
    <FoodMenu></FoodMenu>
    <FoodBanner> </FoodBanner> 
    <FoodCards> </FoodCards> 


  </div>
</template>

<script>
import FoodBanner from '@/components/FoodBanner.vue' 
import FoodCards from '@/components/FoodCards.vue';
import FoodMenu from '@/components/FoodMenu.vue' 

export default {
  name: 'HomeView',
  components: {
    FoodBanner,
    FoodMenu,
    FoodCards
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.cards{
  margin: 2rem auto;
  width: 80%;
}
</style>

