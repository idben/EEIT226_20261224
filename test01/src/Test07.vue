<script setup>
import { onWatcherCleanup, ref, watch } from 'vue';

const count = ref(0)
const message = ref('')
const keyword = ref('')

watch(count, (newValue, oldValue) => {
    message.value = `count 從 ${oldValue} 變成 ${newValue}`
})

watch(keyword, (newValue, oldValue, onCleanup) => {
    // 防抖
    // console.log(`發送 API 請求，搜尋：${newValue}`);
    // 副作用
    const timer = setTimeout(() => {
        console.log(`發送 API 請求，搜尋：${newValue}`);
    }, 500)

    // onCleanup 清副作用的
    // onCleanup(() => {
    //     clearTimeout(timer)
    // })

    // onCleanup 是較舊的方法，需要參數傳入才能使用
    // 最新方法加入 onWatcherCleanup，不需依賴參數
    // 兩方法併行
    onWatcherCleanup(() => {
        clearTimeout(timer)
    })
})
</script>
<template>
    <div class="container py-3">
        <h1>觀察 watch 行為</h1>
        <button @click="count++" class="btn btn-warning">count: {{ count }}</button>
        <p>{{ message }}</p>
        <hr>
        <h1>watch 的實際應用</h1>
        <input v-model="keyword" type="text" class="form-control" placeholder="搜尋商品">
        <hr>
        <h1>watch 的實際應用 2 地址的下拉式選單</h1>
    </div>
</template>
<style scoped></style>