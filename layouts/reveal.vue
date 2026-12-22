<script setup>
// Port of a reveal.js <section>: optional background image/GIF (with opacity, size, repeat) behind centred content
defineProps({ background: String, backgroundOpacity: [String, Number], backgroundSize: String, backgroundRepeat: String })
</script>

<template>
  <div class="slidev-layout reveal">
    <div v-if="background" class="r-bg" :style="{ backgroundImage: `url(${background})`, opacity: backgroundOpacity ?? 1, backgroundSize: backgroundSize ?? 'cover', backgroundRepeat: backgroundRepeat ?? 'no-repeat' }" />
    <div class="r-content"><slot /></div>
  </div>
</template>
