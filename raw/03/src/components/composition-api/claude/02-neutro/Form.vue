<!-- Form.vue - Single File Component Vue 3 Composition API -->
<template>
  <div class="page-container">
    <div class="form-card">
      <!-- Header Tabs -->
      <div class="tabs-header">
        <div class="tab active">Prenota un volo</div>
        <div class="tab disabled">Accedi alle mie prenotazioni</div>
        <div class="tab disabled">Check-in</div>
        <div class="tab disabled">Stato del volo</div>
      </div>

      <!-- Tratta: Partenza/Destinazione -->
      <div class="route-section">
        <div class="input-wrapper">
          <input 
            v-model="departure" 
            type="text" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="plane-icon">✈</span>
        </div>

        <button class="swap-button" @click="swapCities">⇄</button>

        <div class="input-wrapper">
          <input 
            v-model="destination" 
            type="text" 
            placeholder="Città/Aeroporto"
            class="underline-input"
          />
          <span class="plane-icon">✈</span>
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
          ⇶ Multidestinazione
        </button>
      </div>

      <!-- Date e Checkbox -->
      <div class="dates-section">
        <div class="dates-inputs">
          <div class="input-wrapper">
            <input 
              v-model="departureDate" 
              type="date" 
              class="underline-input date-input"
              placeholder="Data Partenza"
            />
            <label v-if="!departureDate" class="date-label">Data Partenza</label>
          </div>

          <div v-if="tripType === 'roundtrip'" class="input-wrapper">
            <input 
              v-model="returnDate" 
              type="date" 
              class="underline-input date-input"
              :min="departureDate"
              placeholder="Data Ritorno"
            />
            <label v-if="!returnDate" class="date-label">Data Ritorno</label>
          </div>
        </div>

        <div class="checkbox-wrapper">
          <input 
            type="checkbox" 
            id="flexible-dates" 
            v-model="flexibleDates"
          />
          <label for="flexible-dates">
            Date di viaggio flessibili (+ / - {{ tripType === 'oneway' ? '7' : '3' }} giorni)
          </label>
        </div>
      </div>

      <!-- Selettore Passeggeri -->
      <div class="passengers-section">
        <div class="input-wrapper passengers-input-wrapper" style="width: 40%;">
          <input 
            type="text" 
            :value="passengersLabel" 
            readonly
            @click="showPassengersPanel = !showPassengersPanel"
            class="underline-input clickable"
            placeholder="Passeggeri"
          />
        </div>

        <!-- Pannello Passeggeri -->
        <div v-if="showPassengersPanel" class="passengers-panel">
          <div class="panel-header">Who is flying?</div>
          
          <div class="passenger-row">
            <span>Adulti</span>
            <div class="counter">
              <button @click="decrementAdults" :disabled="passengers.adults <= 1">-</button>
              <span>{{ passengers.adults }}</span>
              <button @click="incrementAdults" :disabled="passengers.adults >= 4">+</button>
            </div>
          </div>

          <div class="passenger-row">
            <span>Bambini</span>
            <div class="counter">
              <button @click="decrementChildren" :disabled="passengers.children <= 0">-</button>
              <span>{{ passengers.children }}</span>
              <button @click="incrementChildren" :disabled="passengers.children >= 3">+</button>
            </div>
          </div>

          <div class="passenger-row">
            <span>Neonati</span>
            <div class="counter">
              <button @click="decrementInfants" :disabled="passengers.infants <= 0">-</button>
              <span>{{ passengers.infants }}</span>
              <button @click="incrementInfants" :disabled="passengers.infants >= 3">+</button>
            </div>
          </div>

          <button class="ok-button" @click="showPassengersPanel = false">OK</button>
        </div>
      </div>

      <!-- Classe di Viaggio -->
      <div class="travel-class-section">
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

      <!-- Footer: Codice promozionale e Submit -->
      <div class="footer-section">
        <div class="promo-wrapper">
          <div class="input-wrapper" style="width: 100%;">
            <input 
              v-model="promoCode" 
              type="text" 
              placeholder="Codice promozionale"
              class="underline-input"
            />
            <span class="promo-icon">%</span>
          </div>
        </div>

        <button class="submit-button">Cerca Voli</button>
      </div>

      <!-- Link di aiuto -->
      <div class="help-link">
        <a href="#">Procedura guidata e domande frequenti</a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue';

// Dati reattivi
const departure = ref('');
const destination = ref('');
const tripType = ref('roundtrip'); // 'roundtrip', 'oneway'
const departureDate = ref('');
const returnDate = ref('');
const flexibleDates = ref(false);
const promoCode = ref('');
const travelClass = ref('economy'); // 'economy', 'business', 'first'
const showPassengersPanel = ref(false);

const passengers = ref({
  adults: 1,
  children: 0,
  infants: 0
});

// Funzioni per swap città
const swapCities = () => {
  const temp = departure.value;
  departure.value = destination.value;
  destination.value = temp;
};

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

// Label dinamica passeggeri
const passengersLabel = computed(() => {
  const { adults, children, infants } = passengers.value;
  const parts = [];
  if (adults > 0) parts.push(`${adults} Adult${adults > 1 ? 'i' : 'o'}`);
  if (children > 0) parts.push(`${children} Bambin${children > 1 ? 'i' : 'o'}`);
  if (infants > 0) parts.push(`${infants} Neonat${infants > 1 ? 'i' : 'o'}`);
  return parts.join(', ') || 'Passeggeri';
});

// Validazione Date: Ritorno non può essere prima di Partenza
watch([departureDate, returnDate], () => {
  if (departureDate.value && returnDate.value) {
    if (new Date(returnDate.value) < new Date(departureDate.value)) {
      returnDate.value = departureDate.value;
    }
  }
});
</script>

<style scoped>
/* Reset e base */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* Contenitore pagina */
.page-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  padding: 2rem;
}

/* Card Form */
.form-card {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  width: 100%;
  padding: 3rem;
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  position: relative;
}

/* Header Tabs */
.tabs-header {
  display: flex;
  gap: 2rem;
  border-bottom: 1px solid #e0e0e0;
  margin-bottom: 2rem;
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
  border-bottom: 2px solid #E3000F;
}

.tab.disabled {
  color: #999;
  cursor: not-allowed;
}

/* Tratta */
.route-section {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.input-wrapper {
  position: relative;
  flex: 1;
}

.underline-input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 0.75rem 2rem 0.75rem 0.5rem;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

.underline-input:focus {
  border-bottom-color: #002F6C;
}

.underline-input.clickable {
  cursor: pointer;
}

.plane-icon {
  position: absolute;
  right: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  color: #666;
  font-size: 1.2rem;
}

.promo-icon {
  position: absolute;
  right: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  color: #E3000F;
  font-size: 1.5rem;
  font-weight: bold;
}

.swap-button {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  cursor: pointer;
  font-size: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  flex-shrink: 0;
}

.swap-button:hover {
  background: #f5f5f5;
  transform: rotate(180deg);
}

/* Tipo Viaggio */
.trip-type-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.trip-button {
  flex: 1;
  padding: 0.75rem 1.5rem;
  border: 1px solid #ddd;
  background: white;
  cursor: pointer;
  font-size: 0.95rem;
  border-radius: 4px;
  transition: all 0.3s;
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

.trip-button:not(.active):not(.disabled):hover {
  background: #f5f5f5;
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
  gap: 1.5rem;
  flex: 1;
}

.date-input {
  padding-right: 0.5rem;
}

.date-label {
  position: absolute;
  left: 0.5rem;
  top: 50%;
  transform: translateY(-50%);
  color: #999;
  pointer-events: none;
  font-size: 1rem;
}

.date-input:focus + .date-label,
.date-input:not([value=""]) + .date-label {
  display: none;
}

.checkbox-wrapper {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  white-space: nowrap;
}

.checkbox-wrapper input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.checkbox-wrapper label {
  font-size: 0.9rem;
  cursor: pointer;
}

/* Selettore Passeggeri */
.passengers-section {
  margin-bottom: 2rem;
  position: relative;
}

.passengers-input-wrapper {
  max-width: 400px;
}

.passengers-panel {
  position: absolute;
  right: -20px;
  top: 0;
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 1.5rem;
  min-width: 300px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  z-index: 100;
}

.panel-header {
  background: #002F6C;
  color: white;
  padding: 1rem;
  margin: -1.5rem -1.5rem 1rem;
  border-radius: 8px 8px 0 0;
  font-weight: bold;
}

.passenger-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
  border-bottom: 1px solid #eee;
}

.passenger-row:last-of-type {
  border-bottom: none;
}

.counter {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.counter button {
  width: 32px;
  height: 32px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.3s;
}

.counter button:hover:not(:disabled) {
  background: #f5f5f5;
}

.counter button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.ok-button {
  width: 100%;
  padding: 0.75rem;
  background: #002F6C;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  margin-top: 1rem;
  transition: background 0.3s;
}

.ok-button:hover {
  background: #001f4d;
}

/* Classe di Viaggio */
.travel-class-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.class-button {
  flex: 1;
  padding: 0.75rem 1.5rem;
  border: 1px solid #ddd;
  background: white;
  cursor: pointer;
  font-size: 0.95rem;
  border-radius: 4px;
  transition: all 0.3s;
}

.class-button.active {
  background: #002F6C;
  color: white;
  border: none;
}

.class-button:not(.active):hover {
  background: #f5f5f5;
}

/* Footer */
.footer-section {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 2rem;
  margin-bottom: 1rem;
}

.promo-wrapper {
  width: 40%;
}

.submit-button {
  padding: 0.9rem 3rem;
  background: #E3000F;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
  white-space: nowrap;
}

.submit-button:hover {
  background: #c00000;
}

/* Help Link */
.help-link {
  text-align: left;
  margin-top: 0.5rem;
}

.help-link a {
  color: #002F6C;
  text-decoration: none;
  font-size: 0.9rem;
}

.help-link a:hover {
  text-decoration: underline;
}

/* Responsive */
@media (max-width: 1024px) {
  .form-card {
    min-width: auto;
    padding: 2rem;
  }
  
  .route-section {
    flex-direction: column;
  }
  
  .swap-button {
    transform: rotate(90deg);
  }
}
</style>