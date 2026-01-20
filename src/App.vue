<template>
  <div class="page">
    <div class="app">
      <header class="header">
        <div>
          <h1 class="title">Vue To-Do</h1>
          <p class="subtitle">Components • Props • Emits • TypeScript</p>
        </div>

        <TodoStats
          :total="todos.length"
          :active="activeCount"
          :completed="completedCount"
        />
      </header>

      <section class="card">
        <TodoInput @add="addTodo" />

        <div class="toolbar">
          <div class="filters" role="tablist" aria-label="Filter">
            <button
              class="chip"
              :class="{ active: filter === 'all' }"
              @click="filter = 'all'"
            >
              All
            </button>
            <button
              class="chip"
              :class="{ active: filter === 'active' }"
              @click="filter = 'active'"
            >
              Active
            </button>
            <button
              class="chip"
              :class="{ active: filter === 'completed' }"
              @click="filter = 'completed'"
            >
              Completed
            </button>
          </div>

          <button class="danger" :disabled="completedCount === 0" @click="clearCompleted">
            Clear completed
          </button>
        </div>

        <TodoList
          :todos="filteredTodos"
          @toggle="toggleTodo"
          @remove="removeTodo"
          @edit="editTodo"
        />

        <p v-if="todos.length === 0" class="empty">
          Add your first task above 👆
        </p>
      </section>

      <footer class="footer">
        Tip: Double-click a todo to edit. Press Enter to save, Esc to cancel.
      </footer>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";
import TodoInput from "./components/TodoInput.vue";
import TodoList from "./components/TodoList.vue";
import TodoStats from "./components/TodoStats.vue";
import type { Filter, Todo } from "./types/todo";

const todos = ref<Todo[]>([
  { id: crypto.randomUUID(), text: "Learn props (Parent → Child)", done: true, createdAt: Date.now() - 100000 },
  { id: crypto.randomUUID(), text: "Learn emits (Child → Parent)", done: false, createdAt: Date.now() - 50000 },
]);

const filter = ref<Filter>("all");

const activeCount = computed(() => todos.value.filter(t => !t.done).length);
const completedCount = computed(() => todos.value.filter(t => t.done).length);

const filteredTodos = computed(() => {
  if (filter.value === "active") return todos.value.filter(t => !t.done);
  if (filter.value === "completed") return todos.value.filter(t => t.done);
  return todos.value;
});

function addTodo(text: string) {
  const trimmed = text.trim();
  if (!trimmed) return;

  todos.value.unshift({
    id: crypto.randomUUID(),
    text: trimmed,
    done: false,
    createdAt: Date.now(),
  });
}

function toggleTodo(id: string) {
  const t = todos.value.find(x => x.id === id);
  if (!t) return;
  t.done = !t.done;
}

function removeTodo(id: string) {
  todos.value = todos.value.filter(x => x.id !== id);
}

function editTodo(payload: { id: string; text: string }) {
  const t = todos.value.find(x => x.id === payload.id);
  if (!t) return;
  const trimmed = payload.text.trim();
  if (!trimmed) return;
  t.text = trimmed;
}

function clearCompleted() {
  todos.value = todos.value.filter(t => !t.done);
}
</script>
