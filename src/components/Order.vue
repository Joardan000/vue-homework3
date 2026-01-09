<template>
  <div
      class="p-[52px_0_37px_0] flex justify-center max-lg:mx-auto items-center max-w-[306px] w-full border border-[#D9D9D9] mt-[30px] mb-[39px]">
    <div>
      <p class="font-[500] text-[14px] tracking-[1px] mb-[22px]">ORDER SUMMARY</p>
      <div class="flex items-center justify-between mb-[5px]">
        <p>Subtotal</p>
        <p>$180</p>
      </div>
      <div class="mb-[18px] flex items-center justify-between">
        <p>Shipping</p>
        <p>$10</p>
      </div>
      <div class="mb-6 py-[0.5px] w-[229px] mx-auto bg-[#D9D9D9]"></div>
      <div class="flex items-center justify-between mb-9">
        <div class="flex items-end gap-1">
          <p class="font-[500] text-[16px] tracking-[1px]">TOTAL</p>
          <p class="font-[500] text-[12px] tracking-[1px] text-gray-400">(Tax incl.)</p>
        </div>
        <p class="font-[500] text-[16px] tracking-[1px] text-[#000000]">${{ allPrice }}</p>
      </div>
      <div class="flex items-center gap-[7px] mb-[15px]">
        <input class="outline-none border border-[#8A8A8A] w-[17px] h-[18px] rounded-0 hover:cursor-pointer"
               type="checkbox">
        <p class="font-[250] text-[11px]">I agree to the Terms and Conditions</p>
      </div>
      <button class="border-none outline-none w-full text-center py-[11px] font-[500] text-[12px] bg-[#D9D9D9]">
        CONTINUE
      </button>
    </div>
  </div>
</template>
<script setup>
defineProps({
  allPrice: Number
})
</script>