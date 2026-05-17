<template>
  <div>
    <h1 class="text-3xl font-bold text-blue-600">Главная страница</h1>
    
    <div class="mt-8 grid md:grid-cols-2 gap-8">
      <div class="bg-white rounded-lg shadow-md p-6">
        <h2 class="text-xl font-semibold text-gray-800">О приложении</h2>
        <p class="mt-2 text-gray-600">
          Это демонстрационное приложение "Магазин электроники", созданное с использованием Vue, 
          Vue Router и Composition API.
        </p>
      </div>
      
      <div class="bg-white rounded-lg shadow-md p-6">
        <h2 class="text-xl font-semibold text-gray-800">Технологии</h2>
        <ul class="mt-2 text-gray-600 list-disc list-inside">
          <li>Vue</li>
          <li>Vue Router</li>
          <li>Composition API</li>
          <li>Tailwind CSS</li>
        </ul>
      </div>
    </div>

    <div class="mt-8">
      <img 
        src="/7056078116.jpg"
        class="w-full rounded-lg shadow-md object-cover h-48"
      >
    </div>
  </div>
</template>

<script setup>
// Логика главной страницы
</script>