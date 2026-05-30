<template>
  <div class="timer">
    <div class="timer-sticker">
      <img class="timer-sticker__image" src="/src/assets/images/sticker.png" alt="image" />
    </div>

    <div class="timer-body">

      <timer-circle
        :current-mode="mode"
        :time-left="timeLeft"
        :duration="DURATION[mode]"
      />

      <div class="timer-text" v-text="formattedTime"/>

      <timer-controls
        :is-running="isRunning"
        @start="start"
        @pause="pause"
        @reset="reset"
      />

      <div class="timer-body__divider">
        <div class="timer-bear">
          <img class="timer-bear__image" src="/src/assets/images/bear.png" alt="image" />
        </div>
      </div>

      <timer-modes
        :current-mode="mode"
        @set-mode="setMode"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'
import timerCircle from './timer-circle.vue'
import timerControls from './timer-controls.vue'
import timerModes from './timer-modes.vue'

const DURATION = {
  focus: 25 * 60,
  break: 5 * 60
}

const mode = ref('focus')

const timeLeft = ref(DURATION[mode.value])

const isRunning = ref(false)

const timerId = ref(null)

const formattedTime = computed(() => {
  const m = Math.floor(timeLeft.value / 60)

  const s = timeLeft.value % 60

  return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
})

const start = () => {
  if (isRunning.value) return

  isRunning.value = true

  timerId.value = setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--
    } else {
      reset()
    }
  }, 1000)
}

const pause = () => {
  isRunning.value = false

  clearInterval(timerId.value)
}

const reset = () => {
  isRunning.value = false

  clearInterval(timerId.value)
  timeLeft.value = DURATION[mode.value]
}

const setMode = (value) => {
  mode.value = value
  reset()
}

onUnmounted(() => {
  clearInterval(timerId.value)
})
</script>

<style lang="scss" scoped>
.timer {
  position: relative;

  z-index: 0;

  width: 50rem;

  display: flex;
  align-items: center;
  flex-direction: column;
  justify-content: space-between;

  padding: 3.5rem 0;

  overflow: hidden;

  border-radius: 3rem;
  border:
      0.4rem solid $brown-transparent-light;
  outline: 0.4rem solid $brown-transparent-dark;

  background: url("../assets/images/timer-background.png") center center no-repeat;
  background-size: cover;

  &-sticker {
    position: absolute;
    top: 1.5rem;
    right: 1.5rem;

    width: 10rem;
    height: 9.3rem;

    &__image {
      width: 100%;
      object-fit: contain;
    }
  }

  &-body {
    width: 100%;

    display: flex;
    flex-direction: column;
    align-items: center;

    padding: 0 4rem;

    &__divider {
      width: 100%;

      display: flex;
      align-items: center;
      justify-content: center;

      margin-top: 3.5rem;

      border-bottom: 0.2rem dashed $light-taupe;
    }
  }

  &-text {
    position: relative;

    min-width: 25rem;

    margin-top: 1.5rem;

    color: $text-dark-brown;

    font-family: "Inter", sans-serif;

    text-align: center;

    font-size: 6rem;
    font-weight: 700;
    letter-spacing: 0.6rem;
    line-height: 1;

    &::before,
    &::after {
      position: absolute;
      top: 0;
      bottom: 0;

      margin-top: auto;
      margin-bottom: auto;

      width: 3rem;
      height: 2.8rem;

      background: url("../assets/images/star.png") center center no-repeat;
      background-size: contain;

      content: '';
    }

    &::before {
      right: -3rem;
    }

    &::after {
      left: -3rem;
      transform: scale(-1, 1);
    }
  }

  &-bear {
    position: absolute;

    width: 5rem;
    height: 4rem;

    &__image {
      width: 100%;
      object-fit: contain;
    }
  }
}
</style>