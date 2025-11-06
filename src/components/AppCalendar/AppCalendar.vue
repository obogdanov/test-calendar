<script setup lang="ts">
import { computed, defineModel, defineProps, ref, withDefaults } from 'vue'

import dayjs from 'dayjs'

import "dayjs/locale/ru";
import "dayjs/locale/en";

import AppCalendarHeader from './components/AppCalendarHeader.vue'
import AppCalendarDaysTable from './components/AppCalendarDaysTable.vue'

interface Props {
    date?: string;
    lang?: string;
    outputFormat?: string;
}

const props = withDefaults(defineProps<Props>(), {
  date: "",
  lang: "ru",
  outputFormat: "YYYY-MM-DD"
})

const model = defineModel()

const currentLocale = computed(() => {
    return props.lang || 'ru'
})

const initDate = computed(() =>{
    return props.date ? dayjs(props.date, 'YYYY-MM-DD') : dayjs(Date.now());
})

const currentDate = ref(
    dayjs(initDate.value)
)

const currentDayIndex = ref(
    currentDate.value.day()
)

const currentMonthIndex = ref(
    currentDate.value.month()
)

const currentYear = ref(
    currentDate.value.year()
)

const currentMonthName = computed(() => {
    const monthIdx = currentMonthIndex.value
    return dayjs().locale(currentLocale.value).month(monthIdx).format('MMMM')
})

const monthStartDay = computed(() => {
    return dayjs().year(currentYear.value).month(currentMonthIndex.value).startOf('month').day()
})

const daysArr = computed(() => {
    const arr = []
    const monthIdx = currentMonthIndex.value
    const daysInCurrentMonth = dayjs(dayjs().month(monthIdx)).daysInMonth()
    for (let i = 0; i< daysInCurrentMonth; i++) {
        arr.push(i + 1)
    }
    for (let i = 0; i< monthStartDay.value - 1; i++) {
        arr.unshift(0)
    }
    return arr
})


const daysInWeek = ["Mon", "Tue", "Wed", "Thurs", "Fri", "Sat", "Sun"]

const dayName = (day: number) => {
    return dayjs().locale(currentLocale.value).day(day).format('ddd')
}

const onPrevMonth = () => {
    if (currentMonthIndex.value > 0) currentMonthIndex.value--
    else {
        currentMonthIndex.value = 11
        currentYear.value--
    }
    currentDayIndex.value = 0
}

const onNextMonth = () => {
    if (currentMonthIndex.value < 11) currentMonthIndex.value++
    else {
        currentMonthIndex.value = 0
        currentYear.value++
    }
    currentDayIndex.value = 0
}

const onSelectDay = (v: number) => {    
    model.value = dayjs()
        .set('year',currentYear.value)
        .set('month', currentMonthIndex.value)
        .set('date', v)
        .format(props.outputFormat)
}
</script>

<template>
    <div class="calendar">
        <AppCalendarHeader class="calendar__header" :current-month="currentMonthName" :current-year="currentYear" @prev-month="onPrevMonth" @next-month="onNextMonth"/>
        <AppCalendarDaysTable :days-arr="daysArr" @select-day="onSelectDay">
            <template #days>
                <div class="calendar__days">
                    <div
                        class="day"
                        :style="`grid-area: ${day}`"
                        v-for="(day, idx) in daysInWeek"   
                        :key="day" 
                    > {{ dayName(idx + 1) }}
                    </div>
                </div>
            </template>
        </AppCalendarDaysTable>
    </div>
</template>

<style lang="scss" scoped>
.calendar {
    padding: 5px;
    width: max-content;
    height: auto;
    border: 1px solid blue;
    border-radius: 5px;

    &__header {
        margin-bottom: 10px;
    }

    &__days {
        display: grid;
        grid-template-areas: "Mon Tue Wed Thurs Fri Sat Sun";
        grid-template-columns: repeat(7, 40px);
        text-transform: capitalize;
    }

    .day {
        display: flex;
        justify-content: center;
    }
}
</style>