<template>
  <div class="text-white text-[16px] font-semibold leading-[20px] tracking-[-0.23px]">
    {{ props.title || '' }}
  </div>
</template>

<script setup>
  const props = defineProps({
    title: String,
  });
</script>
