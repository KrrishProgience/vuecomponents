<template>
  <div class="stats" aria-label="Todo stats">
    <div class="stat">
      <div class="num">{{ total }}</div>
      <div class="label">Total</div>
    </div>
    <div class="stat">
      <div class="num">{{ active }}</div>
      <div class="label">Active</div>
    </div>
    <div class="stat">
      <div class="num">{{ completed }}</div>
      <div class="label">Done</div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  total: number;
  active: number;
  completed: number;
}>();
</script>
