<template>
  <div class="relative shrink-0">
    <div class="avatar-wrapper relative rounded-full overflow-hidden w-[104px] h-[104px] p-[4px]">
      <img
        v-if="imagePath"
        :src="imagePath"
        alt="avatar"
        class="w-full h-full rounded-full object-cover"
        draggable="false"
      />
    </div>

    <div
      class="absolute bottom-[14px] right-[4px] z-10 w-[16px] h-[16px] rounded-full flex items-center justify-center"
    >
      <div v-html="crow"></div>
    </div>
  </div>
</template>

<script setup>
  import crow from '@/assets/crow.svg?raw';

  defineProps({
    imagePath: String,
  });
</script>
<style scoped>
  .avatar-wrapper {
    background: linear-gradient(150deg, #f370ff, #615bff, #008bff);
  }
</style>
