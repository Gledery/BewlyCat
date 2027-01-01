<script lang="ts" setup>
import { settings } from '~/logic'

import ChangeWallpaper from '../components/ChangeWallpaper.vue'

const showWallpaperGroup = computed(() => {
  return !settings.value.useOriginalBilibiliHomepage || settings.value.videoPageGlassStyle
})
</script>

<template>
  <div>
    <ChangeWallpaper v-if="showWallpaperGroup" type="global" />
  </div>
</template>
