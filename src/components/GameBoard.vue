<template>
    <div class="az-board">
        <div class="az-board__rows">
            <div
                v-for="(row, rowIndex) in guesses"
                :key="rowIndex"
                class="az-board__row"
                :class="{
                    'az-board__row--active': rowIndex === activeRow && !gameOver
                }"
            >
                <div class="az-board__slots">
                    <div
                        v-for="(slot, slotIndex) in row"
                        :key="slotIndex"
                        class="az-board__slot"
                        :class="{
                            'az-board__slot--filled': rowIndex === activeRow && !!slot && !gameOver
                        }"
                        :style="{ backgroundColor: slot }"
                        @click="onRemove(rowIndex, slotIndex)"
                    />
                </div>

                <div class="az-board__result">
                    <span
                        v-for="pinIndex in 6"
                        :key="pinIndex"
                        class="az-board__pin"
                        :class="getPinClass(rowIndex, pinIndex - 1)"
                    />
                </div>
            </div>
        </div>

        <slot />
    </div>
</template>

<script lang="ts" setup>
const props = defineProps<{
    guesses: string[][]
    results: string[][]
    activeRow: number
    gameOver: boolean
}>()

const emit = defineEmits<{
    (e: 'remove', index: number): void
}>()

const onRemove = (rowIndex: number, slotIndex: number): void => {
    if (props.gameOver) return
    if (rowIndex !== props.activeRow) return

    const row = props.guesses[rowIndex]
    const filledCount = row.filter(value => value !== '').length

    if (filledCount === row.length) return
    if (slotIndex >= filledCount) return

    emit('remove', slotIndex)
}

const getPinClass = (rowIndex: number, pinIndex: number): string => {
    const value = props.results[rowIndex]?.[pinIndex]

    if (value === 'black') return 'az-board__pin--black'
    if (value === 'white') return 'az-board__pin--white'

    return ''
}
</script>

<style lang="scss" scoped>
.az-board {
    width: 400px;
    height: 616px;
    display: flex;
    flex-direction: column;
    background: $color-milk-200;

    &__rows {
        position: relative;
        overflow-x: scroll;
        padding: 12px;
        display: flex;
        flex-direction: column;
        flex: 1;
        gap: 9.3px;
    }

    &__row {
        display: flex;
        justify-content: space-between;
        align-items: center;

        &--active {
            .az-board__slot--filled {
                cursor: pointer;

                &:hover:after {
                    content: '✕';
                    position: absolute;
                    inset: 0;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    font-size: 18px;
                    color: $color-grey-400;
                    pointer-events: none;
                }
            }
        }
    }

    &__slots {
        display: flex;
        gap: 12px;
    }

    &__slot {
        position: relative;
        width: 36px;
        height: 36px;
        border-radius: 50%;
        background: #AFAFA840;
    }

    &__result {
        display: grid;
        grid-template-columns: repeat(3, 12px);
        grid-template-rows: repeat(2, 12px);
        gap: 6px;
    }

    &__pin {
        width: 12px;
        height: 12px;
        border-radius: 50%;
        background: #AFAFA840;

        &--black {
            background: $color-grey-500;
        }

        &--white {
            background: $color-milk-100;
        }
    }
}
</style>