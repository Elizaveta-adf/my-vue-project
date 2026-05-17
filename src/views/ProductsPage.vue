<template>
  <div>
    <h1 class="text-3xl font-bold text-blue-600">Наши товары</h1>
    <p class="mt-4 text-gray-600 text-lg">Выберите понравившиеся товары</p>
    
    <!-- Интерактивный счётчик -->
    <div class="mt-6 p-4 bg-gray-100 rounded-lg">
      <h3 class="font-semibold text-gray-800 mb-3">Интерактивный счётчик (демонстрация props и emits):</h3>
      <CounterButton 
        :initialCount="5" 
        @count-changed="handleCountChange"
        @reset-clicked="handleReset"
      />
      <p v-if="lastAction" class="mt-3 text-sm text-gray-500">
        Последнее действие: {{ lastAction }}
      </p>
    </div>

    <!-- Список товаров -->
    <div class="grid md:grid-cols-3 gap-6 mt-8">
      <div 
        v-for="product in products" 
        :key="product.id" 
        class="border rounded-lg p-4 shadow-md hover:shadow-lg transition duration-200"
      >
        <div class="text-4xl mb-3">{{ product.emoji }}</div>
        <h3 class="text-xl font-semibold text-gray-800">{{ product.name }}</h3>
        <p class="text-gray-500 mt-2 text-sm">{{ product.description }}</p>
        <div class="mt-4 flex items-center justify-between">
          <span class="text-2xl font-bold text-green-600">{{ product.price }} ₽</span>
          <button 
            @click="addToCart(product)"
            class="px-3 py-1 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition text-sm"
          >
            В корзину
          </button>
        </div>
      </div>
    </div>

    <!-- Корзина -->
    <div class="mt-10 bg-white rounded-lg shadow-md p-6">
      <h2 class="text-2xl font-semibold text-gray-800">Корзина</h2>
      <p v-if="cart.length === 0" class="text-gray-500 mt-2">Корзина пуста</p>
      <div v-else class="mt-4">
        <div 
          v-for="item in cart" 
          :key="item.id"
          class="flex justify-between items-center py-2 border-b"
        >
          <span>{{ item.name }}</span>
          <span class="font-semibold">{{ item.price }} ₽</span>
        </div>
        <div class="mt-4 text-right">
          <span class="font-bold">Итого: {{ totalPrice }} ₽</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import CounterButton from '../components/CounterButton.vue'

// Локальное состояние
const lastAction = ref('')
const cart = ref([])

// Данные о продуктах
const products = ref([
  { id: 1, name: 'Ноутбук', description: 'Мощный ноутбук для работы и игр', price: 50000},
  { id: 2, name: 'Смартфон', description: 'Современный смартфон с отличной камерой', price: 30000},
  { id: 3, name: 'Наушники', description: 'Беспроводные наушники с шумоподавлением', price: 8000},
  { id: 4, name: 'Клавиатура', description: 'Механическая клавиатура с подсветкой', price: 5000},
  { id: 5, name: 'Мышь', description: 'Игровая мышь с высокой точностью', price: 3000},
  { id: 6, name: 'Монитор', description: '4K монитор для профессиональной работы', price: 25000}
])

// Обработчики событий от CounterButton
const handleCountChange = (newValue) => {
  lastAction.value = `Счётчик изменён на: ${newValue}`
}

const handleReset = () => {
  lastAction.value = 'Счётчик сброшен'
}

// Добавление товара в корзину
const addToCart = (product) => {
  cart.value.push(product)
  lastAction.value = `Добавлен в корзину: ${product.name}`
}

// Общая стоимость корзины
const totalPrice = computed(() => {
  return cart.value.reduce((sum, item) => sum + item.price, 0)
})
</script>