<script setup>
import { reactive, ref, watch } from 'vue';

const form = reactive({
    name: '',
    email: '',
    password: '',
    confirmPassword: '',
    gender: '',
    interests: [],
    agree: false
})

const errors = reactive({
    name: '',
    email: '',
    password: '',
    confirmPassword: ''
})

const validateName = () => {
  if (!form.name) {
    errors.name = '請輸入姓名'
  } else if (form.name.length < 2) {
    errors.name = '姓名至少需要 2 個字'
  } else {
    errors.name = ''
  }
}

const validateEmail = () => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!form.email) {
    errors.email = '請輸入電子郵件'
  } else if (!emailRegex.test(form.email)) {
    errors.email = '請輸入有效的電子郵件格式'
  } else {
    errors.email = ''
  }
}

const validatePassword = () => {
  if (!form.password) {
    errors.password = '請輸入密碼'
  } else if (form.password.length < 8) {
    errors.password = '密碼至少需要 8 個字元'
  } else {
    errors.password = ''
  }

  if (form.confirmPassword) validateConfirmPassword()
}


</script>
<template>
    <div class="container py-3">
        <h1>表單驗證</h1>
        <div class="input-group mb-1">
            <span class="input-group-text">姓名</span>
            <input v-model="form.name" type="text" class="form-control" autofocus>
        </div>

        <div class="input-group mb-1">
            <span class="input-group-text">信箱</span>
            <input v-model="form.email" type="text" class="form-control">
        </div>

        <div class="input-group mb-1">
            <span class="input-group-text">密碼</span>
            <input v-model="form.password" type="password" class="form-control">
        </div>

        <div class="input-group mb-1">
            <span class="input-group-text">確認密碼</span>
            <input v-model="form.confirmPassword" type="password" class="form-control">
        </div>

        <div class="input-group mb-1">
            <span class="input-group-text">性別</span>
            <div class="input-group-text bg-white flex-fill">
                <label class="me-2 user-select-none">
                    <input v-model="form.gender" value="male" type="radio" class="form-check-input">
                    男
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="form.gender" value="female" type="radio" class="form-check-input">
                    女
                </label>
            </div>
        </div>

        <div class="input-group mb-1">
            <span class="input-group-text">興趣</span>
            <div class="input-group-text bg-white flex-fill">
                <label class="me-2 user-select-none">
                    <input v-model="form.interests" value="科技" type="checkbox" class="form-check-input">
                    科技
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="form.interests" value="運動" type="checkbox" class="form-check-input">
                    運動
                </label>
                <label class="me-2 user-select-none">
                    <input v-model="form.interests" value="音樂" type="checkbox" class="form-check-input">
                    音樂
                </label>
            </div>
        </div>

        <div class="input-group mb-1">
            <div class="input-group-text bg-white">
                <input v-model="form.agree" type="checkbox" class="form-check-input mt-0">
            </div>
            <span class="input-group-text flex-fill">我同意以上條款</span>
            <button class="btn btn-primary" :disabled="!form.agree">送出</button>
        </div>

        <pre>{{ form }}</pre>

    </div>
</template>
<style scoped></style>