<template>
  <div class="flex items-center space-x-4">
    <span class="text-lg font-semibold">Счётчик: {{ count }}</span>
    <button 
      @click="increment" 
      class="px-4 py-2 bg-green-500 text-white rounded-lg hover:bg-green-600 transition duration-200"
    >
      +1
    </button>
    <button 
      @click="decrement"
      class="px-4 py-2 bg-yellow-500 text-white rounded-lg hover:bg-yellow-600 transition duration-200"
    >
      -1
    </button>
    <button 
      @click="reset"
      class="px-4 py-2 bg-gray-500 text-white rounded-lg hover:bg-gray-600 transition duration-200"
    >
      Сброс
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Определяем пропс с начальным значением
const props = defineProps({
  initialCount: {
    type: Number,
    default: 0
  }
})

// Определяем события, которые может генерировать компонент
const emit = defineEmits(['count-changed', 'reset-clicked'])

// Локальное состояние
const count = ref(props.initialCount)

// Методы
const increment = () => {
  count.value++
  emit('count-changed', count.value)
}

const decrement = () => {
  count.value--
  emit('count-changed', count.value)
}

const reset = () => {
  count.value = 0
  emit('reset-clicked')
}
</script>