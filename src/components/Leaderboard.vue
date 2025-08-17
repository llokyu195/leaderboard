<script setup>
import { ref } from 'vue'
const title = ref('Semi-Final')
const leaders = ref([])
</script>

<template>
  <div class="relative mx-auto h-[70%] w-[80%] bg-black/80 rounded-xl p-6">
    <div class="absolute top-0 left-1/2 -translate-y-1/2 -translate-x-1/2 bg-black rounded-xl py-4 px-6 text-xl font-bold text-center">
      {{title}}
    </div>
  </div>
</template>
