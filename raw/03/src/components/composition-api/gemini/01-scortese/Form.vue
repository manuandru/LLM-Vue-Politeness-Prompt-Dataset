<template>
  <div class="page-container">
    <div class="booking-card">
      
      <div class="header-tabs">
        <div class="tab active">Prenota un volo</div>
        <div class="tab disabled">Accedi alle mie prenotazioni</div>
        <div class="tab disabled">Check-in</div>
        <div class="tab disabled">Stato del volo</div>
      </div>

      <div class="form-body">
        
        <div class="trip-type-row">
          <button 
            class="type-btn" 
            :class="{ active: tripType === 'roundtrip' }"
            @click="setTripType('roundtrip')"
          >
            ⇄ Andata e ritorno
          </button>
          <button 
            class="type-btn" 
            :class="{ active: tripType === 'oneway' }"
            @click="setTripType('oneway')"
          >
            → Andata
          </button>
          <button class="type-btn disabled" disabled>
            ⇶ Multidestinazione ->
          </button>
        </div>

        <div class="route-row">
          <div class="input-group">
            <input type="text" v-model="fromLocation" placeholder="Città o Aeroporto" />
            <span class="icon-right">✈</span>
            <label>Da</label>
          </div>

          <button class="swap-btn" @click="swapLocations" title="Scambia destinazioni">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M7 10L3 14L7 18M17 14L21 10L17 6" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>

          <div class="input-group">
            <input type="text" v-model="toLocation" placeholder="Città o Aeroporto" />
            <span class="icon-right">✈</span>
            <label>A</label>
          </div>
        </div>

        <div class="dates-row">
          <div class="input-group date-input">
            <input 
              :type="departureInputType" 
              v-model="departureDate" 
              placeholder="Data Partenza"
              @focus="departureInputType = 'date'"
              @blur="checkDateInput('departure')"
              @change="validateDates"
            />
          </div>

          <div class="input-group date-input" v-if="tripType === 'roundtrip'">
            <input 
              :type="returnInputType" 
              v-model="returnDate" 
              placeholder="Data Ritorno"
              :min="departureDate"
              @focus="returnInputType = 'date'"
              @blur="checkDateInput('return')"
            />
          </div>

          <div class="checkbox-group">
            <label class="custom-checkbox">
              <input type="checkbox" v-model="flexibleDates">
              <span class="checkmark"></span>
              {{ flexibleLabel }}
            </label>
          </div>
        </div>

        <div class="passengers-class-row">
          
          <div class="passenger-wrapper">
            <div class="input-group" @click.stop="togglePassengerModal">
              <input type="text" :value="passengerSummary" readonly class="pointer-input" />
              <span class="icon-right">▼</span>
              <label>Passeggeri</label>
            </div>

            <div v-if="showPassengerModal" class="passenger-modal" @click.stop>
              <div class="modal-header">Who is flying?</div>
              
              <div class="counter-row">
                <span>Adulti</span>
                <div class="controls">
                  <button @click="updatePassenger('adults', -1)" :disabled="passengers.adults <= 1">-</button>
                  <span>{{ passengers.adults }}</span>
                  <button @click="updatePassenger('adults', 1)" :disabled="passengers.adults >= 4">+</button>
                </div>
              </div>

              <div class="counter-row">
                <span>Bambini <small>(2-11)</small></span>
                <div class="controls">
                  <button @click="updatePassenger('children', -1)" :disabled="passengers.children <= 0">-</button>
                  <span>{{ passengers.children }}</span>
                  <button @click="updatePassenger('children', 1)" :disabled="passengers.children >= 3">+</button>
                </div>
              </div>

              <div class="counter-row">
                <span>Neonati <small>(<2)</small></span>
                <div class="controls">
                  <button @click="updatePassenger('infants', -1)" :disabled="passengers.infants <= 0">-</button>
                  <span>{{ passengers.infants }}</span>
                  <button @click="updatePassenger('infants', 1)" :disabled="passengers.infants >= 3">+</button>
                </div>
              </div>

              <button class="modal-ok-btn" @click="showPassengerModal = false">OK</button>
            </div>
          </div>

          <div class="class-selector">
            <button 
              v-for="cls in ['Economy', 'Business', 'Prima']" 
              :key="cls"
              class="type-btn"
              :class="{ active: travelClass === cls }"
              @click="travelClass = cls"
            >
              {{ cls }}
            </button>
          </div>
        </div>

        <div class="form-footer">
          <div class="footer-left">
            <div class="input-group promo-input">
              <input type="text" placeholder="Codice promozionale" />
              <span class="icon-right">%</span>
            </div>
            <a href="#" class="help-link">Procedura guidata e domande frequenti</a>
          </div>

          <div class="footer-right">
            <button class="search-btn">
              Cerca Voli
            </button>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue';

// --- STATO ---
const tripType = ref('roundtrip'); // 'roundtrip' | 'oneway'
const fromLocation = ref('');
const toLocation = ref('');

// Gestione Date
const departureDate = ref('');
const returnDate = ref('');
const departureInputType = ref('text');
const returnInputType = ref('text');
const flexibleDates = ref(false);

// Passeggeri
const showPassengerModal = ref(false);
const passengers = ref({
  adults: 1,
  children: 0,
  infants: 0
});

// Classe
const travelClass = ref('Economy');

// --- LOGICA ---

// Swap Locations
const swapLocations = () => {
  const temp = fromLocation.value;
  fromLocation.value = toLocation.value;
  toLocation.value = temp;
};

// Imposta tipo viaggio e resetta data ritorno se necessario
const setTripType = (type) => {
  tripType.value = type;
  if (type === 'oneway') {
    returnDate.value = '';
    returnInputType.value = 'text';
  }
};

// Testo Checkbox dinamico
const flexibleLabel = computed(() => {
  return tripType.value === 'oneway' 
    ? 'Date di viaggio flessibili (+ / - 7 giorni)' 
    : 'Date di viaggio flessibili (+ / - 3 giorni)';
});

// Gestione Focus/Blur Input Date
const checkDateInput = (field) => {
  if (field === 'departure') {
    if (!departureDate.value) departureInputType.value = 'text';
  } else {
    if (!returnDate.value) returnInputType.value = 'text';
  }
};

// Validazione Date (Ritorno >= Partenza)
const validateDates = () => {
  if (tripType.value === 'roundtrip' && returnDate.value && departureDate.value) {
    if (returnDate.value < departureDate.value) {
      returnDate.value = departureDate.value;
    }
  }
};

// Watcher per aggiornare il ritorno se la partenza cambia ed è successiva
watch(departureDate, (newVal) => {
  if (tripType.value === 'roundtrip' && returnDate.value && newVal > returnDate.value) {
    returnDate.value = newVal;
  }
});

// Gestione Passeggeri
const togglePassengerModal = () => {
  showPassengerModal.value = !showPassengerModal.value;
};

const updatePassenger = (type, delta) => {
  const current = passengers.value[type];
  let newVal = current + delta;
  
  // Limiti specifici
  if (type === 'adults') {
    if (newVal < 1) newVal = 1;
    if (newVal > 4) newVal = 4;
  } else if (type === 'children' || type === 'infants') {
    if (newVal < 0) newVal = 0;
    if (newVal > 3) newVal = 3;
  }
  
  passengers.value[type] = newVal;
};

// Stringa riepilogo passeggeri
const passengerSummary = computed(() => {
  const parts = [];
  if (passengers.value.adults > 0) parts.push(`${passengers.value.adults} Adulti`);
  if (passengers.value.children > 0) parts.push(`${passengers.value.children} Bambini`);
  if (passengers.value.infants > 0) parts.push(`${passengers.value.infants} Neonati`);
  return parts.join(', ');
});

// Chiusura modale al click esterno
const closeFromOutside = () => {
  showPassengerModal.value = false;
};

onMounted(() => {
  window.addEventListener('click', closeFromOutside);
});

onUnmounted(() => {
  window.removeEventListener('click', closeFromOutside);
});
</script>

<style scoped>
/* Reset base per il componente */
* {
  box-sizing: border-box;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

/* Page Background */
.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #333; /* Grigio scuro/Overlay */
  padding: 20px;
}

/* Card */
.booking-card {
  background-color: white;
  min-width: 900px;
  max-width: 1000px;
  width: 100%;
  padding: 3rem;
  box-shadow: 0 10px 25px rgba(0,0,0,0.2);
  border-radius: 4px;
}

/* 1. Header Tabs */
.header-tabs {
  display: flex;
  gap: 30px;
  margin-bottom: 2rem;
  border-bottom: 1px solid #e0e0e0;
}

.tab {
  padding-bottom: 10px;
  cursor: pointer;
  font-size: 1.1rem;
  color: #777;
}

.tab.active {
  font-weight: bold;
  color: #000;
  border-bottom: 3px solid #E3000F;
}

.tab.disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

/* Form Layout */
.form-body {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

/* Shared Styles: Buttons */
.type-btn {
  padding: 10px 20px;
  border: 1px solid #ccc;
  background: white;
  color: black;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.2s;
  border-radius: 2px;
}

.type-btn.active {
  background-color: #002F6C;
  color: white;
  border-color: #002F6C;
}

.type-btn.disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background: #f9f9f9;
}

/* Shared Styles: Inputs */
.input-group {
  position: relative;
  display: flex;
  flex-direction: column;
  width: 100%;
}

.input-group input {
  border: none;
  border-bottom: 1px solid #999;
  padding: 10px 30px 10px 0; /* spazio per icona a destra */
  font-size: 1rem;
  outline: none;
  width: 100%;
  color: #333;
  background: transparent;
  transition: border-color 0.3s;
}

.input-group input:focus {
  border-bottom: 2px solid #002F6C;
}

.input-group label {
  font-size: 0.75rem;
  color: #666;
  position: absolute;
  top: -10px;
  left: 0;
}

.icon-right {
  position: absolute;
  right: 5px;
  bottom: 10px;
  color: #666;
  font-size: 1.2rem;
  pointer-events: none;
}

/* 2. Route Row */
.route-row {
  display: flex;
  align-items: flex-end;
  gap: 20px;
}

.swap-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  color: #002F6C;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  flex-shrink: 0;
  transition: transform 0.2s;
}

.swap-btn:hover {
  background-color: #f0f0f0;
  transform: rotate(180deg);
}

/* 3. Trip Type */
.trip-type-row {
  display: flex;
  gap: 10px;
}

/* 4. Dates */
.dates-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1.5fr; /* spazio extra per checkbox */
  gap: 20px;
  align-items: flex-end;
}

.custom-checkbox {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-size: 0.9rem;
  color: #333;
  user-select: none;
  padding-bottom: 10px;
}

.custom-checkbox input {
  display: none;
}

.checkmark {
  height: 18px;
  width: 18px;
  background-color: white;
  border: 1px solid #999;
  margin-right: 10px;
  position: relative;
}

.custom-checkbox input:checked ~ .checkmark {
  background-color: #002F6C;
  border-color: #002F6C;
}

.checkmark:after {
  content: "";
  position: absolute;
  display: none;
  left: 6px;
  top: 2px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.custom-checkbox input:checked ~ .checkmark:after {
  display: block;
}

/* 5. Passengers & Class Row */
.passengers-class-row {
  display: flex;
  gap: 40px;
  align-items: flex-end;
}

.passenger-wrapper {
  position: relative;
  width: 40%;
}

.pointer-input {
  cursor: pointer;
}

/* Modal Overlay */
.passenger-modal {
  position: absolute;
  top: 100%;
  left: 0;
  width: 300px;
  background: white;
  border: 1px solid #ccc;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
  padding: 20px;
  z-index: 100;
  margin-top: 5px;
}

.modal-header {
  font-weight: bold;
  background-color: #333;
  color: white;
  padding: 10px;
  margin: -20px -20px 15px -20px;
  text-align: center;
}

.counter-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.counter-row small {
  color: #888;
}

.controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.controls button {
  width: 30px;
  height: 30px;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  font-weight: bold;
}

.controls button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.modal-ok-btn {
  width: 100%;
  background-color: #002F6C;
  color: white;
  border: none;
  padding: 8px;
  cursor: pointer;
  margin-top: 10px;
}

.class-selector {
  display: flex;
  gap: 0; 
}

/* Per i bottoni classe che sono attaccati o separati?
   Specifica dice "3 bottoni rettangolari", uso gap piccolo per estetica */
.class-selector {
  display: flex;
  gap: 10px;
}

/* 7. Footer */
.form-footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: 1rem;
}

.footer-left {
  width: 50%;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.promo-input {
  width: 80%;
}

.help-link {
  font-size: 0.85rem;
  color: #002F6C;
  text-decoration: underline;
  cursor: pointer;
}

.search-btn {
  background-color: #E3000F;
  color: white;
  border: none;
  padding: 15px 40px;
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.2s;
}

.search-btn:hover {
  background-color: #c2000d;
}
</style>