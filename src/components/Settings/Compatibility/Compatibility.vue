<script lang="ts" setup>
import { settings } from '~/logic'

import SettingsItemGroup from '../components/SettingsItemGroup.vue'
import SettingsSwitch from '../components/SettingsSwitch.vue'
</script>

<template>
  <div>
    <SettingsItemGroup :title="$t('settings.group_ad_blocking')">
      <SettingsSwitch :title="$t('settings.block_ads')" v-model="settings.blockAds" />
      <SettingsSwitch
        :title="$t('settings.block_top_search_page_ads')"
        :desc="$t('settings.block_top_search_page_ads_desc')"
        v-model="settings.blockTopSearchPageAds"
      />
      <SettingsSwitch
        :title="$t('settings.clean_url_argument')"
        v-model="settings.cleanUrlArgument"
      />
    </SettingsItemGroup>

    <SettingsItemGroup :title="$t('settings.group_clean_share_link')">
      <SettingsSwitch
        :title="$t('settings.enable_clean_share_link')"
        :desc="$t('settings.enable_clean_share_link_desc')"
        v-model="settings.enableCleanShareLink"
      />
      <SettingsSwitch
        v-if="settings.enableCleanShareLink"
        :title="$t('settings.clean_share_link_include_title')"
        :desc="$t('settings.clean_share_link_include_title_desc')"
        v-model="settings.cleanShareLinkIncludeTitle"
      />
      <SettingsSwitch
        v-if="settings.enableCleanShareLink"
        :title="$t('settings.clean_share_link_remove_tracking_params')"
        :desc="$t('settings.clean_share_link_remove_tracking_params_desc')"
        v-model="settings.cleanShareLinkRemoveTrackingParams"
      />
    </SettingsItemGroup>
  </div>
</template>
