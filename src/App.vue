<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Шапка сайта (Header) -->
    <MyHeader>
      <template #extra>

      </template>
    </MyHeader>

    <!-- Навигационная панель -->
    <nav class="bg-white shadow-md sticky top-0 z-10">
      <div class="container mx-auto px-6 py-4">
        <div class="flex space-x-6">
          <RouterLink 
            to="/" 
            class="text-gray-700 hover:text-blue-500 transition duration-200"
            active-class="text-blue-600 font-bold border-b-2 border-blue-600"
          >
            Главная
          </RouterLink>
          <RouterLink 
            to="/about" 
            class="text-gray-700 hover:text-blue-500 transition duration-200"
            active-class="text-blue-600 font-bold border-b-2 border-blue-600"
          >
            О нас
          </RouterLink>
          <RouterLink 
            to="/products" 
            class="text-gray-700 hover:text-blue-500 transition duration-200"
            active-class="text-blue-600 font-bold border-b-2 border-blue-600"
          >
            Товары
          </RouterLink>
          <RouterLink 
            to="/contacts" 
            class="text-gray-700 hover:text-blue-500 transition duration-200"
            active-class="text-blue-600 font-bold border-b-2 border-blue-600"
          >
            Контакты
          </RouterLink>
        </div>
      </div>
    </nav>

    <!-- Место для отображения текущей страницы -->
    <main class="container mx-auto px-6 py-8">
      <RouterView />
    </main>

    <!-- Подвал (Footer) -->
    <footer class="bg-gray-800 text-white text-center py-6 mt-12">
      <p>© 2026 Веб приложение "Магазин электроники". Все права защищены.</p>
    </footer>
  </div>
</template>

<script setup>
import MyHeader from './components/MyHeader.vue'
</script>
