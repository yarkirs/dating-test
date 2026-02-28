<template>
  <div class="text-[#EBEBF566] font-semibold text-[13px] leading-[16px] tracking-[-0.23px]">
    {{ props.subTitle || '' }}
  </div>
</template>

<script setup>
  const props = defineProps({
    subTitle: String,
  });
</script>
