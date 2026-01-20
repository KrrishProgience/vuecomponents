<template>
  <form class="inputRow" @submit.prevent="submit">
    <input
      v-model="text"
      class="input"
      type="text"
      placeholder="Add a task…"
      autocomplete="off"
      aria-label="Add a task"
    />
    <button class="primary" type="submit" :disabled="!text.trim()">
      Add
    </button>
  </form>
</template>

<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits<{
  (e: "add", value: string): void;
}>();

const text = ref("");

function submit() {
  const value = text.value.trim();
  if (!value) return;
  emit("add", value);
  text.value = "";
}
</script>
