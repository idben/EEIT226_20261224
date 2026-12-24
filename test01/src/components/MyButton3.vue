<script setup>
import { useSlots } from 'vue';

const props = defineProps({
    size: {
        type: String,
        default: "md"
    }
})

// useSlots() 執行的結果就等同於 template 中的 $slots
const slots = useSlots()
const isEmpty = () => !slots.icon
</script>
<template>
    <button 
        :class="['btn', 'btn-primary', 'btn-color1', 'm-1', `btn-${props.size}`]"
        :disabled="isEmpty()"
    >
        <!-- $slots 只能使用在 template 中 -->
        <span v-if="$slots.icon" class="me-5">
            <slot name="icon"></slot>
        </span>
        <slot name="default">我是按鈕</slot>
    </button>
</template>
<style scoped>
.btn-color1 {
    --bs-btn-color: #fff;
    --bs-btn-bg: #7c3aed;
    --bs-btn-border-color: #7c3aed;
    --bs-btn-hover-color: #fff;
    --bs-btn-hover-bg: #6d28d9;
    --bs-btn-hover-border-color: #6d28d9;
    --bs-btn-active-color: #fff;
    --bs-btn-active-bg: #5b21b6;
    --bs-btn-active-border-color: #5b21b6;
    --bs-btn-disabled-color: #fff;
    --bs-btn-disabled-bg: #c4b5fd;
    --bs-btn-disabled-border-color: #c4b5fd;
}
</style>