<template>
    <div class="container">
        <div class="input-box p-3 d-flex align-items-center justify-content-center gap-3  rounded ">
            <input type="text" class="form-control" placeholder="Add a new task..." v-model="add" @keyup.enter="addTask">
            <button @click="addTask" class="btn btn-primary ">Add</button>
        </div>
    </div>
</template>
<script setup>
import { ref } from 'vue';
    const emite=defineEmits(['add']);
    const add=ref('');
    const store=ref([]);
    const addTask=()=>{
        if(add.value.trim()=== '') return;
        emite('add', add.value);
        add.value='';
        console.log(add.value)
    }


</script>