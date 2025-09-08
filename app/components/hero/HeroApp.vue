<script setup lang="ts"></script>

<template>
  <section class="py-32 flex flex-col items-center gap-8">
    <div
      class="bg-gradient-to-r from-blue-600 to-indigo-600 rounded-full size-40 flex items-center justify-center text-white text-5xl font-bold"
    >
      GG
    </div>
    <div class="flex flex-col gap-8 items-center">
      <h1 class="text-7xl font-bold">
        Hola, soy
        <span class="bg-linear-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent">
          Gustavo González
        </span>
      </h1>
      <p class="text-4xl text-gray-600/90">Desarrollador Full Stack</p>
      <p class="text-xl text-gray-600/90 text-center max-w-4xl">
        Creo soluciones digitales innovadoras y escalables usando tecnologías modernas.
        Especializado en Vue, React, Node.js, .NET con +3 años de experiencia.
      </p>
      <div class="flex gap-8">
        <ButtonPrimary class="flex gap-4 items-center">
          <Icon name="material-symbols:mail-outline" />
          Contactar
        </ButtonPrimary>
        <ButtonSecondary class="flex gap-4 items-center">
          <Icon name="line-md:arrow-align-bottom" />
          Descargar CV
        </ButtonSecondary>
      </div>
      <!-- Social Network -->
      <div class="mt-10 flex gap-4">
        <a
          href="https://github.com/Gustavo-Glz"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="Ver mi perfil en GitHub"
          class="text-gray-700 hover:text-white hover:bg-blue-600 rounded-full transition-all duration-500 size-12 flex items-center justify-center"
        >
          <Icon name="bxl:github" size="2em" />
        </a>
        <a
          href="https://www.linkedin.com/in/gustavo-gonz%C3%A1lez-montalvo-7aa92a228/"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="Ver mi perfil en LinkedIn"
          class="text-gray-700 hover:text-white hover:bg-blue-600 rounded-full transition-all duration-500 size-12 flex items-center justify-center"
        >
          <icon name="mdi:linkedin" size="2em" />
        </a>
        <a
          href="mailto:gustavo.gonzalez.montalvo@gmail.com"
          aria-label="Enviame un correo"
          class="text-gray-700 hover:text-white hover:bg-blue-600 rounded-full transition-all duration-500 size-12 flex items-center justify-center"
        >
          <Icon name="material-symbols:mail-outline" size="2em" />
        </a>
      </div>
      <div class="text-gray-500 mt-4 animate-bounce">
        <Icon name="mdi:arrow-bottom" size="2em" />
      </div>
    </div>
  </section>
</template>
