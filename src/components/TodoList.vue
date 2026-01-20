<template>
  <ul class="list" v-if="todos.length > 0">
    <TodoItem
      v-for="t in todos"
      :key="t.id"
      :todo="t"
      @toggle="emit('toggle', $event)"
      @remove="emit('remove', $event)"
      @edit="emit('edit', $event)"
    />
  </ul>
</template>

<script setup lang="ts">
import TodoItem from "./TodoItem.vue";
import type { Todo } from "../types/todo";

defineProps<{
  todos: Todo[];
}>();

const emit = defineEmits<{
  (e: "toggle", id: string): void;
  (e: "remove", id: string): void;
  (e: "edit", payload: { id: string; text: string }): void;
}>();
</script>
