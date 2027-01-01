<script lang="ts" setup>
import { useI18n } from 'vue-i18n'

import Select from '~/components/Select.vue'
import { settings } from '~/logic'

import SettingsItem from '../components/SettingsItem.vue'

// 跟随全局 / 浅色 / 深色三选一，底层仍读写 videoPageFollowGlobalTheme 与 videoPageTheme。
type VideoPageThemeMode = 'follow' | 'light' | 'dark'

const { t } = useI18n()

const videoPageThemeModeOptions = computed(() => [
  { value: 'follow' as const, label: t('settings.video_page_theme_follow_global') },
  { value: 'light' as const, label: t('settings.theme_opt.light') },
  { value: 'dark' as const, label: t('settings.theme_opt.dark') },
])

const videoPageThemeMode = computed<VideoPageThemeMode>({
  get: () => (settings.value.videoPageFollowGlobalTheme ? 'follow' : settings.value.videoPageTheme),
  set: (mode) => {
    if (mode === 'follow') {
      settings.value.videoPageFollowGlobalTheme = true
      return
    }
    settings.value.videoPageFollowGlobalTheme = false
    settings.value.videoPageTheme = mode
  },
})
</script>

<template>
  <SettingsItem
    :title="$t('settings.video_page_theme')"
    :desc="$t('settings.video_page_theme_desc')"
    right-width="auto"
  >
    <Select
      v-model="videoPageThemeMode"
      :options="videoPageThemeModeOptions"
      w="160px"
      :aria-label="$t('settings.video_page_theme')"
    />
  </SettingsItem>
</template>
