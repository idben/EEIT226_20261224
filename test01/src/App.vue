<script setup lang="ts">
import MyButton1 from './components/MyButton1.vue';
import MyButton3 from './components/MyButton3.vue';
import MyButton4 from './components/MyButton4.vue';

</script>

<script setup></script>
<template>
  <div class="container py-5">
    <MyButton3 size="sm">
      <template #icon>
        <i class="fa-solid fa-registered"></i>
      </template>
      註冊
    </MyButton3>
    <br><br>
    <MyButton3>
      登入
      <template #icon>
        <i class="fa-solid fa-right-to-bracket"></i>
      </template>
    </MyButton3>
    <br><br>
    <MyButton3 size="lg">
      <template #icon>
        <i class="fa-solid fa-bookmark"></i>
      </template>
      加入我的最愛
    </MyButton3>
    <br>
    <MyButton3 size="lg">
      加入我的最愛
    </MyButton3>
    <br>
    <MyButton1 size="lg">
      <template #icon>
        <i class="fa-solid fa-bookmark"></i>
      </template>
      加入我的最愛
    </MyButton1>
    <br>
    <MyButton1 size="lg">
      加入我的最愛
    </MyButton1>
    <br><br>
    <hr class="border border-primary border-2">
    <MyButton4 text="註冊" size="lg" :icons="['fa-solid', 'fa-registered']" />
    <MyButton4 text="登入" size="md" :icons="['fa-solid', 'fa-right-to-bracket']" />
    <MyButton4 text="加入我的最愛" size="sm" :icons="['fa-solid', 'fa-bookmark']" />
  </div>
</template>
<style scoped></style>