<script setup lang="ts">
import { ref } from 'vue';
import Test05 from './Test05.vue';

const isShow = ref(true)
</script>

<script setup></script>
<template>
    <div class="container py-5">
        <button
         @click="isShow = !isShow"
         class="btn btn-info">
          切換元件
        </button>
        <Test05 v-if="isShow" />
    </div>
</template>
<style scoped></style>