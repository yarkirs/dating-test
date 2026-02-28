<template>
  <div class="flex flex-col">
    <div class="flex justify-center items-center">
      <div
        class="font-murs-gothic text-white text-[22px] leading-[26px] tracking-[-0.5px] align-middle"
      >
        {{ props.nickname }}
      </div>
      <div
        v-if="confirmed"
        class="ml-[4px]"
        v-html="checkIcon"
      />
    </div>

    <div class="mt-[4px] text-[#EBEBF566] text-[14px] leading-[18px] tracking-[-0.23px]">
      {{ `${props.age || 0} лет • ${props.city || ''}` }}
    </div>
  </div>
</template>

<script setup>
  import checkIcon from '@/assets/check.svg?raw';

  const props = defineProps({
    nickname: String,
    age: String,
    city: String,
    confirmed: Boolean,
  });
</script>

<style scoped></style>
