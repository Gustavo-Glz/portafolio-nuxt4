<script setup lang="ts">
import type { Highlight } from '~/interfaces/about/highlight.interface'

const highlights: Highlight[] = [
  {
    icon: 'ic:round-code',
    title: 'Clean Code',
    description: 'Código limpio, mantenible y escalable siguiendo las mejores prácticas.',
  },
  {
    icon: 'flowbite:users-outline',
    title: 'Trabajo en Equipo',
    description: 'Experiencia trabajando en equipo y colaborando en proyectos multidisciplinarios.',
  },
  {
    icon: 'mynaui:zap',
    title: 'Innovación',
    description: 'Siempre en busca de nuevas tecnologías y mejores soluciones.',
  },
]

const skills = [
  'HTML',
  'CSS',
  'JavaScript',
  'TypeScript',
  'Vue',
  'React',
  'Node.js',
  '.NET',
  'SQL',
  'TailwindCSS',
]
</script>

<template>
  <section class="bg-white py-20">
    <div class="max-w-7xl mx-auto">
      <h2 class="text-4xl text-center font-bold">
        Sobre
        <span class="bg-linear-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent">
          Mi
        </span>
      </h2>
      <p class="text-lg text-gray-600 text-center py-4">
        Conoce mi trayectoria profesional y mi pasión por el desarrollo
      </p>
    </div>
    <div class="max-w-7xl mx-auto py-10 grid md:grid-cols-2 gap-6">
      <div class="flex flex-col gap-8">
        <h3 class="text-2xl font-semibold tracking-wide">
          +3 años creando experiencias digitales excepcionales
        </h3>
        <p class="text-gray-600 tracking-wide">
          Soy un desarrollador full stack apasionado por crear soluciones tecnológicas que generen
          un impacto real. Mi experiencia abarca desde el desarrollo frontend con Vue, React y
          TypeScript hasta arquitecturas backend robustas con Node.js, .NET y bases de datos
          escalables.
        </p>
        <p class="text-gray-600 tracking-wide">
          He tenido la oportunidad de trabajar en proyectos diversos, empresas enterprise, siempre
          enfocado en entregar productos de alta calidad que superen las expectativas del cliente y
          mejoren la experiencia del usuario.
        </p>
        <div class="flex flex-wrap gap-3">
          <SkillBadge v-for="skill in skills" :key="skill">{{ skill }}</SkillBadge>
        </div>
      </div>
      <div class="flex flex-col justify-between">
        <CardHighlight
          v-for="highlight in highlights"
          :key="highlight.title"
          :highlight="highlight"
        />
      </div>
    </div>
  </section>
</template>
