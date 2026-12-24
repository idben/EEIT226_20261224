<script setup>
import { ref, watch } from 'vue';


const name = ref('')
const message = ref('')
const password = ref('')
const age = ref(18)
const money = ref(90)
const agree = ref(false)
const interests = ref([])
const gender = ref('')
const country = ref('')

const cities = {
  '台北市': ['中正區', '大安區', '信義區'],
  '新北市': ['板橋區', '中和區', '永和區'],
  '桃園市': ['桃園區', '中壢區', '八德區']
}
const city = ref('')
const dist = ref('')
// console.log(cities[city.value]);

watch(city, () => {
    dist.value = ''
})
</script>
<template>
    <div class="container py-3">
        <h1>輸入欄位 v-model 的綁定</h1>
        <div class="input-group mb-1">
            <span class="input-group-text">姓名</span>
            <input v-model="name" type="text" class="form-control" autofocus>
        </div>
        <p class="text-end mb-2">{{ name }}</p>

        <div class="input-group mb-1">
            <span class="input-group-text">姓名</span>
            <textarea v-model="message" class="form-control"></textarea>
        </div>
        <p class="text-end mb-2">{{ message }}</p>

        <!-- <div contenteditable="true">可以編輯的 div</div> -->

        <div class="input-group mb-1">
            <span class="input-group-text">密碼</span>
            <input v-model="password" type="password" class="form-control">
        </div>
        <p class="text-end mb-2">{{ password }}</p>

        <div class="input-group mb-1">
            <span class="input-group-text">年齡</span>
            <input v-model.number="age" type="number" class="form-control">
        </div>
        <p class="text-end mb-2">{{ age }}，type: {{ typeof age }}</p>

        <div class="input-group mb-1">
            <span class="input-group-text">便當錢</span>
            <div class="input-group-text bg-white flex-fill">
                <input v-model.number="money" type="range" min="60" max="1000" step="25" class="form-range">
            </div>
        </div>
        <p class="text-end mb-2">{{ money }}，type: {{ typeof age }}</p>

        <div class="input-group mb-1">
            <div class="input-group-text bg-white">
                <input v-model="agree" type="checkbox" class="form-check-input mt-0">
            </div>
            <span class="input-group-text flex-fill">我同意以上條款</span>
            <button class="btn btn-primary" :disabled="!agree">送出</button>
        </div>
        <p class="text-end mb-2">{{ agree }}</p>

        <div class="input-group mb-1">
            <span class="input-group-text">興趣</span>
            <div class="input-group-text bg-white flex-fill">
                <!-- 寫法 1 for-id 對應 -->
                <!-- <label for="aaa">aaa</label>
                <input id="aaa" type="checkbox"> -->
                <!-- 寫法 2 label 包 checkbox -->
                <label class="me-2 user-select-none">
                    <input v-model="interests" value="科技" type="checkbox" class="form-check-input">
                    科技
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="interests" value="運動" type="checkbox" class="form-check-input">
                    運動
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="interests" value="音樂" type="checkbox" class="form-check-input">
                    音樂
                </label>
            </div>
        </div>
        <p class="text-end mb-2">{{ interests }}</p>

        <div class="input-group mb-1">
            <span class="input-group-text">性別</span>
            <div class="input-group-text bg-white flex-fill">
                <label class="me-2 user-select-none">
                    <input v-model="gender" value="male" type="radio" class="form-check-input">
                    男
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="gender" value="female" type="radio" class="form-check-input">
                    女
                </label>
            </div>
        </div>
        <p class="text-end mb-2">{{ gender }}</p>

        <div class="input-group mb-1">
            <span class="input-group-text">國家</span>
            <select v-model="country" class="form-select">
                <option value="">請選擇</option>
                <option value="台灣">台灣</option>
                <option value="日本">日本</option>
                <option value="美國">美國</option>
            </select>            
        </div>
        <p class="text-end mb-2">{{ country }}</p>

        <div class="input-group mb-1">
            <span class="input-group-text">國家</span>
            <select v-model="city" class="form-select">
                <option value="">請選擇縣市</option>
                <option
                    v-for="(_, name) in cities"
                    :key="name"
                    :value="name"
                >
                    {{ name }}
                </option>
            </select>
            
            <select v-model="dist" class="form-select">
                <option value="">請選擇行政區</option>
                <option
                    v-for="value in cities[city]"
                    :key="value"
                >
                    {{ value }}
                </option>
            </select> 
        </div>
        <p class="text-end mb-2">{{ city }}, {{ dist }}</p>

    </div>
</template>
<style scoped></style>