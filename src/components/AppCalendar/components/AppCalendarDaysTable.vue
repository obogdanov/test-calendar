<script setup lang="ts">
import { computed, defineEmits, defineProps, ref } from 'vue'

const emit = defineEmits<{
    selectDay: [value: number]
}>()

const props = defineProps<{
    daysArr: Array<number>;
}>()

const daysInWeek = ["Mon", "Tue", "Wed", "Thurs", "Fri", "Sat", "Sun"]

const weeksArr = computed(() => {
    const weeksArr = []
    const days = props.daysArr
    for (let i = 0; i < days.length; i += 7) {
        const week = days.slice(i, i + 7);
        weeksArr.push(week)
    }
    return weeksArr
})

const selectedDay = ref()

const onDayClick = (day: number) => {
    selectedDay.value = day
    emit('selectDay', day)
}

</script>

<template>
    <div class="calendar-days">
        <div class="calendar-days__days-of-week day-name">
            <slot name="days"/>
        </div>
        <div class="calendar-days__week">
            <div
                v-for="(week, idx) in weeksArr"
                :key="idx"
                class="week"
            >
                <div
                    v-for="(day, idx) in week"
                    class="day"
                    :class="{empty: day === 0, selected: selectedDay === day}"
                    :key="idx"
                    :style="`grid-area: ${daysInWeek[idx]}`"
                    @click="onDayClick(day)"
                >
                    {{ day ? day : '' }}
                </div>
            </div>
        </div>
    </div>
</template>

<style lang="scss" scoped>
.calendar-days {
    &__week {
        .week {
            display: grid;
            grid-template-areas: "Mon Tue Wed Thurs Fri Sat Sun";
            grid-template-columns: repeat(7, 40px);
        }
        .day {
            display: flex;
            justify-content: center;
            padding: 5px;
            box-sizing: border-box;
            cursor: pointer;
            transition: background-color ease .3s;

            &:hover {
                background-color: rgba(blue, 0.1);
                transition: background-color ease .3s;
            }

            &.empty {
                pointer-events: none;
            }

            &.selected {
                box-shadow: inset 0px 0px 2px blue;
                background-color: rgba(blue, 0.4);
                
            }
        }
    }
}
</style>