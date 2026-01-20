<template>
  <li class="item" :class="{ done: todo.done }">
    <button class="check" type="button" @click="emit('toggle', todo.id)" :aria-label="todo.done ? 'Mark as not done' : 'Mark as done'">
      <span class="dot" aria-hidden="true"></span>
    </button>

    <div class="content">
      <template v-if="editing">
        <input
          ref="editEl"
          v-model="draft"
          class="editInput"
          @keydown.enter.prevent="save"
          @keydown.esc.prevent="cancel"
          @blur="save"
        />
        <div class="hint">Enter = save • Esc = cancel</div>
      </template>

      <template v-else>
        <div class="text" @dblclick="startEdit">{{ todo.text }}</div>
        <div class="meta">
          {{ new Date(todo.createdAt).toLocaleString() }}
        </div>
      </template>
    </div>

    <button class="ghost" type="button" @click="startEdit" :disabled="editing">
      Edit
    </button>
    <button class="danger" type="button" @click="emit('remove', todo.id)">
      Delete
    </button>
  </li>
</template>

<script setup lang="ts">
import { nextTick, ref } from "vue";
import type { Todo } from "../types/todo";

const props = defineProps<{
  todo: Todo;
}>();

const emit = defineEmits<{
  (e: "toggle", id: string): void;
  (e: "remove", id: string): void;
  (e: "edit", payload: { id: string; text: string }): void;
}>();

const editing = ref(false);
const draft = ref("");
const editEl = ref<HTMLInputElement | null>(null);

function startEdit() {
  editing.value = true;
  draft.value = props.todo.text;
  nextTick(() => editEl.value?.focus());
}

function save() {
  if (!editing.value) return;
  editing.value = false;

  const trimmed = draft.value.trim();
  if (!trimmed || trimmed === props.todo.text) return;

  emit("edit", { id: props.todo.id, text: trimmed });
}

function cancel() {
  editing.value = false;
  draft.value = props.todo.text;
}
</script>
