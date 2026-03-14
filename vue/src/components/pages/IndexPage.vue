<template>
  <div class="game-page">
    <h1>Разливайка</h1>

    <div class="game-page__panel">
      <button
        class="game-page__button game-page__button--new-game"
        @click="() => startNewGame()"
      >
        Новая игра
      </button>
      <button
        class="game-page__button"
        :class="hardMode ? 'game-page__button--hard' : 'game-page__button--normal'"
        @click="() => toggleHardMode()"
      >
        {{ hardMode ? 'Сложный режим' : 'Нормальный режим' }}
      </button>
      <div>Сделано ходов: {{ moves }}</div>
    </div>

    <button
      class="game-page__button game-page__button--leaderboard"
      @click="() => toggleLeaderboard()"
     >
      РЕКОРДЫ
    </button> 

    <div class="game-page__timer">
      Время: {{ formattedTime }}
    </div>

    <div v-if="isWin" class="game-page__win">Победа!</div>

    <div class="game-page__bottles-grid">
      <Bottle
        v-for="(bottle, index) in bottles"
        :key="index"
        :bottle="bottle"
        :index="index"
        :is-selected="isBottleSelected(index)"
        :is-blocked="isBottleBlocked(index)"
        @select="() => handleBottleClick(index)"
      />
    </div>

    <LeaderboardPanel
      v-if="showLeaderboard"
      :leaderboard="currentLeaderboard"
      :mode="leaderboardMode"
      @close="() => toggleLeaderboard()"
      @change-mode="(newMode) => leaderboardMode = newMode"
    />  
  </div>
</template>

<script>
import Bottle from '../Bottle.vue'
import LeaderboardPanel from '../LeaderboardPanel.vue'
import { MAX_LAYERS, COLOR_COUNT, EMPTY_BOTTLES, BOTTLE_COUNT, COLORS, STORAGE_KEY, STORAGE_KEY_LEADERBOARD_NORMAL, STORAGE_KEY_LEADERBOARD_HARD } from '../game-settings.js'

export default {
  name: 'IndexPage',
  components: {
    Bottle,
    LeaderboardPanel
  },
  data() {
    return {
      bottles: [],
      selectedBottleIndex: null,
      moves: 0,
      hardMode: false,
      blockedBottleIndex: null,
      isWin: false,
      timer: 0,
      timerInterval: null,
      gameStarted: false,
      showLeaderboard: false,
      leaderboardMode: 'normal',
      normalLeaderboard: [],
      hardLeaderboard: []
    }
  },
  computed: {
    formattedTime() {
      const mins = Math.floor(this.timer / 60)
      const secs = this.timer % 60
      return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
    },
    currentLeaderboard() {
      return this.leaderboardMode === 'normal'
        ? this.normalLeaderboard
        : this.hardLeaderboard
    }
  },
  created() {
    this.loadGame()
    this.loadLeaderboard()
  },
  beforeUnmount() {
    this.stopTimer()
  },
  methods: {
    toggleHardMode() {
      this.hardMode = !this.hardMode
      this.startNewGame()
    },
    toggleLeaderboard() {
      this.showLeaderboard = !this.showLeaderboard
    },
    selectBlockedBottle() {
      if (!this.hardMode) {
        this.blockedBottleIndex = null
        return
      }
      const availableBottles = this.bottles
        .map((_, index) => index)
        .filter((index) => this.bottles[index].layers.length > 0)

      if (availableBottles.length > 0) {
        const randomIndex = Math.floor(Math.random() * availableBottles.length)
        this.blockedBottleIndex = availableBottles[randomIndex]
      } else {
        this.blockedBottleIndex = null
      }
    },
    isBottleBlocked(index) {
      return this.hardMode && this.blockedBottleIndex === index
    },
    startTimer() {
      if (this.timerInterval) return
      this.gameStarted = true
      this.timerInterval = setInterval(() => {
        this.timer += 1
      }, 1000)
    },
    stopTimer() {
      if (this.timerInterval) {
        clearInterval(this.timerInterval)
        this.timerInterval = null
      }
    },
    resetTimer() {
      this.stopTimer()
      this.timer = 0
      this.gameStarted = false
    },
    formatTime(seconds) {
      const mins = Math.floor(seconds / 60)
      const secs = seconds % 60
      return `${mins.toString().padStart(2, "0")}: ${secs.toString().padStart(2, "0")}`
    },
    loadGame() {
      const savedState = localStorage.getItem(STORAGE_KEY)
      if (savedState) {
        const parsedState = JSON.parse(savedState)
        this.bottles = parsedState.bottles
        this.moves = parsedState.moves
        this.selectedBottleIndex = null
        this.hardMode = parsedState.hardMode
        this.isWin = parsedState.isWin
        
        if (this.hardMode && !this.isWin) {
          this.blockedBottleIndex = parsedState.blockedBottleIndex
        }

        this.timer = parsedState.timer
        this.gameStarted = parsedState.gameStarted
        if (this.gameStarted && !this.isWin) {
          this.startTimer()
        }

        return
      }
      this.startNewGame(false)
    },
    startNewGame(toSave = true) {
      const bottles = this.generateBottles()

      this.bottles = bottles
      this.selectedBottleIndex = null
      this.moves = 0
      this.blockedBottleIndex = null
      this.isWin = false

      if (this.hardMode) {
        this.selectBlockedBottle()
      }

      this.gameStarted = false
      this.resetTimer()

      if (toSave) {
        localStorage.removeItem(STORAGE_KEY)
      }
    },
    saveGame() {
      const state = {
        bottles: this.bottles,
        moves: this.moves,
        hardMode: this.hardMode,
        blockedBottleIndex: this.blockedBottleIndex,
        isWin: this.isWin,
        timer: this.timer,
        gameStarted: this.gameStarted
      }
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state))
    },
    loadLeaderboard() {
      const normalSaved = localStorage.getItem(STORAGE_KEY_LEADERBOARD_NORMAL)
      const hardSaved = localStorage.getItem(STORAGE_KEY_LEADERBOARD_HARD)

      if (normalSaved) {
        this.normalLeaderboard = JSON.parse(normalSaved)
      }
      if (hardSaved) {
        this.hardLeaderboard = JSON.parse(hardSaved)
      }
    },
    saveLeaderboard(time) {
      const leaderboardKey = this.hardMode
        ? STORAGE_KEY_LEADERBOARD_HARD
        : STORAGE_KEY_LEADERBOARD_NORMAL

      const currentLeaderboard = this.hardMode
        ? this.hardLeaderboard
        : this.normalLeaderboard

      const newRecord = {
        time: time
      }

      const updatedLeaderboard = [...currentLeaderboard, newRecord]
        .sort((a, b) => a.time - b.time)
        .slice(0, 10)

      if (this.hardMode) {
        this.hardLeaderboard = updatedLeaderboard
      } else {
        this.normalLeaderboard = updatedLeaderboard
      }

      localStorage.setItem(leaderboardKey, JSON.stringify(updatedLeaderboard))
    },
    isTimeInTop10(time) {
      const currentLeaderboard = this.hardMode
        ? this.hardLeaderboard
        : this.normalLeaderboard

      if (currentLeaderboard.length < 10) return true

      const worstTime = currentLeaderboard[currentLeaderboard.length - 1].time
      return time < worstTime
    },
    shuffleArray(array) {
      const shuffled = [...array]

      shuffled.forEach((_, index) => {
        const randomIndex = Math.floor(Math.random() * array.length)
        const temp = shuffled[index]
        shuffled[index] = shuffled[randomIndex]
        shuffled[randomIndex] = temp
      })

      return shuffled
    },
    createAllLayers(unitAmount) {
      const layers = []
      const gameColors = COLORS.slice(0, COLOR_COUNT)

      gameColors.forEach((color) => {
        const colorLayers = Array.from({ length: MAX_LAYERS }, () => ({
          color: color,
          amount: unitAmount
        }))
        layers.push(...colorLayers)
      })

      return layers
    },
    generateBottles() {
      const unitAmount = 100 / MAX_LAYERS
      const allLayers = this.createAllLayers(unitAmount)
      const shuffledLayers = this.shuffleArray(allLayers)
      const bottles = Array.from({ length : BOTTLE_COUNT})
        .map((_, bottleIndex) => {
          if (bottleIndex >= COLOR_COUNT) {
            return { layers: [] }
          }

        const startIndex = bottleIndex * MAX_LAYERS
        const bottleLayers = shuffledLayers.slice(startIndex, startIndex + MAX_LAYERS)

        return {
          layers: this.normaliseLayers(bottleLayers)
        }
      })
      return this.checkWin(bottles) ? this.generateBottles() : bottles
    },
    isBottleSelected(index) {
      return this.selectedBottleIndex === index
    },
    handleBottleClick(index) {
      if (this.isWin) {
        return
      }

      if (!this.gameStarted) {
        this.startTimer()
      }

      if (this.hardMode && this.blockedBottleIndex === index) {
        return
      }

      if (this.selectedBottleIndex === null) {
        this.selectedBottleIndex = index
        return
      }

      if (this.selectedBottleIndex === index) {
        this.selectedBottleIndex = null
        return
      }

      if (this.hardMode && this.blockedBottleIndex === index) {
        this.selectedBottleIndex = null
        return
      }

      const result = this.pourLayer(this.selectedBottleIndex, index)

      if (!result.success) {
        this.selectedBottleIndex = null
        return
      }

      this.moves += 1
      this.selectedBottleIndex = null
      this.isWin = this.checkWin(this.bottles)
      
      if (this.isWin) {
        this.stopTimer()
                  this.saveGame()
        if (this.isTimeInTop10(this.timer)) {
          this.saveLeaderboard(this.timer)
        }
      } else {
        if (this.hardMode) {
          this.selectBlockedBottle()
        }
        this.saveGame()
      }
    },
    pourLayer(sourceIndex, targetIndex) {
      const sourceBottle = this.bottles[sourceIndex]
      const targetBottle = this.bottles[targetIndex]
      const sourceTopLayer = this.getTopLayer(sourceBottle)

      if (!sourceTopLayer) {
        return { success: false }
      }

      const freeSpace = 100 - this.getBottleFill(targetBottle)
      if (freeSpace <= 0) {
        return { success: false }
      }

      const targetTopLayer = this.getTopLayer(targetBottle)
      const createsNewLayer = !targetTopLayer || targetTopLayer.color !== sourceTopLayer.color

      if (createsNewLayer && targetBottle.layers.length >= MAX_LAYERS) {
        return { success: false }
      }

      const transferAmount = Math.min(sourceTopLayer.amount, freeSpace)
      if (transferAmount <= 0) {
        return { success: false }
      }

      if (targetTopLayer && targetTopLayer.color === sourceTopLayer.color) {
        targetTopLayer.amount += transferAmount
      } else {
        targetBottle.layers.push({
          color: sourceTopLayer.color,
          amount: transferAmount,
        })
      }

      sourceTopLayer.amount -= transferAmount
      sourceBottle.layers = sourceBottle.layers.filter((layer) => layer.amount > 0)
      sourceBottle.layers = this.normaliseLayers(sourceBottle.layers)
      targetBottle.layers = this.normaliseLayers(targetBottle.layers)

      return { success: true }
    },
    getTopLayer(bottle) {
      return bottle.layers.length ? bottle.layers[bottle.layers.length - 1] : null
    },
    getBottleFill(bottle) {
      return bottle.layers.reduce((sum, layer) => sum + layer.amount, 0)
    },
    normaliseLayers(layers) {
      return layers
        .reduce((normalisedLayers, layer) => {
          const previousLayer = normalisedLayers[normalisedLayers.length - 1]

          if (previousLayer && previousLayer.color === layer.color) {
            previousLayer.amount += layer.amount
            return normalisedLayers
          }

          normalisedLayers.push({
            color: layer.color,
            amount: layer.amount,
          })

          return normalisedLayers
        }, [])
    },
    checkWin(bottles = this.bottles) {
      const nonEmptyBottles = bottles.filter((bottle) => bottle.layers.length)

      const allBottlesHaveOneColor = nonEmptyBottles.every((bottle) => {
        const firstColor = this.getTopLayer(bottle).color
        return bottle.layers.every((layer) => layer.color === firstColor)
      })

      if (!allBottlesHaveOneColor) {
        return false
      }

      const bottleColors = nonEmptyBottles.map((bottle) => this.getTopLayer(bottle).color)

      return new Set(bottleColors).size === bottleColors.length
    }
  }
}
</script>

<style scoped lang="scss">
.game-page {
  min-width: 900px;

  &__win {
    margin-bottom: 20px;
    color: rgb(0, 170, 42);
    font-weight: 700;
  }
  &__panel {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
    margin-bottom: 16px;
  }

  &__button {
    color: white;
    border-radius: 8px;
    padding: 10px 16px;
    cursor: pointer;
    font-size: 16px;
    border: 2px solid black;

    &--new-game {
      background: black;
    }

    &--hard {
      background: rgb(150, 0, 0);
    }

    &--normal {
      background: rgb(0, 150, 0);
    }

    &--leaderboard {
      background: rgb(0, 100, 150);
    }
  }

  &__timer {
    font-size: 18px;
    color: rgb(66, 66, 66);
  }

  &__bottles-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 24px;
  }
}
</style>
