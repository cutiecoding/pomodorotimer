<template>
  <div class="timer-modes">
    <div
        class="timer-modes__item focus"
        :class="{ active: currentMode === 'focus' }"
        @click="$emit('set-mode', 'focus')"
    >
      <p class="timer-modes__item-time">
        <span>25</span><br />minutes
      </p>

      <p class="timer-modes__item-label">focus time</p>
    </div>

    <div
        class="timer-modes__item break"
        :class="{ active: currentMode === 'break' }"
        @click="$emit('set-mode', 'break')"
    >
      <p class="timer-modes__item-time">
        <span>5</span><br />minutes
      </p>

      <p class="timer-modes__item-label">short break</p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  currentMode: {
    type: String,
    default: 'focus'
  }
})

defineEmits(['set-mode'])
</script>

<style lang="scss" scoped>
.timer-modes {
  width: 100%;
  display: flex;
  justify-content: space-between;
  margin-top: 4rem;

  &__item {
    position: relative;

    width: 19rem;
    height: 21.6rem;

    display: flex;
    align-items: center;
    flex-direction: column;
    justify-content: end;
    row-gap: 1rem;

    padding: 0 0 3rem;

    text-align: center;

    font-family: "Inter", sans-serif;

    cursor: pointer;
    transition: all 300ms ease;

    filter: drop-shadow(1rem 1rem 0.7rem $shadow-taupe);

    &.focus {
      background: url("../assets/images/focus-background.png") center center no-repeat;
      background-size: contain;

      &::before {
        position: absolute;
        top: 2rem;
        right: 0;
        left: 0;

        margin-right: auto;
        margin-left: auto;

        width: 4rem;
        height: 4rem;

        background: url("../assets/images/clock.png") center center no-repeat;
        background-size: contain;

        content: '';
      }

      .timer-modes__item-time {
        color: $medium-light-brown;
      }

      .timer-modes__item-label {
        background: url("../assets/images/focus-background.png") center center no-repeat;
        background-size: cover;

        border-color: $darkest-brown;

        color: $medium-brown;
      }
    }

    &.break {
      background: url("../assets/images/break-background.png") center center no-repeat;
      background-size: contain;

      &::before {
        position: absolute;
        top: 2.5rem;
        right: 0;
        left: 0;

        margin-right: auto;
        margin-left: auto;

        width: 4rem;
        height: 3.8rem;

        background: url("../assets/images/cup.png") center center no-repeat;
        background-size: contain;

        content: '';
      }

      .timer-modes__item-time {
        color: $text-dark-brown;
      }

      .timer-modes__item-label {
        background: url("../assets/images/break-background.png") center center no-repeat;
        background-size: cover;

        border-color: $dark-medium-brown;

        color: $dark-brown;
      }
    }

    &:hover {
      transform: translateY(-0.1rem);
    }

    &-time {
      font-size: 2.5rem;
      line-height: 1;

      opacity: 0.9;

      span {
        font-size: 5rem;
      }
    }

    &-label {
      display: flex;
      align-items: center;
      justify-content: center;

      width: 15rem;
      height: 3.6rem;

      border-radius: 3rem;
      border-style: solid;
      border-width: 0.2rem;

      font-size: 1.6rem;

      opacity: 0.9;
    }
  }
}
</style>