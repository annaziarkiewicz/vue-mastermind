<template>
    <div class="az-controls">
        <button
            v-for="color in colors"
            :key="color"
            class="az-controls__color"
            :disabled="paused"
            :style="{ backgroundColor: color }"
            @click="emit('pick', color)"
        />
    </div>
</template>

<script lang="ts" setup>
defineProps<{
    colors: string[]
    paused: boolean
}>()

const emit = defineEmits<{
    (e: 'pick', color: string): void
}>()
</script>

<style lang="scss" scoped>
.az-controls {
    padding: 12px;
    display: flex;
    justify-content: center;
    gap: 12px;
    background: $color-milk-100;

    &__color {
        width: 36px;
        height: 36px;
        border-radius: 50%;

        &[disabled] {
            cursor: default;
        }
    }
}
</style>