<script>
  import TodoInput from "@/components/TodoInput.vue";
  import TodoList from "@/components/TodoList.vue";

  export default {
    components: {
      TodoList,
      TodoInput,
    },
    data() {
      return {
        todos: [],
        filter: 'all',
        search:'',
      }
    },
    methods: {
      addTodo(text) {
        if (!text) {
          return
        }

        const obj = {
          id: Date.now(),
          text: text,
          done: false,
        }
        this.todos.push(obj)
      },
      deleteTodo(id) {
        this.todos = this.todos.filter(todo => todo.id !== id)
      },
      toggleTodo(id) {
        const todo = this.todos.find(todo => todo.id === id)
        todo.done = !todo.done
      },
    },
    computed: {
      filteredTodos() {
        let result = this.todos

        if (this.filter === 'active') result = result.filter(todo => !todo.done)
        if (this.filter === 'done') result = result.filter(todo => todo.done)

        if (this.search) {
          result = result.filter(todo =>
              todo.text.toLowerCase().includes(this.search.toLowerCase())
          )
        }

        return result
      }
    },
    watch: {
      todos: {
        handler(val) {
          localStorage.setItem('todos', JSON.stringify(val))
        },
        deep: true
      }
    },
    created() { // Загрузка при старте
      const saved = localStorage.getItem('todos')
      if (saved) {
        this.todos = JSON.parse(saved)
      }
    },
  }
</script>

<template>
  <div class="main">
    <h1>To Do List</h1>
    <TodoInput @add="addTodo"/>
    <div class="controls">
      <button class="clear-btn" @click="todos = []">Clear all</button>
      <input v-model="search" placeholder="Поиск..." class="search-input" />
      <select v-model="filter" class="filter-select">
        <option value="all">All</option>
        <option value="active">Active</option>
        <option value="done">Done</option>
      </select>
    </div>
    <TodoList :todos="filteredTodos" @toggle="toggleTodo" @delete="deleteTodo" />
  </div>
</template>

<style scoped lang="scss">
.main {
  background-color: #fff;
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding: 50px 100px;
  border-radius: 50px;
  width: 500px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.1);

  h1 {
    font-size: 28px;
    font-weight: 700;
    color: black;
    margin: 0;
  }
}

.controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

.clear-btn {
  padding: 8px 16px;
  border: 1.5px solid red;
  background: transparent;
  color: red;
  border-radius: 10px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;

  &:hover {
    background: red;
    color: #fff;
  }

  &:active {
    transform: scale(0.96);
  }
}

.filter-select {
  padding: 8px 12px;
  border: 1.5px solid #e0e0e0;
  border-radius: 10px;
  font-size: 13px;
  color: #555;
  background: #fff;
  cursor: pointer;
  outline: none;
  transition: border-color 0.2s ease;

  &:hover {
    border-color: #a78bfa;
  }

  &:focus {
    border-color: #7c3aed;
  }
}

.search-input {
  flex: 1;
  padding: 8px 14px;
  border: 1.5px solid #e0e0e0;
  border-radius: 10px;
  font-size: 13px;
  color: #1a1a2e;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;

  &::placeholder {
    color: #bbb;
  }

  &:hover {
    border-color: #a78bfa;
  }

  &:focus {
    border-color: #7c3aed;
    box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.1);
  }
}
</style>
