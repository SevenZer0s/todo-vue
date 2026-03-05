<script>
  export default {
    data() {
      return {
        newTodo: '',
      }
    },
    methods: {
      submitTodo() {
        this.$emit('add', this.newTodo)
        this.newTodo = ''
      }
    },
  }
</script>

<template>
  <div class="input-wrapper">
    <input
        v-model="newTodo"
        @keyup.enter="submitTodo"
        type="text"
        placeholder="New Task..."
        class="todo-input"
    />
    <button @click="submitTodo" class="add-btn">+</button>
  </div>
</template>


<style scoped lang="scss">
.input-wrapper {
  position: relative;
  width: 100%;
}

.todo-input {
  width: 100%;
  padding: 14px 50px 14px 18px;
  border: 1.5px solid #e0e0e0;
  border-radius: 14px;
  font-size: 15px;
  color: black;
  outline: none;
  box-sizing: border-box;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;

  &::placeholder {
    color: #bbb;
  }

  &:focus {
    border-color: #7c3aed;
    box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.1);
  }
}

.add-btn {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  width: 34px;
  height: 34px;
  border-radius: 10px;
  border: none;
  background: #7c3aed;
  color: #fff;
  font-size: 22px;
  line-height: 1;
  cursor: pointer;
  transition: background 0.2s ease, transform 0.15s ease;
  display: flex;
  align-items: center;
  justify-content: center;

  &:hover {
    background: #6d28d9;
  }

  &:active {
    transform: translateY(-50%) scale(0.92);
  }
}
</style>