<template>
    <div class="d-flex align-items-center justify-content-center gap-3 mt-4">
        <button class="btn btn-secondary" @click="$emit('change','all')">All</button>
        <button class="btn btn-success" @click="$emit('change','pending')">Pending</button>
        <button class="btn btn-warning" @click="$emit('change','completed')">Completed</button>
    </div>
</template>
<script setup>
    // defineEmits(['change']);
</script>