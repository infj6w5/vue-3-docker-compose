<template>
  <div class="leaderboard-panel">
    <h2 class="leaderboard-panel__title">Топ-10 рекордов</h2>

    <div class="leaderboard-panel__tabs">
      <button
        :class="[
          'leaderboard-panel__tab',
          mode === 'normal' ? 'leaderboard-panel__tab--active' : ''
        ]"
        @click="() => $emit('change-mode', 'normal')"
      >
        Нормальный режим
      </button>
      <button
        :class="[
          'leaderboard-panel__tab',
          mode === 'hard' ? 'leaderboard-panel__tab--active' : ''
        ]"
        @click="() => $emit('change-mode', 'hard')"
      >
        Сложный режим
      </button>
    </div>

    <div class="leaderboard-panel__list">
      <div v-if="leaderboard.length === 0" class="leaderboard-panel__empty">
        Пока нет рекордов
      </div>
      <div
        v-for="(record, index) in leaderboard"
        :key="index"
        class="leaderboard-panel__item"
      >
        <span class="leaderboard-panel__rank">{{ index + 1 }}</span>
        <span class="leaderboard-panel__time">{{ formatTime(record.time) }}</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LeaderboardPanel',
  props: {
    leaderboard: {
      type: Array,
      required: true,
    },
    mode: {
      type: String,
      required: true,
    },
  },
  emits: ['close', 'change-mode'],
  methods: {
    formatTime(seconds) {
      const mins = Math.floor(seconds / 60)
      const secs = seconds % 60
      return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
    },
  },
}
</script>

<style scoped lang="scss">
.leaderboard-panel {
  background: rgb(245, 245, 245);
  border: 2px solid rgb(200, 200, 200);
  border-radius: 8px;
  margin-bottom: 20px;
  margin-top: 20px;
  max-width: 500px;

  &__title {
    margin-top: 0;
    margin-bottom: 16px;
    color: rgb(50, 50, 50);
  }

  &__tabs {
    display: flex;
    gap: 8px;
    margin-bottom: 16px;
  }

  &__tab {
    padding: 8px 16px;
    border: 2px solid rgb(100, 100, 100);
    border-radius: 8px;
    background: white;
    cursor: pointer;
    font-size: 14px;

    &--active {
      background: rgb(0, 100, 150);
      color: white;
      border-color: rgb(0, 100, 150);
    }
  }

  &__list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  &__item {
    display: flex;
    justify-content: space-between;
    padding: 10px 14px;
    background: white;
    border: 1px solid rgb(200, 200, 200);
    border-radius: 6px;
    font-size: 14px;
  }

  &__rank {
    font-weight: 700;
    color: rgb(100, 100, 100);
    min-width: 30px;
  }

  &__time {
    font-weight: 600;
    color: rgb(0, 100, 150);
  }

  &__empty {
    text-align: center;
    color: rgb(150, 150, 150);
    padding: 20px;
  }

  &__button {
    margin-top: 16px;
    padding: 10px 16px;
    border-radius: 8px;
    cursor: pointer;
    color: white;
    border: 2px solid black;
    font-size: 14px;
  }
}
</style>