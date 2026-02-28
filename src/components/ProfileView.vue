<template>
  <div class="flex flex-col">
    <div class="flex justify-between">
      <ButtonGlass class="w-[44px] h-[44px] shrink-0">
        <div v-html="arrowLeft" />
      </ButtonGlass>

      <Avatar
        class="shrink-0 ml-auto"
        :imagePath="avatarImg"
      />

      <ButtonGlass
        class="w-[84px] h-[44px] shrink-0 ml-[33.5px]"
        label="Ред."
      >
        <div v-html="edit" />
      </ButtonGlass>
    </div>

    <AboutTitle
      class="mt-[10px]"
      nickname="zero_two"
      age="18"
      city="Санкт-Петербург"
      confirmed
    />

    <PanelButton
      class="mt-[16px]"
      title="Подписка активна"
      subTitle="Подробнее"
    >
      <img
        :src="subBg"
        class="object-cover block p-0 h-[88px] w-[355px]"
        draggable="false"
      />
    </PanelButton>

    <AccordionButton
      label="Мой профиль"
      :icon="personIcon"
      class="mt-[10px]"
    />
    <AccordionButton
      label="Kindle Premium"
      :icon="crowIcon"
      class="mt-[10px]"
    />

    <PanelButton
      class="mt-[16px]"
      title="Служба поддержки"
      subTitle="Написать"
    >
      <img
        :src="duckBg"
        class="block p-0 absolute bottom-0 right-[36px] w-[100px]"
        draggable="false"
      />
    </PanelButton>

    <div class="flex mt-[10px]">
      <ButtonBig label="Настройки">
        <img
          :src="gearBg"
          class="block p-0 absolute -bottom-[25%] right-[-8px] w-[80px]"
          draggable="false"
        />
      </ButtonBig>
      <ButtonBig
        label="Выйти"
        class="ml-[10px]"
      />
    </div>
  </div>
</template>

<script setup>
  import arrowLeft from '@/assets/arrow-left.svg?raw';
  import edit from '@/assets/edit.svg?raw';
  import crowIcon from '@/assets/crow-without-border.svg?raw';
  import personIcon from '@/assets/person.svg?raw';
  import subBg from '@/assets/subscriprion-bg.png';
  import gearBg from '@/assets/gear.png';
  import duckBg from '@/assets/duck.png';
  import avatarImg from '@/assets/zero_two.jpg';
  import ButtonGlass from '@/components/ButtonGlass.vue';
  import Avatar from '@/components/Avatar.vue';
  import AboutTitle from '@/components/AboutTitle.vue';
  import PanelButton from '@/components/PanelButton.vue';
  import ButtonBig from '@/components/ButtonBig.vue';
  import AccordionButton from '@/components/AccordionButton.vue';
</script>

<style scoped></style>
