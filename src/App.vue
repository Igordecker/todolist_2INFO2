<script setup>
  import { computed, ref } from 'vue'
  import taskChild from './components/taskChild.vue'
  let novaTarefa = ref('')
  let filtro = ref('')
  let tarefas = ref([
    { id: 1, desc: 'Estudar VueJS', status:'pendente' },
    { id: 2, desc: 'Fazer todo-list', status:'pendente' },
    { id: 3, desc: 'Deploy contador Vue', status: 'concluida' }
  ])

  let tarefasFiltradas = computed(() => {
    if (filtro.value.trim().length > 0) {
      return tarefas.value.filter(item => item.desc.includes(filtro.value));
    }
    else {
      return tarefas.value;
    }
  })

  function adicionar() {
    tarefas.value.push(
      {
        id: Math.max(...tarefas.value.map(item => item.id)),
        desc: novaTarefa.value,
        status: 'pendente'
      }
    )
    novaTarefa.value = '';
  }

  function marcarConcluida(id) {
    const posicao = tarefas.value.findIndex(item => item.id === id);
    tarefas.value[posicao].status = 'concluida';
  }

  function deketarTarefa(id) {
    const posicao = tarefas.value.findIndex(item => item.id === id);
    tarefas.value.splice(posicao,1)
  }
</script>

<template>
  <div class="container">
    <h1>Lista de Tarefas</h1>
    <input type="text" v-model="novaTarefa">
    <button @click="adicionar">Adicionar</button>
    <ul>
      <taskChild v-for="tarefa in tarefasFiltradas"
      :key="tarefa.id"
      :desc="tarefa.desc"
      :id="tarefa.id"
      :status="tarefa.status"
      @excluir="deletarTarefa"
      >
      </taskChild>
    </ul>
    <input type="text" placeholder="Filtrar Tarefa" v-model="filtro">
  </div>
</template>

<style scoped>
  .concluida {
    text-decoration: line-through;
  }

  li {
    cursor: pointer;
  }
</style>
