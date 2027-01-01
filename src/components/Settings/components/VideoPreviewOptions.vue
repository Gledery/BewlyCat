<script setup lang="ts">
import { getVideoPreviewDelay } from '~/constants/videoPreview'

import SettingsSwitch from './SettingsSwitch.vue'

defineProps<{ title: string; desc?: string }>()

const enabled = defineModel<boolean>({ required: true })
const controls = defineModel<boolean>('controls', { required: true })
const delayed = defineModel<boolean>('delayed', { required: true })
const coverOnly = defineModel<boolean>('coverOnly', { required: true })
const swipeSeek = defineModel<boolean>('swipeSeek', { required: true })
// 动态页没有续播选项，需要区分未传入和关闭。
const resume = defineModel<boolean>('resume', { default: undefined })
</script>

<template>
  <SettingsSwitch v-model="enabled" :title="title" :desc="desc">
    <template v-if="enabled" #bottom>
      <div class="preview-options">
        <SettingsSwitch v-model="coverOnly" :title="$t('settings.only_cover_video_preview')" />
        <SettingsSwitch
          v-model="delayed"
          :title="$t('settings.hover_video_card_delayed')"
          :desc="
            $t('settings.hover_video_card_delayed_desc', {
              normal: getVideoPreviewDelay(false) / 1000,
              delayed: getVideoPreviewDelay(true) / 1000,
            })
          "
        />
        <SettingsSwitch
          v-if="resume !== undefined"
          v-model="resume"
          :title="$t('settings.resume_from_video_preview')"
          :desc="$t('settings.resume_from_video_preview_desc')"
        />
        <SettingsSwitch
          v-model="controls"
          :title="$t('settings.enable_video_ctrl_bar_on_video_card')"
        />
        <SettingsSwitch
          v-model="swipeSeek"
          :title="$t('settings.video_preview_swipe_seek')"
          :desc="$t('settings.video_preview_swipe_seek_desc')"
        />
      </div>
    </template>
  </SettingsSwitch>
</template>

<style scoped lang="scss">
.preview-options {
  display: grid;
  gap: var(--bew-space-3);
  padding-top: var(--bew-space-3);
  border-top: 1px solid var(--bew-border-color);
}
</style>
