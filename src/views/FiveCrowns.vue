<template>
  <h1><span>Umran</span> Store</h1>
  <!-- <img src="../assets/404.png" alt="" class="img"> -->
  <div class="cards">
    <OrderCard />
    <OrderCard />
  </div>
</template>

<script>

import OrderCard from '../components/OrderCard.vue'

export default {
  components: {OrderCard},
  setup () {
    return {  }
  }
}
</script>

<style scoped>

h1 {
  font-weight: 900;
  text-align: center;
}
h1 span {
  color: var(--acc-color);
}

.img {
  background-size: cover;
  background-repeat: no-repeat;
  width: 100%;
  height: 100%;
}

.cards {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 0.5rem;
}

</style>