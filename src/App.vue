<script setup lang="ts">
const iconButtons = {
  left: ['characters', 'notice', 'reward', 'task'] as const,
  right: ['setting-default', 'setting-music', 'mail', 'boss-illustration'] as const,
  bottomIcons: ['prepare4battle', 'battle-points', 'bag'] as const,
}

// 'beginning'

// 底部按钮：前两个是长条形，后四个是圆形
const bottomButtonNames = [
  'ip-bar',
  'travel',
  'prepare4battle',
  'battle-points',
  'bag',
  'beginning',
] as const

const circularSet = new Set(['prepare4battle', 'battle-points', 'bag', 'beginning'])
const isCircular = (name: string) => circularSet.has(name)

const statusBarNames = ['coin-bar', 'jewel-bar', 'boss-bar'] as const
// const bottomBarNames = ['ip-bar', 'travel'] as const

const getImageSrc = (name: string) => {
  return `/image/ui/${name}.png`
}

const handleClick = (name: string) => {
  console.log(`${name} button clicked`)
}
</script>

<template>
  <div id="app">
    <div class="background"></div>

    <!-- 左上角UI -->
    <div id="left-top-ui-bar" class="sub-ui-box" style="left: 2%; top: 3%">
      <img src="/image/ui/major-profile.png" width="30%" height="30%" alt="Major Profile UI" />
    </div>

    <!-- 左侧图标按钮栏 -->
    <div id="left-ui-bar" class="sub-ui-box-column" style="left: 4%; top: 20%">
      <button
        v-for="name in iconButtons.left"
        :key="name"
        class="image-button circle-button"
        :style="{ backgroundImage: `url(${getImageSrc(name)})` }"
        @click="handleClick(name)"
      ></button>
    </div>

    <!-- 右侧图标按钮栏 -->
    <div id="right-ui-bar" class="sub-ui-box-column" style="right: 4%; top: 20%">
      <button
        v-for="name in iconButtons.right"
        :key="name"
        class="image-button circle-button"
        :style="{ backgroundImage: `url(${getImageSrc(name)})` }"
        @click="handleClick(name)"
      ></button>
    </div>

    <!-- 顶部状态条 -->
    <div id="top-ui-bar" class="sub-ui-box-row" style="right: 4%; top: 5%">
      <div
        v-for="name in statusBarNames"
        :key="name"
        class="status-bar"
        :style="{ backgroundImage: `url(${getImageSrc(name)})` }"
      ></div>
    </div>

    <!-- 底部栏 -->
    <div id="bottom-ui-bar" class="sub-ui-box-row" style="left: 4%; bottom: 10%">
      <button
        v-for="name in bottomButtonNames"
        :key="name"
        class="image-button"
        :class="{ 'circle-button': isCircular(name) }"
        :style="{
          backgroundImage: `url(${getImageSrc(name)})`,
          backgroundSize: isCircular(name) ? 'cover' : 'contain',
        }"
        @click="handleClick(name)"
      />
    </div>
  </div>
</template>

<style scoped>
/* 全局重置 */
html,
body {
  margin: 0;
  padding: 0;
  height: 100%;
  overflow-x: hidden;
}

.background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('/image/bg.png');
  background-size: cover;
  background-position: center;
  z-index: -1;
}

.sub-ui-box-column {
  position: absolute;
  display: flex;
  flex-direction: column;
  gap: 1.5em;
  max-width: 300px;
  align-items: flex-start;
}

.image-button {
  width: clamp(60px, 8vw, 100px);
  height: auto;
  background-color: transparent;
  border: none;
  padding: 0;
  cursor: pointer;
  transition: transform 0.2s ease;
}

.circle-button {
  aspect-ratio: 1 / 1;
  border-radius: 50%;
  overflow: hidden;
  background-size: cover !important;
}

/* 非圆形按钮（长条形） */
.image-button:not(.circle-button) {
  min-height: clamp(24px, 3vh, 40px);
  background-size: contain !important;
  background-repeat: no-repeat;
  background-position: center;
}

.image-button:hover {
  transform: scale(1.05);
}

.image-button:active {
  overflow: hidden;
  background-color: rgba(173, 216, 230, 0.5); /* 淡蓝色半透明 */
  box-shadow: 0 0 0 4px rgba(173, 216, 230, 0.5); /* 圆形扩散效果 */
  transform: scale(0.9);
}

.sub-ui-box-row {
  position: absolute;
  display: flex;
  flex-direction: row;
  gap: 8px;
}

.status-bar {
  height: clamp(50px, 5vh, 70px);
  min-width: clamp(100px, 15vw, 200px);
  background: transparent no-repeat center/contain;
}
</style>
