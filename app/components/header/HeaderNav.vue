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
        class="text-2xl font-bold bg-linear-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent cursor-pointer ease-in-out transition duration-300 hover:scale-105"
      >
        {{ '<Dev />' }}
      </RouterLink>
      <nav class="md:flex items-center gap-10">
        <RouterLink
          v-for="item in navItems"
          :key="item.name"
          :to="item.href"
          class="text-gray-500 hover:text-blue-600 transition-colors relative group"
        >
          {{ item.name }}
          <span
            class="absolute -bottom-1 left-0 w-0 h-0.5 bg-gradient-to-r from-blue-600 to-violet-500 transition-all duration-300 group-hover:w-full"
          >
          </span>
        </RouterLink>
      </nav>
    </div>
  </header>
</template>
