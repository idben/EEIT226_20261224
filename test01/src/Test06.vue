<script setup>
import { computed, ref } from 'vue';


const fistName = ref('John')
const lastName = ref('Doe')
// const fullName = computed(() => `${fistName.value} ${lastName.value}`)
const fullName = computed({
    get(){
        return [fistName.value, lastName.value].filter(Boolean).join(' ')
    },
    set(newValue){
        const names = newValue.split(' ')
        fistName.value = names[0] || ''
        lastName.value = names[1] || ''
    }
})
</script>
<template>
    <div class="container py-3">
        <div class="input-group mb-1">
            <span class="input-group-text">姓</span>
            <input v-model="lastName" type="text" class="form-control" autofocus>
        </div>

        <div class="input-group mb-1">
            <span class="input-group-text">名</span>
            <input v-model="fistName" type="text" class="form-control">
        </div>

        <div class="input-group">
            <span class="input-group-text">全名</span>
            <input v-model="fullName" type="text" class="form-control">
        </div>
        
    </div>
</template>
<style scoped></style>