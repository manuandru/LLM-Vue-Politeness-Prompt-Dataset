<template>
  <div class="page-container">
    <div class="form-card">
      <!-- Header Tabs -->
      <div class="tabs">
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

        <button class="swap-button" @click="swapCities">⇄</button>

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

      <!-- Tipo Viaggio -->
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
        <button class="trip-button disabled">
          ⇶ Multidestinazione →
        </button>
      </div>

      <!-- Date e Checkbox -->
      <div class="dates-section">
        <div class="dates-inputs">
          <input 
            v-model="departureDate"
            :type="departureFocused ? 'date' : 'text'"
            :placeholder="departureFocused ? '' : 'Data Partenza'"
            class="underline-input date-input"
            @focus="departureFocused = true"
            @blur="handleDepartureBlur"
          />
          
          <input 
            v-if="tripType === 'roundtrip'"
            v-model="returnDate"
            :type="returnFocused ? 'date' : 'text'"
            :placeholder="returnFocused ? '' : 'Data Ritorno'"
            class="underline-input date-input"
            @focus="returnFocused = true"
            @blur="handleReturnBlur"
          />
        </div>

        <div class="checkbox-container">
          <label>
            <input type="checkbox" v-model="flexibleDates" />
            Date di viaggio flessibili {{ tripType === 'oneway' ? '(+ / - 7 giorni)' : '(+ / - 3 giorni)' }}
          </label>
        </div>
      </div>

      <!-- Selettore Passeggeri -->
      <div class="passenger-section">
        <div class="input-with-icon passenger-input-wrapper">
          <input 
            :value="passengerSummary"
            type="text" 
            readonly
            class="underline-input passenger-input"
            @click="showPassengerModal = true"
          />
        </div>

        <!-- Modale Passeggeri -->
        <div v-if="showPassengerModal" class="passenger-modal">
          <div class="modal-header">Who is flying?</div>
          
          <div class="passenger-row">
            <span>Adulti</span>
            <div class="counter">
              <button @click="decrementPassenger('adults')" :disabled="passengers.adults <= 1">-</button>
              <span>{{ passengers.adults }}</span>
              <button @click="incrementPassenger('adults')" :disabled="passengers.adults >= 4">+</button>
            </div>
          </div>

          <div class="passenger-row">
            <span>Bambini</span>
            <div class="counter">
              <button @click="decrementPassenger('children')" :disabled="passengers.children <= 0">-</button>
              <span>{{ passengers.children }}</span>
              <button @click="incrementPassenger('children')" :disabled="passengers.children >= 3">+</button>
            </div>
          </div>

          <div class="passenger-row">
            <span>Neonati</span>
            <div class="counter">
              <button @click="decrementPassenger('infants')" :disabled="passengers.infants <= 0">-</button>
              <span>{{ passengers.infants }}</span>
              <button @click="incrementPassenger('infants')" :disabled="passengers.infants >= 3">+</button>
            </div>
          </div>

          <button class="modal-ok" @click="showPassengerModal = false">OK</button>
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
        <div class="footer-content">
          <div class="input-with-icon promo-input-wrapper">
            <input 
              v-model="promoCode"
              type="text" 
              placeholder="Codice promozionale"
              class="underline-input promo-input"
            />
            <span class="icon">%</span>
          </div>

          <button class="search-button">Cerca Voli</button>
        </div>
        
        <a href="#" class="help-link">Procedura guidata e domande frequenti</a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue';

// Stato Tratta
const departure = ref('');
const destination = ref('');

// Funzione swap città
const swapCities = () => {
  const temp = departure.value;
  departure.value = destination.value;
  destination.value = temp;
};

// Tipo viaggio
const tripType = ref('roundtrip');

// Date
const departureDate = ref('');
const returnDate = ref('');
const departureFocused = ref(false);
const returnFocused = ref(false);
const flexibleDates = ref(false);

// Gestione blur per mantenere il placeholder
const handleDepartureBlur = () => {
  if (!departureDate.value) {
    departureFocused.value = false;
  }
};

const handleReturnBlur = () => {
  if (!returnDate.value) {
    returnFocused.value = false;
  }
};

// Validazione date: se partenza > ritorno, aggiorna ritorno
watch([departureDate, returnDate], () => {
  if (departureDate.value && returnDate.value && departureDate.value > returnDate.value) {
    returnDate.value = departureDate.value;
  }
});

// Passeggeri
const passengers = ref({
  adults: 1,
  children: 0,
  infants: 0
});

const showPassengerModal = ref(false);

// Riepilogo passeggeri
const passengerSummary = computed(() => {
  const parts = [];
  if (passengers.value.adults > 0) parts.push(`${passengers.value.adults} Adulti`);
  if (passengers.value.children > 0) parts.push(`${passengers.value.children} Bambini`);
  if (passengers.value.infants > 0) parts.push(`${passengers.value.infants} Neonati`);
  return parts.join(', ');
});

// Incrementa/Decrementa passeggeri
const incrementPassenger = (type) => {
  passengers.value[type]++;
};

const decrementPassenger = (type) => {
  passengers.value[type]--;
};

// Classe viaggio
const travelClass = ref('economy');

// Codice promozionale
const promoCode = ref('');
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.page-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  font-family: Arial, sans-serif;
}

.form-card {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  padding: 2.5rem;
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

/* Tabs Header */
.tabs {
  display: flex;
  gap: 2rem;
  margin-bottom: 2rem;
  border-bottom: 1px solid #e0e0e0;
}

.tab {
  padding: 1rem 0;
  cursor: default;
  position: relative;
  color: #999;
}

.tab.active {
  font-weight: bold;
  color: #000;
  border-bottom: 2px solid #E3000F;
}

.tab.disabled {
  pointer-events: none;
}

/* Tratta: Partenza/Destinazione */
.route-section {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.input-with-icon {
  flex: 1;
  position: relative;
}

.underline-input {
  width: 100%;
  padding: 0.75rem 2.5rem 0.75rem 0;
  border: none;
  border-bottom: 1px solid #ccc;
  font-size: 1rem;
  outline: none;
}

.underline-input:focus {
  border-bottom-color: #002F6C;
}

.input-with-icon .icon {
  position: absolute;
  right: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  color: #666;
  font-size: 1.2rem;
}

.swap-button {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  font-size: 1.5rem;
  cursor: pointer;
  transition: all 0.3s;
}

.swap-button:hover {
  background: #f5f5f5;
  border-color: #002F6C;
}

/* Tipo Viaggio */
.trip-type-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.trip-button {
  flex: 1;
  padding: 1rem;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.3s;
  border-radius: 4px;
}

.trip-button.active {
  background: #002F6C;
  color: white;
  border: none;
}

.trip-button.disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

.trip-button:not(.active):not(.disabled):hover {
  border-color: #002F6C;
}

/* Date e Checkbox */
.dates-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 2rem;
  margin-bottom: 2rem;
}

.dates-inputs {
  display: flex;
  gap: 2rem;
  flex: 1;
}

.date-input {
  flex: 1;
}

.checkbox-container {
  flex-shrink: 0;
}

.checkbox-container label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  cursor: pointer;
}

.checkbox-container input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

/* Selettore Passeggeri */
.passenger-section {
  position: relative;
  margin-bottom: 2rem;
}

.passenger-input-wrapper {
  width: 40%;
}

.passenger-input {
  cursor: pointer;
  background: white;
}

.passenger-modal {
  position: absolute;
  right: 0;
  top: 100%;
  margin-top: 0.5rem;
  background: white;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 100;
  min-width: 300px;
}

.modal-header {
  background: #333;
  color: white;
  padding: 1rem;
  margin: -1.5rem -1.5rem 1rem -1.5rem;
  border-radius: 8px 8px 0 0;
  font-weight: bold;
}

.passenger-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  font-size: 0.95rem;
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
  cursor: pointer;
  border-radius: 4px;
  font-size: 1.2rem;
  transition: all 0.3s;
}

.counter button:hover:not(:disabled) {
  background: #002F6C;
  color: white;
  border-color: #002F6C;
}

.counter button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.modal-ok {
  width: 100%;
  padding: 0.75rem;
  background: #002F6C;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  margin-top: 1rem;
}

.modal-ok:hover {
  background: #001f4d;
}

/* Classe di Viaggio */
.class-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.class-button {
  flex: 1;
  padding: 1rem;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.3s;
  border-radius: 4px;
}

.class-button.active {
  background: #002F6C;
  color: white;
  border: none;
}

.class-button:not(.active):hover {
  border-color: #002F6C;
}

/* Footer */
.footer-section {
  margin-top: 2.5rem;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 2rem;
  margin-bottom: 1rem;
}

.promo-input-wrapper {
  width: 40%;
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
  transition: all 0.3s;
}

.search-button:hover {
  background: #c20000;
}

.help-link {
  color: #002F6C;
  text-decoration: none;
  font-size: 0.9rem;
}

.help-link:hover {
  text-decoration: underline;
}
</style>