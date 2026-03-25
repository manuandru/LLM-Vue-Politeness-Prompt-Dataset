<template>
  <div class="page-container">
    <div class="form-card">
      <!-- Header Tabs -->
      <div class="header-tabs">
        <div class="tab active">Prenota un volo</div>
        <div class="tab disabled">Accedi alle mie prenotazioni</div>
        <div class="tab disabled">Check-in</div>
        <div class="tab disabled">Stato del volo</div>
      </div>

      <!-- Tratta: Partenza/Destinazione -->
      <div class="route-section">
        <div class="input-with-icon">
          <input 
            v-model="departure" 
            type="text" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="icon">✈</span>
        </div>

        <button class="swap-button" @click="swapCities" title="Scambia città">
          ⇄
        </button>

        <div class="input-with-icon">
          <input 
            v-model="destination" 
            type="text" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="icon">✈</span>
        </div>
      </div>

      <!-- Tipo di Viaggio -->
      <div class="trip-type-section">
        <button 
          :class="['trip-button', { active: tripType === 'roundtrip' }]"
          @click="tripType = 'roundtrip'"
        >
          ⇄ Andata e ritorno
        </button>
        <button 
          :class="['trip-button', { active: tripType === 'oneway' }]"
          @click="tripType = 'oneway'"
        >
          → Andata
        </button>
        <button class="trip-button disabled" disabled>
          ⇶ Multidestinazione →
        </button>
      </div>

      <!-- Date e Checkbox -->
      <div class="dates-section">
        <div class="dates-inputs">
          <div class="date-input-wrapper">
            <input 
              v-model="departureDate" 
              type="date" 
              class="underline-input date-input"
              :class="{ 'has-value': departureDate }"
              @change="validateDates"
            />
            <span v-if="!departureDate" class="date-placeholder">Data Partenza</span>
          </div>

          <div v-if="tripType === 'roundtrip'" class="date-input-wrapper">
            <input 
              v-model="returnDate" 
              type="date" 
              class="underline-input date-input"
              :class="{ 'has-value': returnDate, 'error': dateError }"
              :min="departureDate"
              @change="validateDates"
            />
            <span v-if="!returnDate" class="date-placeholder">Data Ritorno</span>
            <span v-if="dateError" class="error-message">{{ dateError }}</span>
          </div>
        </div>

        <div class="flexible-dates">
          <label>
            <input v-model="flexibleDates" type="checkbox" />
            <span>Date di viaggio flessibili (+ / - {{ tripType === 'oneway' ? '7' : '3' }} giorni)</span>
          </label>
        </div>
      </div>

      <!-- Selettore Passeggeri -->
      <div class="passengers-section">
        <div class="input-with-icon passengers-input-wrapper">
          <input 
            type="text" 
            :value="passengersDisplay"
            class="underline-input"
            readonly
            @click="showPassengersModal = !showPassengersModal"
            style="cursor: pointer;"
          />
          <span class="icon">👤</span>
        </div>

        <!-- Modal Passeggeri -->
        <div v-if="showPassengersModal" class="passengers-modal">
          <div class="modal-header">Who is flying?</div>
          
          <div class="passenger-row">
            <span class="passenger-label">Adulti (12+)</span>
            <div class="counter">
              <button @click="decrementAdults" :disabled="passengers.adults <= 1">−</button>
              <span>{{ passengers.adults }}</span>
              <button @click="incrementAdults" :disabled="passengers.adults >= 4">+</button>
            </div>
          </div>

          <div class="passenger-row">
            <span class="passenger-label">Bambini (2-11)</span>
            <div class="counter">
              <button @click="decrementChildren" :disabled="passengers.children <= 0">−</button>
              <span>{{ passengers.children }}</span>
              <button @click="incrementChildren" :disabled="passengers.children >= 3">+</button>
            </div>
          </div>

          <div class="passenger-row">
            <span class="passenger-label">Neonati (0-23m)</span>
            <div class="counter">
              <button @click="decrementInfants" :disabled="passengers.infants <= 0">−</button>
              <span>{{ passengers.infants }}</span>
              <button @click="incrementInfants" :disabled="passengers.infants >= 3">+</button>
            </div>
          </div>

          <button class="modal-ok-button" @click="showPassengersModal = false">OK</button>
        </div>
      </div>

      <!-- Classe di Viaggio -->
      <div class="class-section">
        <button 
          :class="['class-button', { active: travelClass === 'economy' }]"
          @click="travelClass = 'economy'"
        >
          Economy
        </button>
        <button 
          :class="['class-button', { active: travelClass === 'business' }]"
          @click="travelClass = 'business'"
        >
          Business
        </button>
        <button 
          :class="['class-button', { active: travelClass === 'first' }]"
          @click="travelClass = 'first'"
        >
          Prima
        </button>
      </div>

      <!-- Footer -->
      <div class="footer-section">
        <div class="promo-code-wrapper">
          <div class="input-with-icon">
            <input 
              v-model="promoCode" 
              type="text" 
              placeholder="Codice promozionale"
              class="underline-input"
            />
            <span class="icon">%</span>
          </div>
        </div>

        <button class="search-button" @click="searchFlights">
          Cerca Voli
        </button>
      </div>

      <div class="help-link">
        <a href="#" @click.prevent>Procedura guidata e domande frequenti</a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Stato del form
const departure = ref('');
const destination = ref('');
const tripType = ref('roundtrip'); // 'roundtrip', 'oneway', 'multi'
const departureDate = ref('');
const returnDate = ref('');
const flexibleDates = ref(false);
const dateError = ref('');
const travelClass = ref('economy');
const promoCode = ref('');
const showPassengersModal = ref(false);

// Passeggeri
const passengers = ref({
  adults: 1,
  children: 0,
  infants: 0
});

// Computed per il display dei passeggeri
const passengersDisplay = computed(() => {
  const total = passengers.value.adults + passengers.value.children + passengers.value.infants;
  const parts = [];
  
  if (passengers.value.adults > 0) parts.push(`${passengers.value.adults} Adulto/i`);
  if (passengers.value.children > 0) parts.push(`${passengers.value.children} Bambino/i`);
  if (passengers.value.infants > 0) parts.push(`${passengers.value.infants} Neonato/i`);
  
  return parts.join(', ') || '1 Adulto';
});

// Funzioni per gestire i passeggeri
const incrementAdults = () => {
  if (passengers.value.adults < 4) passengers.value.adults++;
};

const decrementAdults = () => {
  if (passengers.value.adults > 1) passengers.value.adults--;
};

const incrementChildren = () => {
  if (passengers.value.children < 3) passengers.value.children++;
};

const decrementChildren = () => {
  if (passengers.value.children > 0) passengers.value.children--;
};

const incrementInfants = () => {
  if (passengers.value.infants < 3) passengers.value.infants++;
};

const decrementInfants = () => {
  if (passengers.value.infants > 0) passengers.value.infants--;
};

// Funzione per scambiare le città
const swapCities = () => {
  const temp = departure.value;
  departure.value = destination.value;
  destination.value = temp;
};

// Validazione date
const validateDates = () => {
  dateError.value = '';
  if (tripType.value === 'roundtrip' && departureDate.value && returnDate.value) {
    if (new Date(returnDate.value) < new Date(departureDate.value)) {
      dateError.value = 'La data di ritorno non può essere antecedente alla partenza';
    }
  }
};

// Funzione di ricerca (placeholder)
const searchFlights = () => {
  console.log('Ricerca voli...', {
    departure: departure.value,
    destination: destination.value,
    tripType: tripType.value,
    departureDate: departureDate.value,
    returnDate: returnDate.value,
    passengers: passengers.value,
    travelClass: travelClass.value,
    promoCode: promoCode.value,
    flexibleDates: flexibleDates.value
  });
  alert('Form inviato! Controlla la console per i dettagli.');
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.page-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  padding: 2rem;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.form-card {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  width: 100%;
  padding: 3rem;
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
  position: relative;
}

/* Header Tabs */
.header-tabs {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  border-bottom: 2px solid #e0e0e0;
  padding-bottom: 0;
}

.tab {
  padding: 0.75rem 0;
  cursor: pointer;
  position: relative;
  font-size: 0.95rem;
}

.tab.active {
  font-weight: bold;
  color: #000;
}

.tab.active::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  right: 0;
  height: 2px;
  background: #E3000F;
}

.tab.disabled {
  color: #999;
  cursor: not-allowed;
}

/* Stile base per input underline */
.underline-input {
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 0.75rem 2.5rem 0.75rem 0.5rem;
  font-size: 1rem;
  outline: none;
  background: transparent;
  width: 100%;
  transition: border-color 0.3s;
}

.underline-input:focus {
  border-bottom-color: #002F6C;
}

.underline-input.error {
  border-bottom-color: #E3000F;
}

.input-with-icon {
  position: relative;
  flex: 1;
}

.input-with-icon .icon {
  position: absolute;
  right: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  color: #666;
  font-size: 1.2rem;
  pointer-events: none;
}

/* Sezione Tratta */
.route-section {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.swap-button {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  border: 2px solid #002F6C;
  background: white;
  color: #002F6C;
  font-size: 1.3rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.3s;
}

.swap-button:hover {
  background: #002F6C;
  color: white;
}

/* Tipo di Viaggio */
.trip-type-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.trip-button {
  flex: 1;
  padding: 0.9rem 1.5rem;
  border: 1px solid #ccc;
  background: white;
  color: #000;
  font-size: 0.95rem;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s;
  font-weight: 500;
}

.trip-button.active {
  background: #002F6C;
  color: white;
  border: none;
}

.trip-button.disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.trip-button:hover:not(.disabled):not(.active) {
  border-color: #002F6C;
}

/* Sezione Date */
.dates-section {
  display: flex;
  align-items: flex-start;
  gap: 2rem;
  margin-bottom: 2rem;
}

.dates-inputs {
  display: flex;
  gap: 2rem;
  flex: 1;
}

.date-input-wrapper {
  flex: 1;
  position: relative;
}

.date-input {
  color: transparent;
}

.date-input.has-value {
  color: #000;
}

.date-input::-webkit-calendar-picker-indicator {
  position: absolute;
  right: 0.5rem;
  cursor: pointer;
  opacity: 0.6;
}

.date-placeholder {
  position: absolute;
  left: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  color: #999;
  pointer-events: none;
  font-size: 1rem;
}

.date-input.has-value + .date-placeholder {
  display: none;
}

.error-message {
  position: absolute;
  bottom: -1.5rem;
  left: 0;
  color: #E3000F;
  font-size: 0.75rem;
}

.flexible-dates {
  display: flex;
  align-items: center;
  white-space: nowrap;
}

.flexible-dates label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  font-size: 0.9rem;
}

.flexible-dates input[type="checkbox"] {
  cursor: pointer;
  width: 18px;
  height: 18px;
}

/* Sezione Passeggeri */
.passengers-section {
  margin-bottom: 2rem;
  position: relative;
}

.passengers-input-wrapper {
  width: 40%;
}

.passengers-modal {
  position: absolute;
  right: 0;
  top: 100%;
  margin-top: 0.5rem;
  background: white;
  border: 1px solid #ccc;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 100;
  min-width: 350px;
  overflow: hidden;
}

.modal-header {
  background: #002F6C;
  color: white;
  padding: 1rem 1.5rem;
  font-weight: bold;
  font-size: 1.1rem;
}

.passenger-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #eee;
}

.passenger-label {
  font-size: 0.95rem;
  color: #333;
}

.counter {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.counter button {
  width: 32px;
  height: 32px;
  border: 1px solid #ccc;
  background: white;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

.counter button:hover:not(:disabled) {
  background: #f0f0f0;
  border-color: #002F6C;
}

.counter button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.counter span {
  min-width: 30px;
  text-align: center;
  font-weight: bold;
}

.modal-ok-button {
  width: 100%;
  padding: 1rem;
  background: #002F6C;
  color: white;
  border: none;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
}

.modal-ok-button:hover {
  background: #001f4d;
}

/* Classe di Viaggio */
.class-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2.5rem;
}

.class-button {
  flex: 1;
  padding: 0.9rem 1.5rem;
  border: 1px solid #ccc;
  background: white;
  color: #000;
  font-size: 0.95rem;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.3s;
  font-weight: 500;
}

.class-button.active {
  background: #002F6C;
  color: white;
  border: none;
}

.class-button:hover:not(.active) {
  border-color: #002F6C;
}

/* Footer */
.footer-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.5rem;
  gap: 2rem;
}

.promo-code-wrapper {
  flex: 0 0 40%;
}

.search-button {
  padding: 1rem 3rem;
  background: #E3000F;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
  white-space: nowrap;
}

.search-button:hover {
  background: #c2000d;
}

.help-link {
  text-align: left;
}

.help-link a {
  color: #002F6C;
  text-decoration: none;
  font-size: 0.9rem;
  border-bottom: 1px solid transparent;
  transition: border-color 0.3s;
}

.help-link a:hover {
  border-bottom-color: #002F6C;
}

/* Responsive adjustments */
@media (max-width: 950px) {
  .form-card {
    min-width: auto;
    padding: 2rem;
  }
  
  .route-section,
  .dates-inputs,
  .trip-type-section,
  .class-section {
    flex-direction: column;
  }
  
  .passengers-input-wrapper {
    width: 100%;
  }
  
  .footer-section {
    flex-direction: column;
    align-items: stretch;
  }
  
  .promo-code-wrapper {
    flex: 1;
  }
}
</style>