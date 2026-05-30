<template>
  <div class="timer-circle">
    <div class="timer-circle__inner">
      <img class="timer-circle__image" :src="`/src/assets/images/${currentMode}.png`" alt="image" />

      <svg class="timer-circle__progress" viewBox="0 0 120 120">
        <circle
          cx="60"
          cy="60"
          :r="RADIUS"
          :style="{
            strokeDasharray: circumference,
            strokeDashoffset: dashOffset,
          }"
        />
      </svg>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  currentMode: {
    type: String,
    default: 'focus'
  },
  timeLeft: {
    type: Number,
    required: true,
  },
  duration: {
    type: Number,
    required: true,
  },
})

const RADIUS = 54
const circumference = 2 * Math.PI * RADIUS

const dashOffset = computed(() => {
  const progress = (props.duration - props.timeLeft) / props.duration

  return String(Math.round(circumference * (1 - progress)))
})
</script>

<style scoped lang="scss">
.timer-circle {
  position: relative;

  width: 32.5rem;
  height: 32.5rem;

  display: flex;
  align-items: center;
  justify-content: center;

  border-radius: 50%;
  border: 0.3rem solid $taupe-transparent-light;

  background: $taupe-transparent-medium;

  &__inner {
    position: relative;

    width: 27.8rem;
    height: 27.8rem;

    display: flex;
    align-items: center;
    justify-content: center;

    border-radius: 50%;
    border: 0.6rem solid $light-brown;

    background: $dark-taupe;
  }

  &__image {
    width: 26rem;
    height: 26rem;

    border-radius: 50%;

    object-fit: cover;
  }

  &__progress {
    position: absolute;

    width: 33.3rem;
    height: 33.3rem;

    transform: rotate(-90deg);

    pointer-events: none;

    circle {
      fill: none;
      stroke-width: 2;
      stroke: $medium-taupe;
      stroke-linecap: round;

      transition: all 300ms ease;
    }
  }
}
</style>