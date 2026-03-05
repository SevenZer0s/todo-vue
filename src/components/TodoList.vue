<template>
  <ul class="todo-list">
    <li v-for="todo in todos" :key="todo.id" class="todo-item" :class="{ done: todo.done }">
      <input
          type="checkbox"
          :checked="todo.done"
          @change="$emit('toggle', todo.id)"
          class="todo-checkbox"
      />
      <span class="todo-text">{{ todo.text }}</span>
      <button @click="$emit('delete', todo.id)" class="delete-btn">✕</button>
    </li>
    <p v-if="todos.length === 0" class="empty">No tasks yet</p>
  </ul>
</template>

<script>
export default {
  props: {
    todos: Array,
  }
}
</script>

<style scoped lang="scss">
.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  border-radius: 14px;
  border: 1.5px solid #f0f0f0;
  background: #fafafa;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;

  &:hover {
    border-color: #a78bfa;
    box-shadow: 0 2px 12px rgba(124, 58, 237, 0.08);
  }

  &.done .todo-text {
    text-decoration: line-through;
    color: #bbb;
  }
}

.todo-checkbox {
  width: 18px;
  height: 18px;
  accent-color: #7c3aed;
  cursor: pointer;
  flex-shrink: 0;
}

.todo-text {
  flex: 1;
  font-size: 15px;
  color: #1a1a2e;
  transition: color 0.2s ease;
}

.delete-btn {
  background: transparent;
  border: none;
  color: #ccc;
  font-size: 14px;
  cursor: pointer;
  padding: 4px;
  border-radius: 6px;
  transition: color 0.2s ease, background 0.2s ease;

  &:hover {
    color: #ff4d4d;
    background: #fff0f0;
  }

  &:active {
    transform: scale(0.9);
  }
}

.empty {
  text-align: center;
  color: #bbb;
  font-size: 14px;
  margin: 10px 0;
}
</style>