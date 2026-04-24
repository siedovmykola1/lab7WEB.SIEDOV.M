<script setup>
import { ref, computed } from 'vue'

const companyName = "Relecloud Space"
const moonImage = "https://upload.wikimedia.org/wikipedia/commons/e/e1/FullMoon2010.jpg"

const cabinOptions = ref([
  { id: 1, name: "Економ-модуль", price: 5000 },
  { id: 2, name: "Бізнес-відсік", price: 15000 },
  { id: 3, name: "Люкс-купол", price: 50000 }
])

const selectedCabinId = ref(null)
const isBooked = ref(false)

const selectedCabinDetails = computed(() => {
  const cabin = cabinOptions.value.find(c => c.id === selectedCabinId.value)
  return cabin ? `${cabin.name} за ${cabin.price}$` : 'варіант не обрано'
})

function confirmBooking() {
  if (selectedCabinId.value) {
    isBooked.value = true
  }
}
</script>

<template>
  <div class="moon-app">
    <h1>{{ companyName }}</h1>
    <img :src="moonImage" class="moon-img" alt="Moon">

    <div v-if="!isBooked" class="booking-section">
      <h2>Оберіть варіант подорожі:</h2>
      <div v-for="cabin in cabinOptions" :key="cabin.id" class="cabin-option">
        <label>
          <input type="radio" :value="cabin.id" v-model="selectedCabinId">
          {{ cabin.name }} — <strong>{{ cabin.price }}$</strong>
        </label>
      </div>
      <p class="status-text">Ви обрали: <span>{{ selectedCabinDetails }}</span></p>
      <button @click="confirmBooking" class="btn-book" :disabled="!selectedCabinId">
        Забронювати місце
      </button>
    </div>

    <div v-else class="success-message">
      <h2>🎉 Успішно!</h2>
      <p>Ви забронювали <strong>{{ selectedCabinDetails }}</strong>.</p>
      <button @click="isBooked = false" class="btn-back">Змінити вибір</button>
    </div>
  </div>
</template>

<style scoped>
.moon-app {
  max-width: 500px;
  margin: 40px auto;
  padding: 30px;
  text-align: center;
  background-color: #0b0d17;
  color: white;
  border-radius: 15px;
  font-family: sans-serif;
}
.moon-img {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  border: 3px solid #42b883;
  margin-bottom: 20px;
}
.cabin-option {
  margin: 12px 0;
  text-align: left;
  padding-left: 20%;
}
.status-text {
  margin: 20px 0;
  color: #42b883;
}
.btn-book {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
}
.btn-book:disabled {
  background-color: #555;
}
.success-message {
  border: 2px solid #42b883;
  padding: 20px;
  border-radius: 10px;
}
.btn-back {
  background: none;
  border: 1px solid white;
  color: white;
  margin-top: 15px;
  cursor: pointer;
}
</style>