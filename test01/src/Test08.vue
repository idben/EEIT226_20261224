<script setup>
import { reactive, ref, watch } from 'vue';


const user = reactive({
    name: '',
    email: ''
})

const log = ref('')

watch(
    () => user.name, 
    (newValue) => {
        console.log("user 發生變化", user);
        log.value = `user.name 發生變化: ${user.name}`
    }
)
</script>
<template>
    <div class="container py-3">
        <h1>watch reactive</h1>
        <div class="input-group mb-1">
            <span class="input-group-text">姓名</span>
            <input v-model.lazy="user.name" type="text" class="form-control" autofocus>
        </div>

        <div class="input-group mb-1">
            <span class="input-group-text">郵件</span>
            <input v-model="user.email" type="text" class="form-control">
        </div>

        <p>{{ log }}</p>
    </div>
</template>
<style scoped></style>