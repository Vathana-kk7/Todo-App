<template>
  <div class="container shadow-lg p-4 mt-5 w-25">
    <h1 class="text-center ">Todo App</h1>
    <Todoinput
      @add="AddTask"
    />
    <!-- pending -->
    

    <Todofilter  @change="filter = $event" />
    <ul class="mt-3">
      <li class="text-center align-items-center justify-content-center list-unstyled fw-bold d-flex gap-2" v-for="(item, ind) in filteredTodos" :key="ind">
        <span :style="{ textDecoration: item.completed ? 'line-through' : 'none' }">
          {{ item.add }}
        </span>
        <input 
          type="checkbox" 
          v-model="item.completed"
          @change="save"
        />
        <button @click="remove(ind)" style="width: 30px; height: 35px; display: flex; justify-content: center; align-items: center; border: none; border-radius: 5px; ">❌</button>
      </li>
      <h6 class="text-center">{{ totaltask }}task</h6>
      <h6 class="text-center">{{ completedtask }}complete</h6>
      <h6 class="text-center">{{ pendingtask }}pending</h6>
      <button class="btn btn-danger mx-auto" @click="clearAll()">ClearAll</button>
    </ul>
  </div>
</template>
<script setup>
  import { computed, onMounted, ref } from 'vue';
  import Todofilter from './components/Todofilter.vue';
  import Todoinput from './components/Todoinput.vue';

  const data=ref([]);
  const save=()=>{
    localStorage.setItem('Data', JSON.stringify(data.value));
  }
  onMounted(() => {
    const saved = localStorage.getItem('Data')
    if (saved) data.value = JSON.parse(saved)
  })
  const remove=(id)=>{
    data.value=data.value.filter((item,ind)=> ind !== id);
    save();
  }
  const AddTask=(item)=>{
    data.value.push({
    add: item,
    completed: false
  })
  console.log(data.value)
    save();
  }
  //total task
  const totaltask=computed(() => data.value.length)
  //completed task
  const completedtask=computed(() => data.value.filter(t => t.completed).length)
  //pending task
  const pendingtask=computed(() => data.value.filter(t => !t.completed).length)
  //filter task
  const filter = ref('all')
  const filteredTodos = computed(() => {
    if (filter.value === 'completed') {
      return data.value.filter(t => t.completed)
    }

    if (filter.value === 'pending') {
      return data.value.filter(t => !t.completed)
    }
    return data.value
  })
  //cleat all
  const clearAll = () => {
    data.value = []
    localStorage.removeItem("Data");
    save();
  }
</script>

