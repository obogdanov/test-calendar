<template>
  {{ selectedDate }}
  <AppCalendar v-model="selectedDate" :date="date" :lang="lang" output-format="DD-MM-YYYY"/>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

import AppCalendar from '@/components/AppCalendar/AppCalendar.vue'

const date = "2025-4-05";
const lang = "ru";

const selectedDate = ref()
</script>

<style lang="scss">

</style>
