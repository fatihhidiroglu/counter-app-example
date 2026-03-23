<script setup lang="ts">
import { computed, ref } from "vue"
import Title from "./components/Title.vue"
import ButtonGroup from "./components/ButtonGroup.vue"

const title = "Vue & Tailwind Counter App"
const count = ref(0)

function increment() {
  count.value++
}

function decrement() {
  count.value--
}

function reset() {
  count.value = 0
}

const isCountZero = computed(() => count.value === 0)
</script>

<template>
  <main>
    <Title :title />
    <div class="card p-4 w-xl bg-accent-content flex flex-col gap-10 mt-4">
      <div class="h-40 justify-center flex flex-col items-center">
        <p class="text-7xl text-center" :class="{ 'text-info': count > 10 }">
          {{ count }}
        </p>
        <p v-if="isCountZero">Click below buttons to use!</p>
        <p v-else>It's OK</p>
      </div>
      <ButtonGroup
        :isCountZero
        @button-reset="reset"
        @button-increment="increment"
        @button-decrement="decrement"
      />
    </div>
  </main>
</template>

<style>
body {
  display: grid;
  place-items: center;
  min-height: 100vh;
}
</style>
