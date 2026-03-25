<template>
  <!-- Overlay / Background -->
  <div class="page">
    <!-- Main Card -->
    <div class="card">
      <!-- ================= HEADER TABS ================= -->
      <ul class="tabs">
        <li class="tab active">Prenota un volo</li>
        <li class="tab disabled">Accedi alle mie prenotazioni</li>
        <li class="tab disabled">Check-in</li>
        <li class="tab disabled">Stato del volo</li>
      </ul>

      <!-- ================= ROUTE (FROM / TO) ================= -->
      <div class="row route-row">
        <div class="input-underline icon-right">
          <input
            type="text"
            v-model="from"
            placeholder="Città / Aeroporto"
          />
          <span class="icon">✈</span>
        </div>

        <button class="swap-btn" @click="swapRoute">⇄</button>

        <div class="input-underline icon-right">
          <input
            type="text"
            v-model="to"
            placeholder="Città / Aeroporto"
          />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- ================= TRIP TYPE ================= -->
      <div class="row trip-type">
        <button
          :class="['choice-btn', tripType === 'round' && 'active']"
          @click="tripType = 'round'"
        >
          ⇄ Andata e ritorno
        </button>

        <button
          :class="['choice-btn', tripType === 'oneway' && 'active']"
          @click="tripType = 'oneway'"
        >
          → Andata
        </button>

        <button class="choice-btn disabled">
          ⇶ Multidestinazione →
        </button>
      </div>

      <!-- ================= DATES + FLEXIBLE ================= -->
      <div class="row dates-row">
        <div class="input-underline">
          <input
            type="date"
            v-model="departureDate"
            :placeholder="'Data Partenza'"
          />
        </div>

        <div
          v-if="tripType === 'round'"
          class="input-underline"
        >
          <input
            type="date"
            v-model="returnDate"
            :min="departureDate"
            :placeholder="'Data Ritorno'"
          />
        </div>

        <label class="flexible">
          <input type="checkbox" v-model="flexibleDates" />
          <span>
            Date di viaggio flessibili
            <strong>
              {{ tripType === 'oneway' ? '(+ / - 7 giorni)' : '(+ / - 3 giorni)' }}
            </strong>
          </span>
        </label>
      </div>

      <!-- ================= PASSENGERS ================= -->
      <div class="row passengers-row">
        <div
          class="input-underline passengers-input"
          @click="togglePassengers"
        >
          <input
            type="text"
            readonly
            :value="passengersSummary"
            placeholder="Passeggeri"
          />
        </div>

        <!-- Popover -->
        <div v-if="showPassengers" class="popover">
          <div class="popover-header">Who is flying?</div>

          <div class="counter" v-for="p in passengerTypes" :key="p.key">
            <span>{{ p.label }}</span>
            <div class="controls">
              <button @click="decrement(p.key)">−</button>
              <span>{{ passengers[p.key] }}</span>
              <button @click="increment(p.key)">+</button>
            </div>
          </div>

          <button class="ok-btn" @click="showPassengers = false">
            OK
          </button>
        </div>
      </div>

      <!-- ================= TRAVEL CLASS ================= -->
      <div class="row travel-class">
        <button
          v-for="c in classes"
          :key="c"
          :class="['choice-btn', travelClass === c && 'active']"
          @click="travelClass = c"
        >
          {{ c }}
        </button>
      </div>

      <!-- ================= FOOTER ================= -->
      <div class="footer">
        <div class="footer-left">
          <div class="input-underline icon-right">
            <input
              type="text"
              v-model="promoCode"
              placeholder="Codice promozionale"
            />
            <span class="icon">%</span>
          </div>

          <a href="#" class="faq">
            Procedura guidata e domande frequenti
          </a>
        </div>

        <button class="search-btn">
          Cerca Voli
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

/* ================= STATE ================= */
const from = ref('')
const to = ref('')

const tripType = ref('round') // 'round' | 'oneway'
const departureDate = ref('')
const returnDate = ref('')
const flexibleDates = ref(false)

const showPassengers = ref(false)
const travelClass = ref('Economy')
const promoCode = ref('')

/* ================= PASSENGERS ================= */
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

const passengersSummary = computed(() => {
  return `${passengers.value.adults} Adulti, ${passengers.value.children} Bambini, ${passengers.value.infants} Neonati`
})

/* ================= METHODS ================= */
function swapRoute () {
  ;[from.value, to.value] = [to.value, from.value]
}

function togglePassengers () {
  showPassengers.value = !showPassengers.value
}

function increment (key) {
  const rule = passengerTypes.find(p => p.key === key)
  if (passengers.value[key] < rule.max) {
    passengers.value[key]++
  }
}

function decrement (key) {
  const rule = passengerTypes.find(p => p.key === key)
  if (passengers.value[key] > rule.min) {
    passengers.value[key]--
  }
}

/* ================= CONSTANTS ================= */
const classes = ['Economy', 'Business', 'Prima']
</script>

<style scoped>
/* ================= PAGE ================= */
.page {
  min-height: 100vh;
  background: #2b2b2b;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* ================= CARD ================= */
.card {
  background: #fff;
  min-width: 900px;
  max-width: 1000px;
  padding: 3rem;
  border-radius: 8px;
}

/* ================= TABS ================= */
.tabs {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
  list-style: none;
  padding: 0;
}

.tab {
  color: #999;
  cursor: default;
}

.tab.active {
  color: #000;
  font-weight: bold;
  border-bottom: 2px solid #e3000f;
  padding-bottom: 0.5rem;
}

.tab.disabled {
  color: #bbb;
}

/* ================= ROWS ================= */
.row {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

/* ================= INPUT UNDERLINE ================= */
.input-underline {
  position: relative;
  flex: 1;
}

.input-underline input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #aaa;
  padding: 0.5rem 0;
  outline: none;
}

.icon-right .icon {
  position: absolute;
  right: 0;
  bottom: 0.4rem;
  color: #777;
}

/* ================= ROUTE ================= */
.swap-btn {
  border-radius: 50%;
  width: 42px;
  height: 42px;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
}

/* ================= BUTTONS ================= */
.choice-btn {
  padding: 0.6rem 1.2rem;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
}

.choice-btn.active {
  background: #002f6c;
  color: #fff;
  border: none;
}

.choice-btn.disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* ================= FLEXIBLE ================= */
.flexible {
  margin-left: auto;
  font-size: 0.9rem;
}

/* ================= PASSENGERS ================= */
.passengers-input {
  width: 40%;
  cursor: pointer;
}

.popover {
  position: absolute;
  right: 0;
  top: 120%;
  width: 280px;
  background: #fff;
  border: 1px solid #ccc;
  padding: 1rem;
  z-index: 10;
}

.popover-header {
  background: #002f6c;
  color: #fff;
  padding: 0.5rem;
  margin: -1rem -1rem 1rem;
}

.counter {
  display: flex;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.controls {
  display: flex;
  gap: 0.5rem;
}

.controls button {
  width: 24px;
  height: 24px;
}

.ok-btn {
  width: 100%;
  padding: 0.5rem;
}

/* ================= FOOTER ================= */
.footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.footer-left {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.search-btn {
  background: #e3000f;
  color: #fff;
  padding: 0.8rem 2rem;
  border-radius: 4px;
  border: none;
  cursor: pointer;
}

.faq {
  font-size: 0.85rem;
  color: #002f6c;
}
</style>
