<script setup lang="ts">
defineProps<{
  isCountZero: boolean
}>()

const emit = defineEmits<{
  buttonIncrement: [void]
  buttonDecrement: [void]
  buttonReset: [void]
}>()

function onReset() {
  emit("buttonReset")
}

function onIncrement() {
  emit("buttonIncrement")
}

function onDecrement() {
  emit("buttonDecrement")
}
</script>

<template>
  <div class="w-full">
    <button
      v-on:click="onReset"
      class="btn btn-warning btn-block uppercase mb-4 text-lg font-bold"
    >
      Reset
    </button>
    <div class="flex gap-4">
      <button
        v-on:click="onDecrement"
        :disabled="isCountZero"
        class="btn btn-accent btn-xl w-full shrink"
      >
        -
      </button>
      <button
        v-on:click="onIncrement"
        class="btn btn-accent btn-xl w-full shrink"
      >
        +
      </button>
    </div>
  </div>
</template>
