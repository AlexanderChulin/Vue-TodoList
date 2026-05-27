<script setup lang="ts">

import AppHeader from './components/AppHeader.vue'
import TodoList from './components/TodoList.vue'
import './styles/global.css'

</script>

<template>

  <div class="page-shell">

    <div class="orb orb-blue" aria-hidden="true"></div>
    <div class="orb orb-pink" aria-hidden="true"></div>
    <div class="orb orb-purple" aria-hidden="true"></div>

    <main class="app-card">

      <AppHeader />

      <TodoList />

    </main>

  </div>

</template>