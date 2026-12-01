<template>
  <div>
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>
<script setup>
useHead({
  title: 'Nuxt3 Store',
  link: [
    {
      rel: 'stylesheet',
      // href: 'https://fonts.googleapis.com/css2?family=Permanent+Marker&display=swap',
      href: 'https://fonts.googleapis.com/css2?family=Bitcount+Single:wght@100..900&display=swap',
    },
  ],
});
</script>
