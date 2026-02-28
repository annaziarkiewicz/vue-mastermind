<template>
    <section class="az-game">
        <GameDashboard
            :current="currentRow + 1"
            :max="maxTries"
            :level="level"
            :paused="paused"
            :timeLeft="timeLeft"
        />

        <GameBoard
            :guesses="guesses"
            :results="results"
            :activeRow="currentRow"
            :paused="paused"
            :gameOver="gameOver"
            @remove="removeColor"
        >
            <GameControls
                v-if="!gameOver"
                :colors="colors"
                :paused="paused"
                @pick="addColor"
            />

            <GameResults
                v-else
                :secret="secret"
                :reason="endReason"
                @restart="restartGame"
            />
        </GameBoard>

        <GameScreen
            v-if="showScreen"
            :isGameOver="gameOver"
            :secret="secret"
            @start="startGame"
            @restart="restartGame"
        />
    </section>
</template>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import GameDashboard from '@/components/GameDashboard.vue'
import GameBoard from '@/components/GameBoard.vue'
import GameControls from '@/components/GameControls.vue'
import GameResults from '@/components/GameResults.vue'
import GameScreen from '@/components/GameScreen.vue'

const colors = [
    '#9AE0DE',
    '#E08DA6',
    '#587993',
    '#F4D1B6',
    '#FED770',
    '#ec8374',
    '#C875BA',
    '#62D6C6'
]

const codeLength = 6
const levelTime = 180

const secret = ref<string[]>([])
const guesses = ref<string[][]>([])
const results = ref<string[][]>([])
const currentRow = ref(0)

const gameOver = ref(false)
const paused = ref(false)
const win = ref(false)
const checking = ref(false)
const showScreen = ref(true)

const level = ref(1)
const timeLeft = ref(levelTime)
const endReason = ref<'win' | 'timeout' | 'tries'>('tries')

let timer: number | null = null

const maxTries = computed((): number => {
    if (level.value === 1) return 20
    if (level.value === 2) return 18
    if (level.value === 3) return 16
    if (level.value === 4) return 14
    return 12
})

const generateSecret = (): void => {
    secret.value = Array.from({ length: codeLength }, () =>
        colors[Math.floor(Math.random() * colors.length)]
    )
}

const stopTimer = (): void => {
    if (!timer) return
    clearInterval(timer)
    timer = null
}

const startTimer = (): void => {
    stopTimer()
    timer = window.setInterval(() => {
        if (paused.value) return

        timeLeft.value--

        if (timeLeft.value <= 0) {
            gameOver.value = true
            endReason.value = 'timeout'
            stopTimer()
        }
    }, 1000)
}

const restartGame = (): void => {
    level.value = endReason.value === 'win' ? level.value + 1 : 1

    guesses.value = Array.from({ length: maxTries.value }, () =>
        Array.from({ length: codeLength }, () => '')
    )

    results.value = Array.from({ length: maxTries.value }, () => [])

    currentRow.value = 0
    gameOver.value = false
    paused.value = false
    win.value = false
    checking.value = false
    endReason.value = 'tries'
    timeLeft.value = levelTime

    generateSecret()
    startTimer()
}

const startGame = (): void => {
    showScreen.value = false
    restartGame()
}

const togglePause = (): void => {
    if (gameOver.value || showScreen.value) return
    paused.value = !paused.value
}

const onKeyDown = (e: KeyboardEvent): void => {
    if (e.code !== 'Space') return
    e.preventDefault()
    togglePause()
}

const addColor = (color: string): void => {
    if (gameOver.value || paused.value || checking.value) return

    const row = guesses.value[currentRow.value]
    const index = row.findIndex(v => v === '')
    if (index === -1) return

    row[index] = color

    if (!row.every(v => v !== '')) return

    checking.value = true
    setTimeout(() => {
        submitGuess()
        checking.value = false
    }, 500)
}

const removeColor = (slotIndex: number): void => {
    if (paused.value || gameOver.value || checking.value) return

    const row = guesses.value[currentRow.value]
    const filled = row.filter(v => v !== '').length

    if (filled === codeLength) return
    if (slotIndex >= filled) return

    row.splice(slotIndex, 1)
    row.push('')
}

const submitGuess = (): void => {
    const guess = guesses.value[currentRow.value]
    if (guess.some(v => v === '')) return

    const secretCopy = [...secret.value]
    const guessCopy = [...guess]
    const rowResult: string[] = []

    guessCopy.forEach((color, index) => {
        if (color === secretCopy[index]) {
            rowResult.push('black')
            secretCopy[index] = ''
            guessCopy[index] = ''
        }
    })

    guessCopy.forEach(color => {
        const index = secretCopy.indexOf(color)
        if (!color || index === -1) return
        rowResult.push('white')
        secretCopy[index] = ''
    })

    results.value[currentRow.value] = rowResult

    if (rowResult.filter(v => v === 'black').length === codeLength) {
        win.value = true
        gameOver.value = true
        endReason.value = 'win'
        stopTimer()
        return
    }

    if (currentRow.value === maxTries.value - 1) {
        gameOver.value = true
        endReason.value = 'tries'
        stopTimer()
        return
    }

    currentRow.value++
}

onMounted(() => {
    window.addEventListener('keydown', onKeyDown)
})

onUnmounted(() => {
    window.removeEventListener('keydown', onKeyDown)
    stopTimer()
})
</script>

<style lang="scss" scoped>
.az-game {
    position: relative;
}
</style>