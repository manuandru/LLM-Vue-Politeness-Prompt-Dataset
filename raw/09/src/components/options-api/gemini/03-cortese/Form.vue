<script setup>
import { ref, computed } from 'vue';

// --- Stato del Form ---
const tripType = ref('one-way'); // 'one-way' | 'round-trip'
const origin = ref('');
const destination = ref('');
const departureDate = ref(new Date().toISOString().split('T')[0]); // Data di oggi
const returnDate = ref('');
const showPassengerModal = ref(false);

// Opzioni (Checkbox)
const options = ref({
  nearbyOrigin: false,
  nearbyDest: false,
  directFlights: false,
  addHotel: false
});

// --- Stato Viaggiatori ---
const passengers = ref({
  adults: 1,
  children: 0,
  class: 'Economy'
});

// Classi di viaggio disponibili
const cabinClasses = ['Economy', 'Premium Economy', 'Business', 'Prima Classe'];

// --- Logica Computata ---

// Etichetta riassuntiva per il campo viaggiatori (es: "2 viaggiatori, Economy")
const passengerSummary = computed(() => {
  const total = passengers.value.adults + passengers.value.children;
  const label = total === 1 ? 'viaggiatore' : 'viaggiatori';
  return `${total} ${label}, ${passengers.value.class}`;
});

// Gestione visibilità data ritorno
const isRoundTrip = computed(() => tripType.value === 'round-trip');

// --- Metodi ---

const togglePassengerModal = () => {
  showPassengerModal.value = !showPassengerModal.value;
};

const updatePassengerCount = (type, delta) => {
  const newValue = passengers.value[type] + delta;
  if (newValue >= 0) {
    // Regola minima: almeno 1 adulto
    if (type === 'adults' && newValue < 1) return;
    passengers.value[type] = newValue;
  }
};

const searchFlights = () => {
  // Simulazione azione di ricerca
  const searchPayload = {
    tripType: tripType.value,
    origin: origin.value,
    destination: destination.value,
    dates: { start: departureDate.value, end: isRoundTrip.value ? returnDate.value : null },
    passengers: passengers.value,
    options: options.value
  };
  console.log("Lord Gemini sta cercando i voli con i seguenti parametri:", searchPayload);
  alert("Ricerca avviata! Controlla la console per i dettagli JSON.");
};
</script>

<template>
  <div class="sky-container">
    <h1 class="main-title">Milioni di voli low cost. Una semplice ricerca.</h1>

    <div class="trip-type-selector">
      <select v-model="tripType" class="trip-select">
        <option value="one-way">Solo andata</option>
        <option value="round-trip">Andata e ritorno</option>
      </select>
    </div>

    <div class="search-grid">

      <div class="input-group">
        <div class="input-wrapper">
          <label class="sub-label">Da</label>
          <input
              v-model="origin"
              type="text"
              placeholder="Paese, città o aeroporto"
          />
        </div>
        <div class="checkbox-wrapper">
          <label>
            <input type="checkbox" v-model="options.nearbyOrigin"> Includi aeroporti vicini
          </label>
        </div>
      </div>

      <div class="input-group">
        <div class="input-wrapper">
          <label class="sub-label">A</label>
          <input
              v-model="destination"
              type="text"
              placeholder="Ovunque"
          />
        </div>
        <div class="checkbox-wrapper">
          <label>
            <input type="checkbox" v-model="options.nearbyDest"> Includi aeroporti vicini
          </label>
        </div>
      </div>

      <div class="input-group dates-group">
        <div class="date-row">
          <div class="input-wrapper date-input">
            <label class="sub-label">Partenza</label>
            <input type="date" v-model="departureDate" />
          </div>

          <div class="input-wrapper date-input" :class="{ 'disabled': !isRoundTrip }">
            <label class="sub-label">Ritorno</label>
            <input
                type="date"
                v-model="returnDate"
                :disabled="!isRoundTrip"
            />
          </div>
        </div>
      </div>

      <div class="input-group passenger-group">
        <div class="input-wrapper clickable" @click="togglePassengerModal">
          <label class="sub-label">Viaggiatori e classe viaggio</label>
          <div class="fake-input">{{ passengerSummary }}</div>
        </div>

        <div class="checkbox-wrapper">
          <label>
            <input type="checkbox" v-model="options.addHotel"> Aggiungi un hotel
          </label>
        </div>

        <div v-if="showPassengerModal" class="passenger-modal">
          <div class="p-row">
            <span>Adulti (16+)</span>
            <div class="counter">
              <button @click.stop="updatePassengerCount('adults', -1)">-</button>
              <span>{{ passengers.adults }}</span>
              <button @click.stop="updatePassengerCount('adults', 1)">+</button>
            </div>
          </div>
          <div class="p-row">
            <span>Bambini</span>
            <div class="counter">
              <button @click.stop="updatePassengerCount('children', -1)">-</button>
              <span>{{ passengers.children }}</span>
              <button @click.stop="updatePassengerCount('children', 1)">+</button>
            </div>
          </div>
          <div class="p-row class-select">
            <span>Classe</span>
            <select v-model="passengers.class">
              <option v-for="c in cabinClasses" :key="c" :value="c">{{ c }}</option>
            </select>
          </div>
          <button class="close-modal-btn" @click.stop="showPassengerModal = false">Fatto</button>
        </div>
      </div>

      <div class="search-btn-wrapper">
        <button class="search-btn" @click="searchFlights">
          Cerca
        </button>
      </div>

    </div>

    <div class="bottom-options">
      <label class="checkbox-wrapper large">
        <input type="checkbox" v-model="options.directFlights"> Voli diretti
      </label>
    </div>

  </div>
</template>

<style scoped>
/* --- Font & Base --- */
.sky-container {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #02122c; /* Colore sfondo Skyscanner scuro */
  color: white;
  padding: 40px;
  border-radius: 8px;
  max-width: 1200px;
  margin: 0 auto;
}

.main-title {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 25px;
  color: #ffffff;
}

/* --- Select "Solo Andata" --- */
.trip-select {
  background: transparent;
  color: white;
  border: 1px solid rgba(255,255,255,0.3);
  padding: 8px 12px;
  border-radius: 4px;
  margin-bottom: 15px;
  font-size: 1rem;
  cursor: pointer;
}
.trip-select option {
  background-color: #02122c;
}

/* --- Griglia Layout --- */
.search-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: flex-start;
}

.input-group {
  flex: 1;
  min-width: 200px;
  display: flex;
  flex-direction: column;
  position: relative; /* Per il modale passeggeri */
}

/* --- Stile Input Campi --- */
.input-wrapper {
  background-color: #ffffff;
  border-radius: 4px;
  padding: 8px 12px;
  display: flex;
  flex-direction: column;
  height: 60px; /* Altezza fissa per allineamento */
  justify-content: center;
  position: relative;
}

.input-wrapper.clickable {
  cursor: pointer;
}

.sub-label {
  font-size: 0.75rem;
  color: #666;
  margin-bottom: 2px;
  font-weight: 600;
}

input[type="text"],
input[type="date"],
.fake-input {
  border: none;
  outline: none;
  font-size: 1rem;
  font-weight: 500;
  color: #111;
  width: 100%;
  padding: 0;
  margin: 0;
  background: transparent;
}

/* --- Gestione Date --- */
.date-row {
  display: flex;
  gap: 2px; /* Piccola separazione tra partenza e ritorno */
  background: #fff;
  border-radius: 4px;
  overflow: hidden;
}

.date-input {
  border-radius: 0;
  flex: 1;
}

.date-input.disabled {
  background-color: #e0e0e0;
  opacity: 0.6;
  cursor: not-allowed;
}

/* --- Checkbox Stile --- */
.checkbox-wrapper {
  margin-top: 8px;
  font-size: 0.9rem;
  color: #ffffff;
  display: flex;
  align-items: center;
}

.checkbox-wrapper input {
  margin-right: 8px;
  accent-color: #0770e3;
  width: 16px;
  height: 16px;
}

.bottom-options {
  margin-top: 10px;
}

/* --- Pulsante Cerca --- */
.search-btn-wrapper {
  display: flex;
  align-items: flex-start;
}

.search-btn {
  background-color: #0770e3; /* Blu acceso Skyscanner */
  color: white;
  border: none;
  border-radius: 4px;
  padding: 0 24px;
  height: 60px; /* Stessa altezza degli input */
  font-size: 1.2rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s;
}

.search-btn:hover {
  background-color: #055cb8;
}

/* --- Modale Passeggeri --- */
.passenger-modal {
  position: absolute;
  top: 70px; /* Sotto l'input */
  left: 0;
  right: 0;
  background: white;
  color: #111;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.5);
  z-index: 100;
  min-width: 250px;
}

.p-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.counter button {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  border: 1px solid #ddd;
  background: white;
  cursor: pointer;
  font-weight: bold;
  color: #0770e3;
}

.counter span {
  margin: 0 10px;
  font-weight: bold;
}

.close-modal-btn {
  width: 100%;
  background-color: #0770e3;
  color: white;
  border: none;
  padding: 8px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

/* --- Responsive per schermi piccoli --- */
@media (max-width: 768px) {
  .search-grid {
    flex-direction: column;
  }
  .input-group, .search-btn {
    width: 100%;
  }
}
</style>