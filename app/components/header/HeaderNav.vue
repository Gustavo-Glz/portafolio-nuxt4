<script setup lang="ts">
const navItems = [
  { name: 'Inicio', href: '#home' },
  { name: 'Sobre Mi', href: '#about' },
  { name: 'Skills', href: '#skills' },
  { name: 'Proyectos', href: '#projects' },
  { name: 'Experiencia', href: '#experience' },
  { name: 'Contacto', href: '#contact' },
]
</script>

<template>
  <header class="fixed top-0 w-full z-10 transition-all duration-300">
    <div class="max-w-7xl mx-auto py-6 md:flex justify-between">
      <RouterLink
        to="#home"
        class="text-2xl font-extrabold bg-linear-to-r from-blue-700 to-violet-600 bg-clip-text text-transparent cursor-pointer ease-in-out transition duration-300 hover:scale-105"
      >
        {{ '<Gustavo />' }}
      </RouterLink>
      <nav class="md:flex items-center gap-10 text-gray-600">
        <RouterLink
          v-for="item in navItems"
          :key="item.name"
          :to="item.href"
          class="hover:text-blue-700 transition-colors relative group"
        >
          {{ item.name }}
          <span
            class="absolute -bottom-1 left-0 w-0 h-0.5 bg-gradient-to-r from-blue-700 to-violet-600 transition-all duration-300 group-hover:w-full"
          >
          </span>
        </RouterLink>
      </nav>
    </div>
  </header>
</template>
