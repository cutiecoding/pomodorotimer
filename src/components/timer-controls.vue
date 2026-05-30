<template>
  <div class="timer-controls">
    <button
        class="timer-controls__control start"
        @click="$emit('start')"
        :disabled="isRunning"
    />
    <button
        class="timer-controls__control pause"
        @click="$emit('pause')"
        :disabled="!isRunning"
    />
    <button
        class="timer-controls__control reset"
        @click="$emit('reset')"
    />
  </div>
</template>

<script setup>
defineProps({
  isRunning: {
    type: Boolean,
    required: true
  }
})

defineEmits(['start', 'pause', 'reset'])
</script>

<style scoped lang="scss">
.timer-controls {
  display: flex;
  column-gap: 1.5rem;
  margin-top: 2.5rem;

  &__control {
  width: 12.8rem;
  height: 6rem;

  border: none;
  cursor: pointer;

  transition: all 300ms ease;

  &.start {
    background: url("../assets/images/start.png") center center no-repeat;
    background-size: contain;
  }

  &.pause {
    background: url("../assets/images/pause.png") center center no-repeat;
    background-size: contain;
  }

  &.reset {
    background: url("../assets/images/reset.png") center center no-repeat;
    background-size: contain;
  }

  &:hover {
    transform: translateY(-0.1rem);
  }

  &:disabled {
    opacity: 0.6;
  }
}
}
</style>