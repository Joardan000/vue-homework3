<template>
  <header>
    <div class="container">
      <div class="flex relative items-center justify-between py-[50px] max-md:py-[27px]">
        <div class="flex gap-9">
          <img src="../assets/burger.svg" alt="burger-icon">
          <nav class="max-md:hidden">
            <ul class="flex items-center gap-8">
              <li v-for="navText in data"
                  class="transform transition duration-300 hover:scale-[1.01] ease-in-out hover:-translate-y-1 hover:drop-shadow-[0_0_10px_#000] font-[500] text-[16px] tracking-[2px] hover:cursor-pointer">
                {{ navText }}
              </li>
            </ul>
          </nav>
        </div>
        <img class="hidden max-md:block" src="../assets/nav-box.svg" alt="nav-box-icon">
        <div class="flex relative gap-[45px] max-md:gap-0">
          <HeaderButtons
              class="transform transition duration-300 hover:scale-[1.03] ease-in-out hover:-translate-y-1 max-md:hidden">
            <img src="../assets/heart.svg" alt="heart-icon">
          </HeaderButtons>
          <div class="flex max-md:block">
            <HeaderButtons
                class="w-[76px] rounded-[22px] transform transition duration-300 hover:scale-[1.03] ease-in-out hover:-translate-y-1 max-md:hidden">
              Cart
            </HeaderButtons>
            <HeaderButtons
                class="max-md:absolute left-[-46px] -ml-[5px] transform transition duration-300 hover:scale-[1.03] max-md:-ml-0 ease-in-out hover:-translate-y-1">
              <img class="max-md:w-[33.37px] max-md:h-[33.37px]" src="../assets/cart.svg" alt="cart-icon">
            </HeaderButtons>
          </div>
          <HeaderButtons class="transform transition duration-300 hover:scale-[1.03] ease-in-out hover:-translate-y-1">
            <img src="../assets/profile.svg" alt="profile-icon">
          </HeaderButtons>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import HeaderButtons from "./HeaderButtons.vue";

let props = defineProps({
  nav1: String,
  nav2: String,
  nav3: String,
})

let data = [props.nav1, props.nav2, props.nav3]
</script>