<template>
  <div class="game-container">
    <h1>🧩 Sliding Puzzle Game</h1>

    <div class="info">
      <div class="card">Moves: {{ moves }}</div>
      <div class="card">Time: {{ timer }}s</div>
    </div>

    <div class="board">
      <div
        v-for="(tile, index) in tiles"
        :key="index"
        class="tile"
        :class="{ empty: tile === 0 }"
        @click="moveTile(index)"
      >
        {{ tile !== 0 ? tile : "" }}
      </div>
    </div>

    <button class="restart" @click="shuffle">
      🔄 Restart Game
    </button>

    <div v-if="won" class="win">
      🎉 Congratulations! You Won!
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue"

const tiles = ref([])
const moves = ref(0)
const timer = ref(0)
const won = ref(false)

let interval = null

// shuffle tiles
const shuffle = () => {
  tiles.value = [1,2,3,4,5,6,7,8,0]
    .sort(() => Math.random() - 0.5)

  moves.value = 0
  timer.value = 0
  won.value = false

  clearInterval(interval)
  interval = setInterval(() => timer.value++, 1000)
}

// move tile
const moveTile = (index) => {
  if (won.value) return

  const emptyIndex = tiles.value.indexOf(0)

  const allowed = [
    emptyIndex - 1,
    emptyIndex + 1,
    emptyIndex - 3,
    emptyIndex + 3
  ]

  if (allowed.includes(index)) {
    ;[tiles.value[index], tiles.value[emptyIndex]] =
      [tiles.value[emptyIndex], tiles.value[index]]

    moves.value++
    checkWin()
  }
}

// win check
const checkWin = () => {
  const correct = [1,2,3,4,5,6,7,8,0]

  if (JSON.stringify(tiles.value) === JSON.stringify(correct)) {
    won.value = true
    clearInterval(interval)
  }
}

onMounted(shuffle)
</script>

<style scoped>
.game-container {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(15px);
  padding: 30px;
  border-radius: 20px;
  text-align: center;
  color: white;
  width: 360px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}

h1 {
  margin-bottom: 15px;
}

.info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
}

.card {
  background: rgba(255,255,255,0.2);
  padding: 10px 15px;
  border-radius: 10px;
  font-weight: bold;
}

.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

.tile {
  height: 90px;
  background: linear-gradient(145deg, #00c6ff, #0072ff);
  border-radius: 12px;
  font-size: 30px;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  transition: 0.3s;
  box-shadow: 0 5px 10px rgba(0,0,0,0.2);
}

.tile:hover {
  transform: scale(1.05);
}

.empty {
  background: rgba(255,255,255,0.2);
  cursor: default;
}

.restart {
  margin-top: 20px;
  padding: 12px 20px;
  border: none;
  border-radius: 10px;
  background: #ff7b00;
  color: white;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

.restart:hover {
  background: #ff9500;
}

.win {
  margin-top: 15px;
  font-size: 20px;
  font-weight: bold;
  color: #ffe600;
}
</style>