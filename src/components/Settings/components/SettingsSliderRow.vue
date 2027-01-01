<script setup lang="ts">
import Slider from '~/components/Slider.vue'

import SettingsItem from './SettingsItem.vue'

defineProps<{
  title: string
  desc?: string
  min?: number
  max?: number
  unit: string
  editable?: boolean
}>()

const value = defineModel<number>({ required: true })
</script>

<template>
  <!-- 标题居左、滑杆居右，保持设置行「左标题右控件」的对齐规则。 -->
  <SettingsItem :title="title" :desc="desc" right-width="auto">
    <div class="slider-control">
      <Slider
        v-model="value"
        :min="min"
        :max="max"
        :label="value + unit"
        :aria-label="title"
        :editable="editable"
        :unit="unit"
      />
    </div>
  </SettingsItem>
</template>

<style scoped lang="scss">
.slider-control {
  width: 220px;
}
</style>
