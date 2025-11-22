<template>
  <div class="container">
    <!-- Dropdown тіл таңдау -->
    <div class="language-dropdown">
      <span @click="toggleDropdown">{{ languages[lang] }}</span>
      <span class="arrow" :class="{ open: dropdownOpen }" @click="toggleDropdown">▼</span>
      <ul v-if="dropdownOpen" class="dropdown-menu">
        <li v-for="(label, key) in languages" :key="key" @click.stop="selectLang(key)">
          {{ label }}
        </li>
      </ul>
    </div>

    <!-- Логотип және атауы -->
    <div class="header">
      <h1>Café Bakharat</h1>
    </div>

    <!-- Форма карточкасы -->
    <div class="card">
      <h2>{{ texts.welcome[lang] }}</h2>
      <p>{{ texts.subtitle[lang] }}</p>

      <!-- Mode батырмалары -->
      <div class="mode-switch">
        <button :class="{ active: mode === 'reserve' }" @click="mode = 'reserve'">
          {{ texts.reserve[lang] }}
        </button>
        <button :class="{ active: mode === 'join' }" @click="mode = 'join'">
          {{ texts.join[lang] }}
        </button>
      </div>

      <!-- Input өрістері -->
      <div class="form-fields">
        <input class="medium-input" type="number" v-model="tableNumber" :placeholder="texts.tableNumber[lang]" />
        <input class="medium-input" v-model="reserveName" :placeholder="texts.reserveName[lang]" />
        <input class="medium-input" v-model="userName" :placeholder="texts.userName[lang]" />

        <!-- Төлем әдісі тек бронь жасау режимінде -->
        <div v-if="mode === 'reserve'" class="payment">
          <p>{{ texts.paymentMethod[lang] }}</p>
          <label><input type="radio" value="kaspi" v-model="payment" /> {{ texts.kaspi[lang] }}</label>
          <label><input type="radio" value="halyk" v-model="payment" /> {{ texts.halyk[lang] }}</label>
        </div>

        <!-- Submit батырмасы -->
        <button class="submit-btn" @click="submitForm">
          {{ mode === 'reserve' ? texts.reserve[lang] : texts.join[lang] }}
        </button>

        <!-- Хабар шығару -->
        <p v-if="message" class="message">{{ message }}</p>
      </div>
    </div>

    <button class="waiter-btn">🧑‍🍳 {{ texts.waiter[lang] }}</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const lang = ref('kk')
const dropdownOpen = ref(false)
const mode = ref('reserve')
const tableNumber = ref('')
const reserveName = ref('')
const userName = ref('')
const payment = ref('kaspi')
const message = ref('') 

const languages = {
  kk: 'Қазақша',
  ru: 'Русский',
  en: 'English'
}

const toggleDropdown = () => {
  dropdownOpen.value = !dropdownOpen.value
}

const selectLang = (key) => {
  lang.value = key
  dropdownOpen.value = false
}

const texts = {
  welcome: { kk: 'Қош келдіңіз!', ru: 'Добро пожаловать!', en: 'Welcome!' },
  subtitle: { kk: 'Стол брондау немесе қосылу', ru: 'Бронирование стола или присоединение', en: 'Reserve a table or join' },
  reserve: { kk: 'Бронь жасау', ru: 'Забронировать', en: 'Reserve' },
  join: { kk: 'Қосылу', ru: 'Присоединиться', en: 'Join' },
  tableNumber: { kk: 'Стол нөмірі', ru: 'Номер стола', en: 'Table number' },
  reserveName: { kk: 'Бронь атауы', ru: 'Название брони', en: 'Reservation name' },
  userName: { kk: 'Сіздің атыңыз', ru: 'Ваше имя', en: 'Your name' },
  paymentMethod: { kk: 'Төлем әдісі', ru: 'Метод оплаты', en: 'Payment method' },
  kaspi: { kk: 'Каспий', ru: 'Kaspi', en: 'Kaspi' },
  halyk: { kk: 'Халық банк', ru: 'Halyk Bank', en: 'Halyk Bank' },
  waiter: { kk: 'Официант панелі', ru: 'Панель официанта', en: 'Waiter panel' },
  fillFields: { kk: 'Барлық өрістерді толтырыңыз!', ru: 'Заполните все поля!', en: 'Please fill in all fields!' },
  booked: { kk: 'Брондалды!', ru: 'Забронировано!', en: 'Reserved!' },
  joined: { kk: 'Столға қосылды!', ru: 'Присоединились к столу!', en: 'Joined the table!' }
}

const submitForm = () => {
  if (!tableNumber.value || !reserveName.value || !userName.value) {
    message.value = texts.fillFields[lang.value]
    return
  }

  message.value = mode.value === 'reserve' ? texts.booked[lang.value] : texts.joined[lang.value]
  tableNumber.value = ''
  reserveName.value = ''
  userName.value = ''
  payment.value = 'kaspi'
}
</script>

<style>
body {
  margin: 0;
  font-family: 'Inter', sans-serif;
  background-color: #FFF7EA;
}

.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 32px;
  position: relative;
}

.language-dropdown {
  position: absolute;
  top: 20px;
  right: 40px;
  display: inline-flex;
  align-items: center;
  background: #F3F4F6;
  padding: 12px 16px;
  border-radius: 20px;
  cursor: pointer;
  user-select: none;
  font-size: 18px;
  z-index: 20;
}

.language-dropdown .arrow {
  margin-left: 10px;
  transition: transform 0.3s;
}

.language-dropdown .arrow.open {
  transform: rotate(180deg);
}

.language-dropdown .dropdown-menu {
  position: absolute;
  top: 100%;
  right: 0;
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  margin-top: 6px;
  width: 140px;
  z-index: 30;
}

.language-dropdown .dropdown-menu li {
  padding: 10px 16px;
  cursor: pointer;
  transition: background 0.2s;
}

.language-dropdown .dropdown-menu li:hover {
  background: #F3F4F6;
}

.header {
  text-align: center;
  margin-bottom: 32px;
}

.header h1 {
  font-size: 48px;
  color: #F97316;
  margin: 0;
}

.card {
  background: #fff;
  border-radius: 36px;
  box-shadow: 0 10px 24px rgba(0,0,0,0.15);
  padding: 56px;
  width: 100%;
  max-width: 1000px;
  text-align: center;
}

.card h2 {
  font-size: 36px;
  margin-bottom: 20px;
}

.card p {
  color: #6B7280;
  margin-bottom: 36px;
  font-size: 20px;
}

.mode-switch {
  display: flex;
  background: #F3F4F6;
  border-radius: 24px;
  padding: 10px;
  margin-bottom: 36px;
}

.mode-switch button {
  flex: 1;
  padding: 18px 0;
  border: none;
  border-radius: 24px;
  background: transparent;
  color: #9CA3AF;
  font-weight: 600;
  cursor: pointer;
  font-size: 20px;
  transition: all 0.2s;
}

.mode-switch button.active {
  background: #fff;
  box-shadow: 0 6px 16px rgba(0,0,0,0.15);
  color: #111827;
}

.form-fields {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

/* Орташа input-тар */
.medium-input {
  padding: 22px 20px;
  font-size: 20px;
  border-radius: 26px;
  border: 2px solid #D1D5DB;
  background-color: #FFF7EA;
  outline: none;
  transition: all 0.3s;
}

.medium-input:focus {
  border-color: #F97316;
  box-shadow: 0 0 0 6px rgba(249,115,22,0.2);
  background-color: #FFF3D6;
}

.payment {
  text-align: left;
  font-size: 20px;
}

.payment label {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 8px;
  cursor: pointer;
}

.submit-btn {
  width: 100%;
  padding: 20px;
  background: #F97316;
  color: #fff;
  border: none;
  border-radius: 28px;
  font-size: 22px;
  cursor: pointer;
  margin-top: 20px;
  transition: background 0.2s;
}

.submit-btn:hover {
  background: #1F2937;
}

.message {
  color: #F97316;
  font-weight: 600;
  margin-top: 20px;
  font-size: 22px;
}

.waiter-btn {
  margin-top: 48px;
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 16px 28px;
  background: #fff;
  color: #4B5563;
  border-radius: 28px;
  box-shadow: 0 6px 16px rgba(0,0,0,0.1);
  border: none;
  cursor: pointer;
  font-size: 22px;
  transition: background 0.2s;
}

.waiter-btn:hover {
  background: #F9FAFB;
}
</style>
