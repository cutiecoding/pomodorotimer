<template>
  <div class="wrapper">
    <div class="wrapper-container">
      <div class="wrapper-lamp">
        <img class="wrapper-lamp__image" src="/src/assets/images/lamp.png" alt="image" />
      </div>

      <slot />
    </div>
  </div>
</template>

<style scoped lang="scss">
.wrapper {
  overflow: hidden;

  min-height: 100vh;
  height: 100vh;

  display: flex;
  justify-content: center;
  align-items: center;

  padding: 0 4rem;

  background: url("../assets/images/page-background.png") center center no-repeat;
  background-size: cover;

  &-container {
    position: relative;

    display: flex;
    align-items: center;
    justify-content: center;

    height: 100%;
  }

  &-lamp {
    position: absolute;
    top: 0;
    left: -4rem;

    z-index: 1;

    width: 16rem;
    height: 27.4rem;

    &__image {
      width: 100%;
      object-fit: contain;
    }
  }
}
</style>