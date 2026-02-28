<template>
  <div
    class="w-full relative rounded-[24px] flex justify-start items-center overflow-hidden h-[48px] bg-[#1C1C1E] hover:bg-[#76768042] cursor-pointer p-[8px]"
  >
    <div
      v-if="props.icon"
      class="mr-[4px] w-[32px]"
      v-html="props.icon"
    />
    <Title :title="props.label || ''" />

    <div
      class="ml-auto"
      v-html="arrowRightWhite"
    />
  </div>
</template>

<script setup>
  import Title from '@/components/Title.vue';
  import arrowRightWhite from '@/assets/arrow-right-white.svg?raw';

  const props = defineProps({
    label: String,
    icon: String,
  });
</script>
