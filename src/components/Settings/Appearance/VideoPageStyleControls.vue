<script lang="ts" setup>
import { useI18n } from 'vue-i18n'

import Select from '~/components/Select.vue'
import { settings } from '~/logic'
import type { VideoPageSurfaceStyle } from '~/logic/storage'

import SettingsItem from '../components/SettingsItem.vue'
import SettingsSwitch from '../components/SettingsSwitch.vue'

const props = withDefaults(
  defineProps<{
    supportsGlass?: boolean
  }>(),
  {
    supportsGlass: true,
  },
)

const { t } = useI18n()

const videoPageSurfaceStyleOptions = computed<
  Array<{ value: VideoPageSurfaceStyle; label: string }>
>(() => [
  { value: 'seamless', label: t('settings.video_page_surface_style_opt.seamless') },
  { value: 'card', label: t('settings.video_page_surface_style_opt.card') },
])
</script>

<template>
  <template v-if="props.supportsGlass">
    <SettingsSwitch
      :title="$t('settings.video_page_glass_style')"
      v-model="settings.videoPageGlassStyle"
      :desc="$t('settings.video_page_glass_style_desc')"
      performance-impact
    />
    <SettingsSwitch
      v-if="settings.videoPageGlassStyle"
      :title="$t('settings.video_page_glass_style_overlay')"
      :desc="$t('settings.video_page_glass_style_overlay_desc')"
      v-model="settings.videoPageGlassStyleOverlay"
    />
    <SettingsItem
      v-if="
        settings.videoPageGlassStyle ||
        (settings.ambilightEnabled && settings.ambilightScope !== 'letterbox')
      "
      :title="$t('settings.video_page_surface_style')"
      :desc="$t('settings.video_page_surface_style_desc')"
      right-width="auto"
    >
      <Select
        v-model="settings.videoPageSurfaceStyle"
        :options="videoPageSurfaceStyleOptions"
        w="160px"
      />
    </SettingsItem>
  </template>
  <SettingsSwitch
    :title="$t('settings.rounded_video_player')"
    :desc="$t('settings.rounded_video_player_desc')"
    v-model="settings.roundedVideoPlayer"
  />
</template>
