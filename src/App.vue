<script setup lang="ts">
import { computed, ref } from "vue"
import H1 from "./components/H1.vue"

const title = "Ultra Mega Plus Counter"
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
    <H1 :title />
    <div class="card p-4 w-xl bg-accent-content flex flex-col gap-10 mt-4">
      <div class="h-40 justify-center flex flex-col items-center">
        <p class="text-7xl text-center" :class="{ 'text-info': count > 10 }">
          {{ count }}
        </p>
        <p v-if="isCountZero">Click below buttons to use!</p>
        <p v-else>It's OK</p>
      </div>
      <div class="w-full">
        <button
          @click="reset"
          class="btn btn-warning btn-block uppercase mb-4 text-lg font-bold"
        >
          Reset
        </button>
        <div class="flex gap-4">
          <button
            :disabled="isCountZero"
            v-on:click="decrement"
            class="btn btn-accent btn-xl w-full shrink"
          >
            -
          </button>
          <button
            v-on:click="increment"
            class="btn btn-accent btn-xl w-full shrink"
          >
            +
          </button>
        </div>
      </div>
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
