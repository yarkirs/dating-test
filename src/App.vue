<template>
  <div class="w-full h-full flex justify-center items-center">
    <div
      class="flex flex-col relative bg-[#141414] w-[375px] h-[812px] rounded-[48px] pb-[36px] pt-[92px] px-[18px]"
    >
      <ProfileView />
      <div
        class="absolute bg-white w-[140px] h-[5px] bottom-[8px] left-1/2 -translate-x-1/2 rounded-[2.5px]"
      />
    </div>

    <Title
      title="by Yarkirs"
      class="absolute top-1"
    />
  </div>
</template>

<script setup>
  import ProfileView from '@/components/ProfileView.vue';
  import Title from '@/components/Title.vue';
</script>

<style scoped></style>
