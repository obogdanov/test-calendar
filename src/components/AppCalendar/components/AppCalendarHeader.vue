<script setup lang="ts">
import { defineEmits, defineProps } from 'vue'

const emit = defineEmits<{
    (e: 'nextMonth'): void;
    (e: 'prevMonth'): void;
}>()

defineProps<{
    currentMonth: string;
    currentYear: number
}>()

const onPrevClick = () => {
    emit('prevMonth')
}

const onNextClick = () => {
    emit('nextMonth')
}
</script>

<template>
    <div class="calendar-header">
        <div class="calendar-header__nav calendar-header__nav--prev" @click="onPrevClick"></div>
        <div class="calendar-header__current-month">{{ currentMonth }} {{ currentYear }}</div>
        <div class="calendar-header__nav calendar-header__nav--next" @click="onNextClick"></div>
    </div>

</template>

<style lang="scss" scoped>
    .calendar-header {
        display: flex;
        justify-content: space-between;
        align-items: center;

        &__current-month {
            text-transform: capitalize;
        }

        &__nav {
            background-image: url('../../../assets/arrow-right-icon.svg');
            background-position: center;
            background-size: contain;
            background-repeat: no-repeat;
            width: 10px;
            height: 10px;
            cursor: pointer;

            &--prev {
                transform: rotate(180deg);
            }
        }
    }
</style>