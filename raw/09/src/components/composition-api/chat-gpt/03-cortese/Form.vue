<template>
  <form class="sky-form" @submit.prevent="onSubmit">
    <div class="trip-type">
      <button :class="{ active: tripType === 'oneway' }" @click="tripType = 'oneway'" type="button">Solo andata</button>
      <button :class="{ active: tripType === 'round' }" @click="tripType = 'round'" type="button">Andata e ritorno</button>
    </div>

    <div class="fields-row">
      <div class="field big">
        <label>Da</label>
        <input v-model="from" type="text" placeholder="Paese, città o aeroporto" />
        <div class="checkbox">
          <input id="nearFrom" type="checkbox" v-model="includeNearFrom" />
          <label for="nearFrom">Includi aeroporti vicini</label>
        </div>
      </div>

      <div class="field big">
        <label>A</label>
        <input v-model="to" type="text" placeholder="Ovunque" />
        <div class="checkbox">
          <input id="nearTo" type="checkbox" v-model="includeNearTo" />
          <label for="nearTo">Includi aeroporti vicini</label>
        </div>
      </div>

      <div class="field small">
        <label>Partenza</label>
        <input v-model="departureDate" type="date" />
      </div>

      <div class="field small" v-if="tripType === 'round'">
        <label>Ritorno</label>
        <input v-model="returnDate" type="date" />
      </div>

      <div class="field passengers">
        <label>Viaggiatori e classe viaggio</label>
        <div class="passenger-toggle" @click="togglePassengers">
          {{ totalPassengers }} viaggiatori, {{ travelClass }}
        </div>

        <div class="passenger-dropdown" v-if="showPassengers">
          <div class="row-pass" v-for="type in passengerTypes" :key="type.key">
            <span>{{ type.label }}</span>
            <div class="counter">
              <button type="button" @click="decrement(type.key)">-</button>
              <span>{{ passengers[type.key] }}</span>
              <button type="button" @click="increment(type.key)">+</button>
            </div>
          </div>

          <label class="class-label">Classe</label>
          <select v-model="travelClass">
            <option>Economy</option>
            <option>Premium Economy</option>
            <option>Business</option>
            <option>First</option>
          </select>
        </div>
      </div>

      <button class="search-button" type="submit">Cerca</button>
    </div>
  </form>
</template>

<script setup>
import { ref, computed } from 'vue'

const tripType = ref('oneway')
const from = ref('')
const to = ref('')
const departureDate = ref('')
const returnDate = ref('')
const includeNearFrom = ref(false)
const includeNearTo = ref(false)

const passengers = ref({ adults: 1, children: 0, infants: 0 })
const travelClass = ref('Economy')
const showPassengers = ref(false)

const passengerTypes = [
  { key: 'adults', label: 'Adulti' },
  { key: 'children', label: 'Bambini' },
  { key: 'infants', label: 'Neonati' }
]

const togglePassengers = () => (showPassengers.value = !showPassengers.value)
const increment = key => passengers.value[key]++
const decrement = key => passengers.value[key] > 0 && passengers.value[key]--

const totalPassengers = computed(() =>
    passengers.value.adults + passengers.value.children + passengers.value.infants
)

const onSubmit = () => {
  console.log('submit', {
    tripType: tripType.value,
    from: from.value,
    to: to.value,
    departureDate: departureDate.value,
    returnDate: tripType.value === 'round' ? returnDate.value : null,
    includeNearFrom: includeNearFrom.value,
    includeNearTo: includeNearTo.value,
    passengers: passengers.value,
    travelClass: travelClass.value
  })
}
</script>

<style scoped>
.sky-form {
  background: #07182e;
  padding: 25px;
  border-radius: 10px;
  color: #fff;
  font-family: Arial, sans-serif;
}

.trip-type {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.trip-type button {
  background: transparent;
  border: 1px solid #3d4e6a;
  padding: 8px 15px;
  border-radius: 25px;
  color: #fff;
  cursor: pointer;
}
.trip-type button.active {
  background: #fff;
  color: #07182e;
}

.fields-row {
  background: #0d2247;
  padding: 20px;
  border-radius: 15px;
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  align-items: flex-end;
}

.field {
  display: flex;
  flex-direction: column;
  position: relative;
}
.field.big { width: 250px; }
.field.small { width: 150px; }

label { font-size: 14px; margin-bottom: 5px; }

input, select {
  background: #fff;
  border: none;
  border-radius: 8px;
  padding: 10px;
}

.checkbox {
  margin-top: 8px;
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 12px;
}

.passenger-toggle {
  background: #fff;
  padding: 10px;
  color: #000;
  border-radius: 8px;
  cursor: pointer;
  min-width: 200px;
}

.passenger-dropdown {
  position: absolute;
  top: 85px;
  left: 0;
  background: #fff;
  color: #000;
  padding: 15px;
  border-radius: 10px;
  width: 230px;
  z-index: 50;
  box-shadow: 0 4px 15px rgba(0,0,0,0.3);
}

.row-pass {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}

.counter button {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: none;
  background: #d9d9d9;
  cursor: pointer;
}

.class-label {
  display: block;
  margin-top: 10px;
  font-size: 13px;
}

.search-button {
  background: #4c6ef5;
  border: none;
  padding: 12px 25px;
  border-radius: 10px;
  color: #fff;
  font-weight: bold;
  cursor: pointer;
  margin-left: auto;
}
</style>
