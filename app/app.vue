<script setup lang="ts">
const colorMode = useColorMode();

const themeColor = computed(() => (colorMode.value === "dark" ? "#1c1b19" : "#faf8f5"));

useHead({
  meta: [
    { key: "theme-color", name: "theme-color", content: themeColor },
  ],
});

useSiteSeo();
</script>

<template>
  <UApp :toaster="{ position: 'top-right' }" :tooltip="{ delayDuration: 200 }">
    <NuxtLoadingIndicator color="var(--ui-text-highlighted)" />

    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </UApp>
</template>
