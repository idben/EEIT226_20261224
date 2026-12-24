<script setup>
import { ref, watchEffect } from 'vue';


const count = ref(0)
const name = ref('Vue')

watchEffect(() => {
    console.log(count.value);
    console.log(name.value);
    
})
</script>
<template>
    <div class="container py-3">
        <h1>觀察 watchEffect 行為</h1>
        <button @click="count++" class="btn btn-warning">count: {{ count }}</button>
        <input v-model="name" type="text" placeholder="輸入姓名" class="form-control mt-1">
    </div>
</template>
<style scoped></style>