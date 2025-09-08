<script setup lang="ts">
useHead({
  title: 'Gustavo González | Desarrollador FullStack',
  htmlAttrs: {
    lang: 'es',
  },
  meta: [
    {
      name: 'description',
      content:
        'Desarrollador FullStack con experiencia en tecnologías modernas y un enfoque en la creación de aplicaciones web eficientes y escalables.',
    },
    {
      name: 'author',
      content: 'Gustavo González',
    },
  ],
})
</script>

<template>
  <HeaderNav />
  <main>
    <HeroApp />
    <AboutSection />
  </main>
</template>
