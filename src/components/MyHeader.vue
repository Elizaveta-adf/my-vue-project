<template>
  <div class="bg-gradient-to-r from-blue-500 to-purple-600 text-white">
    <div class="container mx-auto px-6 py-6">
      <h1 class="text-3xl font-bold">Веб приложение "Магазин электроники"</h1>
      <p class="text-sm opacity-90 mt-1">Работа с роутингом и компонентами</p>
      <!-- Слот для дополнительного контента -->
      <slot name="extra">
        <span class="text-xs"></span>
      </slot>
    </div>
  </div>
</template>

<script setup>
// Данный компонент ничего не экспортирует, только отображает разметку
</script>