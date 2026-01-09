<template>
  <Header nav1="Home" nav2="Collections" nav3="New"/>
  <main>
    <section>
      <div class="container">
        <Board/>
      </div>
    </section>
    <section>
      <div class="container">
        <div class="flex items-start max-lg:justify-center justify-between flex-wrap">
          <Card @update:total="allSummary = $event" category="Cotton T Shirt" name1="Full Sleeve Zipper"
                name2="Basic Slim Fit T-Shirt" :first="number1" :second="number2"/>
          <Order :allPrice="allSummary"/>
        </div>
      </div>
    </section>
  </main>
</template>
<script setup>
import {ref} from "vue";
import Header from "./components/Header.vue";
import Card from "./components/Card.vue";
import Order from "./components/Order.vue";
import Board from "./components/Board.vue";

let number1 = ref(99)
let number2 = ref(99)
let allSummary = ref(0)
</script>