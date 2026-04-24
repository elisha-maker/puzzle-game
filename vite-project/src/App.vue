<template>
  <div class="app">
    <PuzzleGame />
  </div>
</template>

<script setup>
import PuzzleGame from "./components/PuzzleGame.vue"
</script>

<style>
body {
  margin: 0;
  background: linear-gradient(135deg, #1e3c72, #2a5298);
  font-family: "Poppins", sans-serif;
}

.app {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
</style>