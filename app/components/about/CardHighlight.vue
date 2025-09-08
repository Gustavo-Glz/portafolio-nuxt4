<script setup lang="ts">
import type { Highlight } from '~/interfaces/about/highlight.interface'

interface Props {
  highlight: Highlight
}

defineProps<Props>()
</script>

<template>
  <div class="shadow-2xl p-6 rounded-2xl hover:scale-105 transition-all duration-300">
    <div class="flex items-center gap-4">
      <div
        class="bg-gradient-to-r from-blue-600 to-indigo-600 rounded-xl text-white text-2xl px-2.5 py-2"
      >
        <Icon :name="highlight.icon" />
      </div>
      <div>
        <h4 class="font-semibold">{{ highlight.title }}</h4>
        <p class="text-gray-600 text-sm tracking-wide">{{ highlight.description }}</p>
      </div>
    </div>
  </div>
</template>
