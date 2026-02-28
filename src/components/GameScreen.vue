<template>
    <div class="az-game-screen">
        <div class="az-game-screen__box">
            <div class="az-game-screen__heading">
                Vue.js Mastermind
            </div>

            <div class="az-game-screen__subtitle">
                This is a classic code-breaking game where you try to uncover a secret color combination.
                Each guess gives you feedback that helps narrow down the solution.
            </div>

            <div class="az-game-screen__action">
                <button
                    class="az-game-screen__button"
                    @click="emit('start')"
                >
                    Start game
                </button>
            </div>
        </div>
    </div>
</template>

<script lang="ts" setup>
const emit = defineEmits<{
    (e: 'start'): void
}>()
</script>

<style lang="scss" scoped>
.az-game-screen {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;

    &__box {
        position: relative;
        width: 100%;
        height: 100%;
        padding: 0 48px;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        gap: 16px;
        background: $color-milk-200;

        &:before,
        &:after {
            content: '';
            position: absolute;
            pointer-events: none;
            background-repeat: no-repeat;
            background-size: contain;

            @media (max-width: 400px) {
                display: none;
            }
        }

        &:before {
            bottom: 0;
            left: -74px;
            width: 148px;
            height: 366px;
            background-image: url('@/assets/rose.png');
        }

        &:after {
            top: 0;
            right: -74px;
            width: 148px;
            height: 366px;
            background-image: url('@/assets/mint.png');
        }
    }

    &__heading {
        font-size: 32px;
        font-weight: 700;
        line-height: 1;
        color: $color-milk-500;
        text-align: center;
    }

    &__subtitle {
        padding: 0 12px;
        font-size: 13px;
        font-weight: 200;
        line-height: 1.25rem;
        color: $color-grey-400;
        text-align: center;
    }

    &__action {
        width: 100%;
        display: flex;
        flex-direction: column;
    }

    &__button {
        width: 100%;
        padding: 16px;
        background: $color-mint-300;
        border-radius: 12px;
        font-size: 18px;
        font-weight: 500;
        line-height: 1em;
        text-transform: uppercase;
        transition: 0.5s;

        &:hover {
            background: $color-mint-400;
        }
    }
}
</style>