<script setup>
import timer from './components/timer.vue'
import wrapper from './components/wrapper.vue'
</script>

<template>
  <wrapper>
    <timer />
  </wrapper>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

@media (max-width: 767px) {
  html {
    font-size: calc(6px + 4 * (100vw - 375px) / 768);
  }
}

@media (min-width: 768px) {
  html {
    font-size: 10px;
  }
}
</style>
