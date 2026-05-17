<template>
  <div>
    <h1 class="text-3xl font-bold text-blue-600">Контакты</h1>
    <p class="mt-4 text-gray-600 text-lg">Свяжитесь с нами</p>
    
    <div class="mt-8 grid md:grid-cols-2 gap-8">
      <!-- Контактная информация -->
      <div class="bg-white rounded-lg shadow-md p-6">
        <h2 class="text-xl font-semibold text-gray-800 mb-4">Наши контакты</h2>
        <ul class="space-y-3 text-gray-600">
          <li class="flex items-center">
            Email: info@tpu.ru
          </li>
          <li class="flex items-center">
            Телефон: +7 (123) 456-78-90
          </li>
          <li class="flex items-center">
            Адрес: г. Томск, ул. Ленина, д. 1
          </li>
          <li class="flex items-center">
            Режим работы: Пн-Пт 9:00 - 21:00
          </li>
        </ul>
      </div>

      <!-- Форма обратной связи -->
      <div class="bg-white rounded-lg shadow-md p-6">
        <h2 class="text-xl font-semibold text-gray-800 mb-4">Напишите нам</h2>
        <form @submit.prevent="submitForm" class="space-y-4">
          <div>
            <label class="block text-gray-700 mb-1">Ваше имя</label>
            <input 
              v-model="form.name"
              type="text"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-purple-500"
              required
            >
          </div>
          <div>
            <label class="block text-gray-700 mb-1">Email</label>
            <input 
              v-model="form.email"
              type="email"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-purple-500"
              required
            >
          </div>
          <div>
            <label class="block text-gray-700 mb-1">Сообщение</label>
            <textarea 
              v-model="form.message"
              rows="3"
              class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:border-purple-500"
              required
            ></textarea>
          </div>
          <button 
            type="submit"
            class="w-full bg-purple-600 text-white py-2 rounded-lg hover:bg-purple-700 transition duration-200"
          >
            Отправить
          </button>
        </form>
        <p v-if="showSuccess" class="mt-4 text-green-600 text-center">
          Сообщение отправлено! Спасибо!
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  message: ''
})

const showSuccess = ref(false)

const submitForm = () => {
  console.log('Форма отправлена:', form.value)
  showSuccess.value = true
  // Очистка формы
  form.value = { name: '', email: '', message: '' }
  // Скрыть сообщение через 3 секунды
  setTimeout(() => {
    showSuccess.value = false
  }, 3000)
}
</script>