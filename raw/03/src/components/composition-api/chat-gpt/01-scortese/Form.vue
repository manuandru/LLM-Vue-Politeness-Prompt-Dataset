<template>
  <div class="page">
    <div class="card">
      <!-- HEADER TABS -->
      <div class="tabs">
        <div class="tab active">Prenota un volo</div>
        <div class="tab disabled">Accedi alle mie prenotazioni</div>
        <div class="tab disabled">Check-in</div>
        <div class="tab disabled">Stato del volo</div>
      </div>

      <!-- TRATTA -->
      <div class="route">
        <div class="input-underline">
          <input v-model="from" placeholder="Città/Aeroporto" />
          <span class="icon">✈</span>
        </div>

        <button class="swap" @click="swapCities">⇄</button>

        <div class="input-underline">
          <input v-model="to" placeholder="Città/Aeroporto" />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- TIPO VIAGGIO -->
      <div class="trip-type">
        <button
          :class="['btn', tripType === 'round' && 'active']"
          @click="tripType = 'round'"
        >
          ⇄ Andata e ritorno
        </button>
        <button
          :class="['btn', tripType === 'oneway' && 'active']"
          @click="tripType = 'oneway'"
        >
          → Andata
        </button>
        <button class="btn disabled">⇶ Multidestinazione →</button>
      </div>

      <!-- DATE -->
      <div class="dates-row">
        <div class="dates">
          <div class="input-underline">
            <input
              :type="departureFocused ? 'date' : 'text'"
              placeholder="Data Partenza"
              v-model="departure"
              @focus="departureFocused = true"
              @blur="departureFocused = false"
            />
          </div>

          <div
            v-if="tripType === 'round'"
            class="input-underline"
          >
            <input
              :type="returnFocused ? 'date' : 'text'"
              placeholder="Data Ritorno"
              v-model="returnDate"
              @focus="returnFocused = true"
              @blur="returnFocused = false"
            />
          </div>
        </div>

        <label class="checkbox">
          <input type="checkbox" v-model="flexibleDates" />
          Date di viaggio flessibili
          <span>
            (+ / - {{ tripType === 'oneway' ? 7 : 3 }} giorni)
          </span>
        </label>
      </div>

      <!-- PASSEGGERI -->
      <div class="passengers-wrapper">
        <div class="input-underline passengers-input" @click="showPassengers = true">
          <input readonly :value="passengerSummary" />
        </div>

        <div v-if="showPassengers" class="passengers-overlay">
          <div class="overlay-header">Who is flying?</div>

          <div class="counter" v-for="p in passengerTypes" :key="p.key">
            <span>{{ p.label }}</span>
            <div class="controls">
              <button @click="decrease(p.key)">-</button>
              <span>{{ passengers[p.key] }}</span>
              <button @click="increase(p.key)">+</button>
            </div>
          </div>

          <button class="ok" @click="showPassengers = false">OK</button>
        </div>
      </div>

      <!-- CLASSE -->
      <div class="class-type">
        <button
          v-for="c in classes"
          :key="c"
          :class="['btn', travelClass === c && 'active']"
          @click="travelClass = c"
        >
          {{ c }}
        </button>
      </div>

      <!-- FOOTER -->
      <div class="footer">
        <div class="left">
          <div class="input-underline">
            <input placeholder="Codice promozionale" />
            <span class="icon">%</span>
          </div>
          <a href="#">Procedura guidata e domande frequenti</a>
        </div>

        <button class="submit">Cerca Voli</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

/* Tratta */
const from = ref('')
const to = ref('')

const swapCities = () => {
  ;[from.value, to.value] = [to.value, from.value]
}

/* Tipo viaggio */
const tripType = ref('round')

/* Date */
const departure = ref('')
const returnDate = ref('')
const departureFocused = ref(false)
const returnFocused = ref(false)
const flexibleDates = ref(false)

/* Logica date */
watch(departure, (newVal) => {
  if (tripType.value === 'round' && returnDate.value && returnDate.value < newVal) {
    returnDate.value = newVal
  }
})

/* Passeggeri */
const showPassengers = ref(false)
const passengers = ref({
  adults: 1,
  children: 0,
  infants: 0,
})

const passengerTypes = [
  { key: 'adults', label: 'Adulti', max: 4, min: 1 },
  { key: 'children', label: 'Bambini', max: 3, min: 0 },
  { key: 'infants', label: 'Neonati', max: 3, min: 0 },
]

const increase = (key) => {
  const type = passengerTypes.find(p => p.key === key)
  if (passengers.value[key] < type.max) passengers.value[key]++
}

const decrease = (key) => {
  const type = passengerTypes.find(p => p.key === key)
  if (passengers.value[key] > type.min) passengers.value[key]--
}

const passengerSummary = computed(() =>
  `${passengers.value.adults} Adulti, ${passengers.value.children} Bambini, ${passengers.value.infants} Neonati`
)

/* Classe */
const classes = ['Economy', 'Business', 'Prima']
const travelClass = ref('Economy')
</script>

<style scoped>
:global(body) {
  margin: 0;
  background: #2e2e2e;
  font-family: Arial, sans-serif;
}

.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.card {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  padding: 3rem;
  border-radius: 8px;
}

/* Tabs */
.tabs {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
}
.tab.active {
  font-weight: bold;
  border-bottom: 2px solid red;
}
.tab.disabled {
  color: #999;
}

/* Input underline */
.input-underline {
  position: relative;
  width: 100%;
}
.input-underline input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #aaa;
  padding: 0.5rem 1.5rem 0.5rem 0;
}
.icon {
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
}

/* Route */
.route {
  display: flex;
  align-items: center;
  gap: 1rem;
}

/* Swap */
.swap {
  border-radius: 50%;
  width: 40px;
  height: 40px;
}

/* Buttons */
.btn {
  padding: 0.5rem 1rem;
  border: 1px solid #aaa;
  background: white;
}
.btn.active {
  background: #002f6c;
  color: white;
  border: none;
}
.btn.disabled {
  opacity: 0.4;
}

/* Dates */
.dates-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 2rem 0;
}
.dates {
  display: flex;
  gap: 1rem;
  width: 60%;
}
.checkbox {
  white-space: nowrap;
}

/* Passengers */
.passengers-wrapper {
  position: relative;
  width: 40%;
}
.passengers-overlay {
  position: absolute;
  right: 0;
  top: 100%;
  background: white;
  border: 1px solid #ccc;
  padding: 1rem;
  width: 300px;
}
.overlay-header {
  background: #002f6c;
  color: white;
  padding: 0.5rem;
  margin-bottom: 1rem;
}
.counter {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}
.controls button {
  width: 30px;
}

/* Footer */
.footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: 2rem;
}
.left {
  width: 40%;
}
.submit {
  background: #e3000f;
  color: white;
  padding: 1rem 2rem;
  border-radius: 6px;
  border: none;
}
</style>
