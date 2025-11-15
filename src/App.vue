<template>
  <div class="app-container">
    <!-- Main Screen -->
    <div 
      class="main-screen" 
      :class="{ 'show-history': showHistory }"
      @touchstart="handleTouchStart"
      @touchmove="handleTouchMove"
      @touchend="handleTouchEnd"
    >
      <!-- Display Panel -->
      <div class="display-panel">
        <div class="digit-display">
          <span v-for="(digit, index) in displayDigits" :key="index" class="digit">
            {{ digit }}
          </span>
        </div>
        <div v-if="lastEntry" class="last-entry">
          <div class="last-entry-label">Last page read</div>
          <div class="last-entry-time">{{ formatTime(lastEntry.timestamp) }}</div>
          <div class="last-entry-value">{{ lastEntry.value }}</div>
        </div>
      </div>

      <!-- Keyboard -->
      <div class="keyboard">
        <div class="keyboard-row">
          <button @click="inputDigit(1)" class="key">1</button>
          <button @click="inputDigit(2)" class="key">2</button>
          <button @click="inputDigit(3)" class="key">3</button>
        </div>
        <div class="keyboard-row">
          <button @click="inputDigit(4)" class="key">4</button>
          <button @click="inputDigit(5)" class="key">5</button>
          <button @click="inputDigit(6)" class="key">6</button>
        </div>
        <div class="keyboard-row">
          <button @click="inputDigit(7)" class="key">7</button>
          <button @click="inputDigit(8)" class="key">8</button>
          <button @click="inputDigit(9)" class="key">9</button>
        </div>
        <div class="keyboard-row">
          <button @click="inputDigit(0)" class="key">0</button>
          <button @click="deleteDigit" class="key del">DEL</button>
          <button @click="addDigit" class="key add">+</button>
        </div>
        <div class="keyboard-row">
          <button @click="enterDigit" class="key enter">ENTER</button>
        </div>
      </div>

      <!-- History Button -->
      <button class="history-button" @click="toggleHistory">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M3 12h18M3 6h18M3 18h18"/>
        </svg>
      </button>
    </div>

    <!-- History Screen -->
    <div class="history-screen" :class="{ 'show': showHistory }">
      <div class="history-header">
        <button class="back-button" @click="toggleHistory">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M19 12H5M12 19l-7-7 7-7"/>
          </svg>
        </button>
        <h2>Riwayat Input</h2>
      </div>
      <div class="history-content">
        <div v-if="history.length === 0" class="empty-history">
          Belum ada data
        </div>
        <div v-else class="history-list">
          <div 
            v-for="(entry, index) in history" 
            :key="index" 
            class="history-item"
          >
            <div class="history-info">
              <div class="history-time">{{ formatTime(entry.timestamp) }}</div>
              <div class="history-value">{{ entry.value }}</div>
            </div>
            <button @click="deleteHistoryItem(index)" class="delete-button" title="Hapus">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M3 6h18M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/>
              </svg>
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, computed } from 'vue'

const STORAGE_KEY = 'digit-input-data'
const MAX_ENTRIES = 100

export default {
  name: 'App',
  setup() {
    const currentInput = ref('')
    const showHistory = ref(false)
    const history = ref([])
    const touchStartX = ref(0)
    const touchStartY = ref(0)
    const minSwipeDistance = 50

    const displayDigits = computed(() => {
      const digits = currentInput.value.slice(-3).padStart(3, ' ')
      return digits.split('')
    })

    const lastEntry = computed(() => {
      return history.value.length > 0 ? history.value[0] : null
    })

    const inputDigit = (digit) => {
      currentInput.value += digit.toString()
    }

    const deleteDigit = () => {
      if (currentInput.value.length > 0) {
        currentInput.value = currentInput.value.slice(0, -1)
      }
    }

    const enterDigit = () => {
      // Ambil semua input (bisa 1, 2, atau 3 digit)
      const value = currentInput.value
      
      // Harus ada minimal 1 digit
      if (value.length === 0) {
        return
      }
      
      // Ambil maksimal 3 digit terakhir
      const inputValue = value.slice(-3)
      const numValue = parseInt(inputValue, 10)
      
      // Validasi maksimal 604
      if (numValue > 604) {
        // Batal disimpan jika lebih besar dari 604
        currentInput.value = ''
        return
      }
      
      // Format value menjadi 3 digit dengan leading zero
      const formattedValue = inputValue.padStart(3, '0')
      
      const entry = {
        timestamp: Date.now(),
        value: formattedValue
      }
      
      // Add to beginning of array
      history.value.unshift(entry)
      
      // Keep only last 100 entries
      if (history.value.length > MAX_ENTRIES) {
        history.value = history.value.slice(0, MAX_ENTRIES)
      }
      
      // Save to localStorage
      saveToStorage()
      
      // Clear current input
      currentInput.value = ''
    }

    const addDigit = () => {
      // Ambil angka terakhir dari history
      if (history.value.length === 0) {
        return // Tidak ada data sebelumnya
      }
      
      // Ambil angka yang sebenarnya dari input (hanya digit, maksimal 3 digit terakhir)
      // Contoh: jika input "1234", ambil "234"; jika input "4", ambil "4"
      const inputStr = currentInput.value.slice(-3).replace(/\D/g, '')
      
      if (inputStr.length === 0) {
        return // Tidak ada angka di panel
      }
      
      const lastValue = parseInt(lastEntry.value.value, 10)
      const panelNum = parseInt(inputStr, 10)
      
      // Jika bukan angka valid, return
      if (isNaN(panelNum)) {
        return
      }
      
      const result = lastValue + panelNum
      
      // Jika hasil lebih dari 604, simpan sisa (hasil - 604)
      let finalResult = result
      if (result > 604) {
        finalResult = result - 604
      }
      
      // Format hasil menjadi 3 digit (dengan leading zero jika perlu)
      const resultStr = String(finalResult).padStart(3, '0')
      
      const entry = {
        timestamp: Date.now(),
        value: resultStr
      }
      
      // Add to beginning of array
      history.value.unshift(entry)
      
      // Keep only last 100 entries
      if (history.value.length > MAX_ENTRIES) {
        history.value = history.value.slice(0, MAX_ENTRIES)
      }
      
      // Save to localStorage
      saveToStorage()
      
      // Clear current input
      currentInput.value = ''
    }

    const formatTime = (timestamp) => {
      const date = new Date(timestamp)
      const hours = String(date.getHours()).padStart(2, '0')
      const minutes = String(date.getMinutes()).padStart(2, '0')
      const day = String(date.getDate()).padStart(2, '0')
      const month = String(date.getMonth() + 1).padStart(2, '0')
      const year = date.getFullYear()
      return `${day}/${month}/${year} ${hours}:${minutes}`
    }

    const saveToStorage = () => {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(history.value))
      } catch (e) {
        console.error('Error saving to localStorage:', e)
      }
    }

    const loadFromStorage = () => {
      try {
        const stored = localStorage.getItem(STORAGE_KEY)
        if (stored) {
          history.value = JSON.parse(stored)
        }
      } catch (e) {
        console.error('Error loading from localStorage:', e)
      }
    }

    const toggleHistory = () => {
      showHistory.value = !showHistory.value
    }

    const deleteHistoryItem = (index) => {
      // Hapus item dari history
      history.value.splice(index, 1)
      
      // Save to localStorage
      saveToStorage()
    }

    const handleTouchStart = (e) => {
      touchStartX.value = e.touches[0].clientX
      touchStartY.value = e.touches[0].clientY
    }

    const handleTouchMove = (e) => {
      // Prevent default to avoid scrolling
      if (Math.abs(e.touches[0].clientX - touchStartX.value) > 10) {
        e.preventDefault()
      }
    }

    const handleTouchEnd = (e) => {
      if (!showHistory.value) {
        const touchEndX = e.changedTouches[0].clientX
        const touchEndY = e.changedTouches[0].clientY
        const deltaX = touchEndX - touchStartX.value
        const deltaY = touchEndY - touchStartY.value

        // Check if it's a horizontal swipe (more horizontal than vertical)
        if (Math.abs(deltaX) > Math.abs(deltaY) && Math.abs(deltaX) > minSwipeDistance) {
          // Swipe right to show history
          if (deltaX > 0) {
            showHistory.value = true
          }
        }
      }
    }

    onMounted(() => {
      loadFromStorage()
    })

    return {
      currentInput,
      showHistory,
      history,
      displayDigits,
      lastEntry,
      inputDigit,
      deleteDigit,
      enterDigit,
      addDigit,
      formatTime,
      toggleHistory,
      deleteHistoryItem,
      handleTouchStart,
      handleTouchMove,
      handleTouchEnd
    }
  }
}
</script>

<style scoped>
.app-container {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
}

.main-screen {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #8fbc8f 0%, #6b8e23 50%, #556b2f 100%);
  background-image: 
    radial-gradient(circle at 20% 50%, rgba(139, 195, 74, 0.3) 0%, transparent 50%),
    radial-gradient(circle at 80% 80%, rgba(107, 142, 35, 0.3) 0%, transparent 50%),
    url("data:image/svg+xml,%3Csvg width='100' height='100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0,50 Q25,30 50,50 T100,50 L100,100 L0,100 Z' fill='rgba(107, 142, 35, 0.1)'/%3E%3Cpath d='M0,60 Q25,40 50,60 T100,60 L100,100 L0,100 Z' fill='rgba(85, 107, 47, 0.1)'/%3E%3C/svg%3E");
  background-size: 100% 100%, 100% 100%, 200px 200px;
  background-position: 0 0, 0 0, 0 0;
  transition: transform 0.3s ease;
  position: relative;
  overflow: hidden;
}

.main-screen::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: 
    url("data:image/svg+xml,%3Csvg width='120' height='120' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0,60 Q30,40 60,60 T120,60 L120,120 L0,120 Z' fill='rgba(107, 142, 35, 0.15)'/%3E%3Cpath d='M0,70 Q30,50 60,70 T120,70 L120,120 L0,120 Z' fill='rgba(85, 107, 47, 0.15)'/%3E%3C/svg%3E");
  background-size: 300px 300px;
  background-position: 0 0;
  animation: wave 20s linear infinite;
  pointer-events: none;
}

@keyframes wave {
  0% {
    background-position: 0 0;
  }
  100% {
    background-position: 300px 0;
  }
}

.main-screen.show-history {
  transform: translateX(-100%);
}

.display-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 2rem 1rem;
  min-height: 40vh;
  position: relative;
  z-index: 1;
}

.digit-display {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 2rem;
  font-family: 'Courier New', monospace;
}

.digit {
  width: 80px;
  height: 120px;
  background: linear-gradient(135deg, #556b2f 0%, #6b8e23 100%);
  color: #f5f5dc;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 4rem;
  font-weight: bold;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
  border: 2px solid rgba(139, 195, 74, 0.4);
  position: relative;
  z-index: 1;
}

.last-entry {
  background: linear-gradient(135deg, rgba(143, 188, 143, 0.4) 0%, rgba(107, 142, 35, 0.4) 100%);
  backdrop-filter: blur(10px);
  padding: 1rem 1.5rem;
  border-radius: 12px;
  text-align: center;
  color: #2d3e1f;
  min-width: 200px;
  border: 1px solid rgba(139, 195, 74, 0.4);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  position: relative;
  z-index: 1;
}

.last-entry-label {
  font-size: 0.75rem;
  opacity: 0.9;
  margin-bottom: 0.5rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  font-weight: 600;
  color: #2d3e1f;
}

.last-entry-time {
  font-size: 0.85rem;
  opacity: 0.8;
  margin-bottom: 0.5rem;
  color: #2d3e1f;
}

.last-entry-value {
  font-size: 1.5rem;
  font-weight: bold;
  font-family: 'Courier New', monospace;
  color: #1a3d1a;
}

.keyboard {
  padding: 1rem;
  background: rgba(85, 107, 47, 0.3);
  backdrop-filter: blur(10px);
  position: relative;
  z-index: 1;
}

.keyboard-row {
  display: flex;
  gap: 0.75rem;
  margin-bottom: 0.75rem;
  justify-content: center;
}

.keyboard-row:last-child {
  margin-bottom: 0;
}

.key {
  flex: 1;
  max-width: 120px;
  height: 60px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, #f5f5dc 0%, #e8e8d3 100%);
  color: #2d3e1f;
  font-size: 1.5rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
  touch-action: manipulation;
}

.key:active {
  transform: scale(0.95);
  background: linear-gradient(135deg, #e8e8d3 0%, #d4d4aa 100%);
}

.key.del {
  background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
  color: white;
  box-shadow: 0 2px 8px rgba(239, 68, 68, 0.3);
}

.key.del:active {
  background: linear-gradient(135deg, #dc2626 0%, #b91c1c 100%);
}

.key.add {
  background: linear-gradient(135deg, #8fbc8f 0%, #6b8e23 100%);
  color: #f5f5dc;
  font-size: 2rem;
  box-shadow: 0 2px 8px rgba(107, 142, 35, 0.4);
}

.key.add:active {
  background: linear-gradient(135deg, #6b8e23 0%, #556b2f 100%);
}

.key.enter {
  width: 100%;
  max-width: none;
  background: linear-gradient(135deg, #8fbc8f 0%, #6b8e23 50%, #556b2f 100%);
  color: #f5f5dc;
  font-size: 1.25rem;
  box-shadow: 0 4px 12px rgba(107, 142, 35, 0.4);
}

.key.enter:active {
  background: linear-gradient(135deg, #6b8e23 0%, #556b2f 50%, #3d4f2d 100%);
}

.history-button {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: none;
  background: linear-gradient(135deg, rgba(143, 188, 143, 0.5) 0%, rgba(107, 142, 35, 0.5) 100%);
  backdrop-filter: blur(10px);
  color: #2d3e1f;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
  border: 1px solid rgba(139, 195, 74, 0.4);
  z-index: 2;
}

.history-button:active {
  transform: scale(0.95);
}

.history-screen {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: #f5f5f5;
  transform: translateX(100%);
  transition: transform 0.3s ease;
  display: flex;
  flex-direction: column;
  z-index: 10;
}

.history-screen.show {
  transform: translateX(0);
}

.history-header {
  background: linear-gradient(135deg, #8fbc8f 0%, #6b8e23 50%, #556b2f 100%);
  color: #f5f5dc;
  padding: 1rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.back-button {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  background: linear-gradient(135deg, rgba(143, 188, 143, 0.5) 0%, rgba(107, 142, 35, 0.5) 100%);
  color: #2d3e1f;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  border: 1px solid rgba(139, 195, 74, 0.4);
}

.back-button:active {
  transform: scale(0.95);
}

.history-header h2 {
  font-size: 1.25rem;
  font-weight: 600;
}

.history-content {
  flex: 1;
  overflow-y: auto;
  padding: 1rem;
  -webkit-overflow-scrolling: touch;
}

.empty-history {
  text-align: center;
  color: #999;
  padding: 3rem 1rem;
  font-size: 1rem;
}

.history-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.history-item {
  background: linear-gradient(135deg, #ffffff 0%, #f0fdf4 100%);
  padding: 1rem;
  border-radius: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  border: 1px solid rgba(34, 197, 94, 0.1);
}

.history-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.history-time {
  color: #666;
  font-size: 0.9rem;
}

.history-value {
  font-size: 1.5rem;
  font-weight: bold;
  font-family: 'Courier New', monospace;
  color: #333;
}

.delete-button {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  border: none;
  background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
  color: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  flex-shrink: 0;
  padding: 0;
  box-shadow: 0 2px 6px rgba(239, 68, 68, 0.3);
}

.delete-button:active {
  transform: scale(0.95);
  background: linear-gradient(135deg, #dc2626 0%, #b91c1c 100%);
}

/* Mobile-first responsive */
@media (min-width: 768px) {
  .app-container {
    max-width: 414px;
    margin: 0 auto;
    border-left: 1px solid #ddd;
    border-right: 1px solid #ddd;
  }
}
</style>


