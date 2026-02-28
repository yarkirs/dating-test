<template>
  <div class="w-full relative h-[88px] overflow-hidden bg-[#1C1C1E] rounded-[24px]">
    <div class="w-full p-0">
      <slot />
    </div>

    <div class="absolute inset-0 flex-col flex justify-start items-start pl-[14px] py-[10px]">
      <Title :title="props.title || ''" />

      <div class="flex items-center justify-center mt-[27px] h-[25px] cursor-pointer">
        <SubTitle :subTitle="props.subTitle || ''" />

        <div v-html="arrowRight" />
      </div>
    </div>
  </div>
</template>

<script setup>
  import arrowRight from '@/assets/arrow-right.svg?raw';
  import Title from '@/components/Title.vue';
  import SubTitle from '@/components/SubTitle.vue';

  const props = defineProps({
    title: String,
    subTitle: String,
  });
</script>

<style scoped></style>
