<script setup lang="ts">
defineProps<{
  title: string
}>()
</script>

<template>
  <h1
    class="mt-0 text-2xl uppercase text-center font-bold text-neutral-content"
  >
    {{ title }}
  </h1>
</template>
