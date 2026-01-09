<template>
  <div>
    <div class="max-w-[712px] w-full h-[1px] rounded-[1px] bg-[#C9C9C9] mb-[17px]"></div>
    <div class="flex max-lg:justify-center max-lg:mx-auto gap-[62px] flex-wrap">
      <div class="flex gap-[15px]">
        <div>
          <div class="max-w-[265px] h-[314px] relative">
            <img class="mb-[10px]" src="../assets/first-img.png" alt="first-img">
            <img class="absolute right-[1px] bottom-[1px] hover:cursor-pointer" src="../assets/favorites.svg" alt="favorite-icon">
          </div>
          <p class="font-[500] text-[12px] text-[#000000A8] mb-[3px]">{{ props.category }}</p>
          <div class="flex items-center justify-between font-[500] text-[14px]">
            <p>{{ props.name1 }}</p>
            <p>${{ price1 }}</p>
          </div>
        </div>
        <div>
          <img class="mb-[68px] ml-1" src="../assets/close.svg" alt="close-icon">
          <p class="font-[500] text-[14px] mb-3">L</p>
          <div class="w-[25px] h-[25px] bg-black mb-[15px]"></div>
          <div class="mb-[21px]">
            <button
                class="border border-[#8A8A8A] outline-none w-[25px] h-[23px] flex items-center justify-center pb-[9px] pt-[8px]"
                @click="add1">+
            </button>
            <p class="border border-[#8A8A8A] outline-none w-[25px] h-[23px] flex items-center justify-center text-[12px] font-[500] -mt-[1px]">
              {{ select1 }}</p>
            <button
                class="border border-[#8A8A8A] outline-none w-[25px] h-[23px] flex items-center justify-center pt-[11px] pb-3 -mt-[1px]"
                @click="remove1">
              -
            </button>
          </div>
          <img src="../assets/refresh.svg" alt="refresh-icon">
        </div>
      </div>

      <div class="flex gap-[15px]">
        <div>
          <div class="max-w-[265px] h-[314px] relative">
            <img class="mb-[10px]" src="../assets/second-img.png" alt="second-img">
            <img class="absolute right-[1px] bottom-[1px] hover:cursor-pointer" src="../assets/favorites.svg" alt="favorite-icon">
          </div>
          <p class="font-[500] text-[12px] text-[#000000A8] mb-[3px]">{{ props.category }}</p>
          <div class="flex items-center justify-between font-[500] text-[14px]">
            <p>{{ props.name2 }}</p>
            <p>${{ price2 }}</p>
          </div>
        </div>
        <div>
          <img class="mb-[68px] ml-1" src="../assets/close.svg" alt="close-icon">
          <p class="font-[500] text-[14px] mb-3">L</p>
          <div class="w-[25px] h-[25px] bg-black mb-[15px]"></div>
          <div class="mb-[21px]">
            <button
                class="border border-[#8A8A8A] outline-none w-[25px] h-[23px] flex items-center justify-center pb-[9px] pt-[8px]"
                @click="add2">+
            </button>
            <p class="border border-[#8A8A8A] outline-none w-[25px] h-[23px] flex items-center justify-center text-[12px] font-[500] -mt-[1px]">
              {{ select2 }}</p>
            <button
                class="border border-[#8A8A8A] outline-none w-[25px] h-[23px] flex items-center justify-center pt-[11px] pb-3 -mt-[1px]"
                @click="remove2">
              -
            </button>
          </div>
          <img src="../assets/refresh.svg" alt="refresh-icon">
        </div>
      </div>
    </div>
    <div class="max-w-[712px] w-full h-[1px] rounded-[1px] bg-[#C9C9C9] mt-[33px]"></div>
  </div>
</template>
<script setup>
import {computed, ref, watch} from "vue";

let props = defineProps({
  first: Number,
  second: Number,
  category: String,
  name1: String,
  name2: String
})

let price1 = ref(props.first)
let price2 = ref(props.second)

let select1 = ref(1)
let select2 = ref(1)

function add1() {
  if (select1.value === 10) {
    return alert("Bro calm down this is enough");
  }
  price1.value += 99
  select1.value++;
}

function remove1() {
  if (select1.value === 1) {
    return
  }
  price1.value -= 99;
  select1.value--;
}

function add2() {
  if (select2.value === 10) {
    return alert("Bro calm down this is enough");
  }
  price2.value += 99
  select2.value++;
}

function remove2() {
  if (select2.value === 1) {
    return
  }
  price2.value -= 99;
  select2.value--;
}

const emit = defineEmits(['update:total'])

const totalPrice = computed(() => price1.value + price2.value)

watch(totalPrice, (newTotal) => {
  emit('update:total', newTotal)
}, {immediate: true})

</script>