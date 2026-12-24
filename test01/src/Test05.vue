<script setup>
import { onMounted, onUnmounted, ref } from 'vue';


const windowWidth = ref(window.innerWidth)
let timer = null

const handleResize = () => windowWidth.value = window.innerWidth

onMounted(() => {
    console.log("元件已經掛載");
    window.addEventListener('resize', handleResize)
    timer = setInterval(() => {
        console.log("每秒執行一次", Date.now());
    }, 1000)
})

onUnmounted(() => {
    console.log("元件已經缷載");
    window.removeEventListener('resize', handleResize)
    clearInterval(timer)
})

</script>
<template>
    <p class="display-1 text-center text-primary">{{ windowWidth }}</p>
</template>
<style scoped></style>