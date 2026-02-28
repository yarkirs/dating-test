<template>
  <div
    class="w-full relative rounded-[24px] overflow-hidden h-[88px] bg-[#1C1C1E] hover:bg-[#76768042] cursor-pointer py-[10px] px-[14px]"
  >
    <div class="flex justify-between">
      <Title :title="props.label || 'ttt'" />

      <div v-html="arrowRightWhite" />
    </div>

    <div class="w-full p-0">
      <slot />
    </div>
  </div>
</template>

<script setup>
  import Title from '@/components/Title.vue';
  import arrowRightWhite from '@/assets/arrow-right-white.svg?raw';

  const props = defineProps({
    label: String,
  });
</script>

<style scoped></style>
