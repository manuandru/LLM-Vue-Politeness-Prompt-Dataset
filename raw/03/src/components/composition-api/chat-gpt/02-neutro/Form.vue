<template>
  <div class="page">
    <div class="card">
      <!-- HEADER TABS -->
      <ul class="tabs">
        <li class="active">Prenota un volo</li>
        <li class="disabled">Accedi alle mie prenotazioni</li>
        <li class="disabled">Check-in</li>
        <li class="disabled">Stato del volo</li>
      </ul>

      <!-- TRATTA -->
      <div class="route">
        <div class="underline-input">
          <input v-model="from" type="text" placeholder="Città/Aeroporto" />
          <span class="icon">✈</span>
        </div>

        <button class="swap" @click="swapRoute" aria-label="Swap">
          ⇄
        </button>

        <div class="underline-input">
          <input v-model="to" type="text" placeholder="Città/Aeroporto" />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- TIPO VIAGGIO -->
      <div class="trip-type">
        <button
          :class="{ active: tripType === 'round' }"
          @click="tripType = 'round'"
        >
          ⇄ Andata e ritorno
        </button>
        <button
          :class="{ active: tripType === 'oneway' }"
          @click="tripType = 'oneway'"
        >
          → Andata
        </button>
        <button class="disabled">
          ⇶ Multidestinazione →
        </button>
      </div>

      <!-- DATE + CHECKBOX -->
      <div class="dates-row">
        <div class="dates">
          <div class="underline-input date">
            <input
              type="date"
              v-model="departureDate"
              :placeholder="'Data Partenza'"
            />
          </div>

          <div
            v-if="tripType === 'round'"
            class="underline-input date"
          >
            <input
              type="date"
              v-model="returnDate"
              :min="departureDate || undefined"
              :placeholder="'Data Ritorno'"
            />
          </div>
        </div>

        <label class="flexible">
          <input type="checkbox" v-model="flexibleDates" />
          <span>
            Date di viaggio flessibili
            <template v-if="tripType === 'oneway'">(+ / - 7 giorni)</template>
            <template v-else>(+ / - 3 giorni)</template>
          </span>
        </label>
      </div>

      <!-- PASSEGGERI -->
      <div class="passengers-wrapper">
        <div
          class="underline-input passengers-input"
          @click="showPassengers = true"
        >
          <input
            type="text"
            :value="passengersSummary"
            readonly
            placeholder="Passeggeri"
          />
        </div>

        <!-- OVERLAY -->
        <div v-if="showPassengers" class="passengers-overlay">
          <div class="overlay-header">Who is flying?</div>

          <div class="row" v-for="p in passengerTypes" :key="p.key">
            <span>{{ p.label }}</span>
            <div class="counter">
              <button @click="decrement(p.key)">−</button>
              <span>{{ passengers[p.key] }}</span>
              <button @click="increment(p.key)">+</button>
            </div>
          </div>

          <button class="ok" @click="showPassengers = false">OK</button>
        </div>
      </div>

      <!-- CLASSE DI VIAGGIO -->
      <div class="travel-class">
        <button
          v-for="c in classes"
          :key="c"
          :class="{ active: travelClass === c }"
          @click="travelClass = c"
        >
          {{ c }}
        </button>
      </div>

      <!-- FOOTER -->
      <div class="footer">
        <div class="left">
          <div class="underline-input promo">
            <input type="text" placeholder="Codice promozionale" />
            <span class="icon">%</span>
          </div>
          <a href="#" class="help">
            Procedura guidata e domande frequenti
          </a>
        </div>

        <button class="submit">
          Cerca Voli
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

/* Stato tratta */
const from = ref('')
const to = ref('')
const swapRoute = () => {
  ;[from.value, to.value] = [to.value, from.value]
}

/* Tipo viaggio */
const tripType = ref('round')

/* Date */
const departureDate = ref('')
const returnDate = ref('')
const flexibleDates = ref(false)

/* Vincolo: ritorno >= partenza */
watch(departureDate, (newVal) => {
  if (returnDate.value && newVal && returnDate.value < newVal) {
    returnDate.value = newVal
  }
})

/* Passeggeri */
const showPassengers = ref(false)
const passengers = ref({
  adults: 1,
  children: 0,
  infants: 0
})

const passengerTypes = [
  { key: 'adults', label: 'Adulti', min: 1, max: 4 },
  { key: 'children', label: 'Bambini', min: 0, max: 3 },
  { key: 'infants', label: 'Neonati', min: 0, max: 3 }
]

const increment = (key) => {
  const type = passengerTypes.find(p => p.key === key)
  if (passengers.value[key] < type.max) {
    passengers.value[key]++
  }
}

const decrement = (key) => {
  const type = passengerTypes.find(p => p.key === key)
  if (passengers.value[key] > type.min) {
    passengers.value[key]--
  }
}

const passengersSummary = computed(() => {
  const { adults, children, infants } = passengers.value
  return `${adults} Adulti, ${children} Bambini, ${infants} Neonati`
})

/* Classe */
const classes = ['Economy', 'Business', 'Prima']
const travelClass = ref('Economy')
</script>

<style scoped>
/* PAGINA */
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #2b2b2b;
}

/* CARD */
.card {
  background: #fff;
  min-width: 900px;
  max-width: 1000px;
  padding: 3rem;
  box-sizing: border-box;
}

/* TABS */
.tabs {
  display: flex;
  gap: 2rem;
  list-style: none;
  padding: 0;
  margin-bottom: 2rem;
}
.tabs li {
  padding-bottom: 0.5rem;
}
.tabs .active {
  font-weight: bold;
  border-bottom: 2px solid #e3000f;
}
.tabs .disabled {
  color: #999;
}

/* INPUT UNDERLINE */
.underline-input {
  position: relative;
  flex: 1;
}
.underline-input input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 0.5rem 1.5rem 0.5rem 0;
  font-size: 1rem;
  outline: none;
}
.underline-input .icon {
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  color: #666;
}

/* TRATTA */
.route {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 2rem;
}
.swap {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
}

/* TIPO VIAGGIO */
.trip-type {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}
.trip-type button {
  padding: 0.75rem 1.5rem;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
}
.trip-type button.active {
  background: #002f6c;
  color: #fff;
  border: none;
}
.trip-type button.disabled {
  color: #999;
  cursor: not-allowed;
}

/* DATE */
.dates-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}
.dates {
  display: flex;
  gap: 1.5rem;
}
.date input {
  height: 2.5rem;
}
.flexible {
  font-size: 0.9rem;
  color: #333;
}

/* PASSEGGERI */
.passengers-wrapper {
  position: relative;
  margin-bottom: 2rem;
}
.passengers-input {
  width: 40%;
}
.passengers-overlay {
  position: absolute;
  top: 0;
  right: 0;
  width: 300px;
  background: #fff;
  border: 1px solid #ccc;
  z-index: 10;
}
.overlay-header {
  background: #002f6c;
  color: #fff;
  padding: 1rem;
  font-weight: bold;
}
.row {
  display: flex;
  justify-content: space-between;
  padding: 0.75rem 1rem;
}
.counter {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}
.counter button {
  width: 24px;
  height: 24px;
}
.ok {
  margin: 1rem;
  width: calc(100% - 2rem);
}

/* CLASSE */
.travel-class {
  display: flex;
  gap: 1rem;
  margin-bottom: 3rem;
}
.travel-class button {
  flex: 1;
  padding: 0.75rem;
  border: 1px solid #ccc;
  background: #fff;
}
.travel-class button.active {
  background: #002f6c;
  color: #fff;
  border: none;
}

/* FOOTER */
.footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}
.left {
  width: 40%;
}
.promo {
  margin-bottom: 0.5rem;
}
.submit {
  background: #e3000f;
  color: #fff;
  border: none;
  padding: 1rem 2rem;
  border-radius: 4px;
  cursor: pointer;
}
.help {
  font-size: 0.85rem;
  color: #002f6c;
  text-decoration: none;
}
</style>
