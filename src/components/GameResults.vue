<template>
    <div class="az-results">
        <div class="az-results__reason">
            {{ reasonText }}
        </div>

        <div class="az-results__code">
            <div
                v-for="(color, i) in secret"
                :key="i"
                class="az-results__code-dot"
                :style="{ backgroundColor: color }"
            />
        </div>

        <button
            class="az-results__button"
            :class="buttonClass"
            @click="emit('restart')"
        >
            {{ buttonText }}
        </button>
    </div>
</template>

<script lang="ts" setup>
import { computed } from 'vue'

const props = defineProps<{
    secret: string[]
    reason: 'win' | 'timeout' | 'tries'
}>()

const emit = defineEmits<{
    (e: 'restart'): void
}>()

const isWin = computed((): boolean => props.reason === 'win')

const reasonText = computed((): string => {
    if (props.reason === 'win') {
        return 'You cracked the code!'
    }

    if (props.reason === 'timeout') {
        return 'Time is over!'
    }

    return 'No tries left!'
})

const buttonText = computed((): string => {
    return isWin.value ? 'Next level' : 'Reset'
})

const buttonClass = computed((): string => {
    return isWin.value
        ? 'az-results__button--mint'
        : 'az-results__button--rose'
})
</script>

<style lang="scss" scoped>
.az-results {
    padding: 16px 12px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 16px;
    background: $color-milk-100;

    &__reason {
        font-size: 18px;
        font-weight: 500;
        color: $color-grey-400;
        text-align: center;
    }

    &__code {
        display: flex;
        gap: 12px;

        &-dot {
            width: 36px;
            height: 36px;
            border-radius: 50%;
        }
    }

    &__button {
        width: 304px;
        padding: 16px;
        border-radius: 12px;
        font-size: 18px;
        font-weight: 500;
        line-height: 1em;
        text-transform: uppercase;
        transition: 0.5s;

        &--mint {
            background: $color-mint-300;

            &:hover {
                background: $color-mint-400;
            }
        }

        &--rose {
            background: $color-rose-200;

            &:hover {
                background: $color-rose-300;
            }
        }
    }
}
</style>