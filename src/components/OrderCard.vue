<template>
  <div class="card">
    <img src="../assets/egg.jpg" alt="" class="img">
    <div class="detail">
        <h2>Rp. 32</h2>
        <h3>Biasa /kg</h3>
        <div class="label">Best Seller</div>
    </div>
    <hr>
    <div class="info">
        <p><i class="fa-solid fa-egg"></i> 12<span class="twelve"> pcs</span></p>
    </div>
    <div class="quantity">
        <div class="minus">-</div>
        <div class="val">5</div>
        <div class="plus">+</div>
    </div>
  </div>
</template>

<script>
export default {

}
</script>

<style scoped>

.card {
    margin: 0 0.4rem;
    background-color: white;
    border-radius: 10px;
    width: 12rem;
    /* height: 12rem; */
}

.img {
  background-size: cover;
  background-repeat: no-repeat;
  width: 100%;
  height: 100%;
  border-top-left-radius: 10px;
  border-top-right-radius: 10px;
}

.detail {
    display: flex;
    flex-direction: column;
    align-items: start;
    position: relative;
    padding: 0.5rem;
    height: 5rem;
    background-color: white;
    /* border-bottom: 1px solid black; */
}

hr {
  border: 0;
  border-top: 2px solid #474747;
  margin: 1em;
}

h2 {
    font-weight: 900;
    margin: 0;
}

h3 {
    margin-top: 0.9rem;
}

.label{
    position: absolute;
    right: 0.5rem;
    background-color: #f1d4a1;
    color: #865808;
    font-size: 10px;
    font-weight: 700;
    padding: 0.4rem 0.6rem;
    border-radius: 5px;
}

.info {
    padding: 0 0.5rem;
}

p {
    font-size: 18px;
    font-weight: 900;
}

p i{
    margin: 0.2rem 0;
}

p .twelve {
    font-size: 16px;
    font-weight: 600;
    color: #5f5f5f;
}

.quantity {
    /* background-color: white; */
}


</style>