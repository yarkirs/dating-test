<template>
  <div
    class="glass-btn rounded-[50px] flex items-center justify-center cursor-pointer transition-colors"
  >
    <div v-if="$slots.default">
      <slot />
    </div>

    <div
      v-if="props.label"
      class="whitespace-nowrap ml-[6px]"
    >
      {{ props.label }}
    </div>
  </div>
</template>

<script setup>
  const props = defineProps({
    label: String,
  });
</script>

<style scoped>
  .glass-btn {
    background: rgba(118, 118, 128, 0.26);
    backdrop-filter: blur(20px);
  }

  .glass-btn::before {
    content: '';
    position: absolute;
    z-index: -1;
    inset: 0;
    border-radius: inherit;
    border: 1px solid transparent;
    background: linear-gradient(rgba(118, 118, 128, 0.18), rgba(118, 118, 128, 0.26)) border-box;

    mask: linear-gradient(black, black) border-box, linear-gradient(black, black) padding-box;
    mask-composite: subtract;
  }

  .glass-btn:active {
    background: rgba(118, 118, 128, 0.4);
  }
</style>
