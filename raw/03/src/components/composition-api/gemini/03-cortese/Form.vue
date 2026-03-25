<script setup>
import { ref, computed, watch } from 'vue';

// --- STATO DEL FORM ---

// Tratta
const origin = ref('');
const destination = ref('');

// Tipo di Viaggio: 'roundtrip', 'oneway'
const tripType = ref('roundtrip');
const travelClass = ref('economy');

// Date
const departDate = ref('');
const returnDate = ref('');
const isFlexible = ref(false);

// Passeggeri
const showPassengerModal = ref(false);
const passengers = ref({
  adults: 1,
  children: 0,
  infants: 0
});

const limits = {
  adults: { min: 1, max: 4 },
  children: { min: 0, max: 3 },
  infants: { min: 0, max: 3 }
};

// Codice Promo
const promoCode = ref('');

// --- LOGICA E COMPUTED ---

// Scambia origine e destinazione
const swapLocations = () => {
  const temp = origin.value;
  origin.value = destination.value;
  destination.value = temp;
};

// Testo dinamico Checkbox
const flexibleLabel = computed(() => {
  return tripType.value === 'oneway' 
    ? '(+ / - 7 giorni)' 
    : 'Date di viaggio flessibili (+ / - 3 giorni)';
});

// Vincolo data ritorno (non antecedente alla partenza)
const minReturnDate = computed(() => {
  return departDate.value ? departDate.value : null;
});

// Stringa riepilogo passeggeri
const passengerSummary = computed(() => {
  const p = passengers.value;
  let text = `${p.adults} Adulti`;
  if (p.children > 0) text += `, ${p.children} Bambini`;
  if (p.infants > 0) text += `, ${p.infants} Neonati`;
  return text;
});

// Gestione incrementi/decrementi passeggeri
const updatePassenger = (type, delta) => {
  const current = passengers.value[type];
  const newVal = current + delta;
  
  if (newVal >= limits[type].min && newVal <= limits[type].max) {
    passengers.value[type] = newVal;
  }
};

// Reset data ritorno se si passa a "Solo Andata"
watch(tripType, (newVal) => {
  if (newVal === 'oneway') {
    returnDate.value = '';
  }
});

// Funzione placeholder ricerca (solo log)
const handleSearch = () => {
  console.log("Ricerca voli avviata con:", {
    route: `${origin.value} -> ${destination.value}`,
    dates: { start: departDate.value, end: returnDate.value },
    passengers: passengers.value,
    class: travelClass.value,
    flexible: isFlexible.value,
    promo: promoCode.value
  });
  alert("Ricerca avviata! Controlla la console per i dettagli.");
};
</script>

<template>
  <div class="page-container">
    <div class="flight-card">
      
      <nav class="header-tabs">
        <ul>
          <li class="active">Prenota un volo</li>
          <li class="disabled">Accedi alle mie prenotazioni</li>
          <li class="disabled">Check-in</li>
          <li class="disabled">Stato del volo</li>
        </ul>
      </nav>

      <form @submit.prevent="handleSearch" class="search-form">
        
        <div class="row route-row">
          <div class="input-group">
            <input type="text" v-model="origin" placeholder="Città/Aeroporto" class="input-underline" />
            <span class="input-icon">✈</span>
          </div>

          <button type="button" class="swap-btn" @click="swapLocations" title="Scambia destinazioni">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M7 16V4M7 4L3 8M7 4L11 8M17 8V20M17 20L21 16M17 20L13 16" />
            </svg>
          </button>

          <div class="input-group">
            <input type="text" v-model="destination" placeholder="Città/Aeroporto" class="input-underline" />
            <span class="input-icon">✈</span>
          </div>
        </div>

        <div class="row type-row">
          <div class="btn-group">
            <button 
              type="button" 
              :class="['option-btn', { active: tripType === 'roundtrip' }]"
              @click="tripType = 'roundtrip'"
            >
              ⇄ Andata e ritorno
            </button>
            <button 
              type="button" 
              :class="['option-btn', { active: tripType === 'oneway' }]"
              @click="tripType = 'oneway'"
            >
              → Andata
            </button>
            <button type="button" class="option-btn disabled" disabled>
              ⇶ Multidestinazione ->
            </button>
          </div>
        </div>

        <div class="row date-row">
          <div class="date-inputs">
            <div class="input-group date-wrapper">
              <input 
                type="text" 
                onfocus="(this.type='date')" 
                onblur="(this.value ? this.type='date' : this.type='text')" 
                v-model="departDate" 
                placeholder="Data Partenza" 
                class="input-underline"
              />
            </div>
            
            <div class="input-group date-wrapper" v-if="tripType === 'roundtrip'">
              <input 
                type="text" 
                onfocus="(this.type='date')" 
                onblur="(this.value ? this.type='date' : this.type='text')"
                v-model="returnDate" 
                :min="minReturnDate"
                placeholder="Data Ritorno" 
                class="input-underline"
              />
            </div>
          </div>

          <label class="checkbox-container">
            <input type="checkbox" v-model="isFlexible" />
            <span class="checkmark"></span>
            <span class="label-text">{{ flexibleLabel }}</span>
          </label>
        </div>

        <div class="row details-row">
          
          <div class="passenger-container">
            <div class="input-group pointer" @click="showPassengerModal = !showPassengerModal">
              <input 
                type="text" 
                :value="passengerSummary" 
                readonly 
                class="input-underline pointer" 
              />
              <span class="dropdown-arrow">▼</span>
            </div>

            <div v-if="showPassengerModal" class="passenger-modal">
              <div class="modal-header">Who is flying?</div>
              <div class="modal-body">
                <div class="counter-row">
                  <span>Adulti <small>(12+)</small></span>
                  <div class="counter-controls">
                    <button type="button" @click="updatePassenger('adults', -1)" :disabled="passengers.adults <= 1">-</button>
                    <span>{{ passengers.adults }}</span>
                    <button type="button" @click="updatePassenger('adults', 1)" :disabled="passengers.adults >= 4">+</button>
                  </div>
                </div>
                <div class="counter-row">
                  <span>Bambini <small>(2-11)</small></span>
                  <div class="counter-controls">
                    <button type="button" @click="updatePassenger('children', -1)" :disabled="passengers.children <= 0">-</button>
                    <span>{{ passengers.children }}</span>
                    <button type="button" @click="updatePassenger('children', 1)" :disabled="passengers.children >= 3">+</button>
                  </div>
                </div>
                <div class="counter-row">
                  <span>Neonati <small>(0-2)</small></span>
                  <div class="counter-controls">
                    <button type="button" @click="updatePassenger('infants', -1)" :disabled="passengers.infants <= 0">-</button>
                    <span>{{ passengers.infants }}</span>
                    <button type="button" @click="updatePassenger('infants', 1)" :disabled="passengers.infants >= 3">+</button>
                  </div>
                </div>
              </div>
              <div class="modal-footer">
                <button type="button" class="ok-btn" @click="showPassengerModal = false">OK</button>
              </div>
            </div>
          </div>

          <div class="class-group">
            <button 
              type="button" 
              v-for="cls in ['economy', 'business', 'first']" 
              :key="cls"
              :class="['option-btn', { active: travelClass === cls }]"
              @click="travelClass = cls"
            >
              {{ cls.charAt(0).toUpperCase() + cls.slice(1) }}
            </button>
          </div>
        </div>

        <div class="footer">
          <div class="footer-left">
            <div class="input-group promo-group">
              <input type="text" v-model="promoCode" placeholder="Codice promozionale" class="input-underline" />
              <span class="input-icon">%</span>
            </div>
            <a href="#" class="help-link">Procedura guidata e domande frequenti</a>
          </div>

          <div class="footer-right">
            <button type="submit" class="search-btn">Cerca Voli</button>
          </div>
        </div>

      </form>
    </div>
  </div>
</template>

<style scoped>
/* Reset base */
* {
  box-sizing: border-box;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}

/* Layout Pagina - Sfondo Scuro e Centraggio */
.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #333333; /* Grigio scuro/Overlay */
  padding: 20px;
}

/* Card Principale */
.flight-card {
  background: #ffffff;
  width: 100%;
  min-width: 900px;
  max-width: 1000px;
  padding: 3rem;
  border-radius: 4px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.5);
}

/* 1. Header Tabs */
.header-tabs ul {
  list-style: none;
  padding: 0;
  margin: 0 0 2rem 0;
  display: flex;
  gap: 2rem;
  border-bottom: 1px solid #e0e0e0;
}

.header-tabs li {
  padding-bottom: 10px;
  cursor: pointer;
  font-size: 1.1rem;
}

.header-tabs li.active {
  color: #000;
  font-weight: bold;
  border-bottom: 3px solid #E3000F; /* Rosso */
}

.header-tabs li.disabled {
  color: #999;
  cursor: not-allowed;
}

/* Stili Comuni Input */
.input-group {
  position: relative;
  width: 100%;
}

.input-underline {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 10px 30px 10px 0; /* Padding destro per icona */
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
  background: transparent;
  color: #333;
}

.input-underline:focus {
  border-bottom: 2px solid #002F6C;
}

.input-icon {
  position: absolute;
  right: 5px;
  bottom: 10px;
  color: #666;
  font-size: 1.2rem;
}

/* Righe del Form */
.row {
  margin-bottom: 2rem;
  display: flex;
  align-items: center;
}

/* 2. Tratta */
.route-row {
  gap: 1rem;
}

.swap-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  flex-shrink: 0;
  color: #002F6C;
  transition: transform 0.2s;
}

.swap-btn:hover {
  background: #f0f0f0;
  transform: rotate(180deg);
}

/* 3. & 6. Bottoni Selezione (Tipo Viaggio e Classe) */
.btn-group, .class-group {
  display: flex;
  gap: 10px;
}

.option-btn {
  padding: 10px 20px;
  border: 1px solid #ccc;
  background: #fff;
  color: #333;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.3s;
  border-radius: 2px;
}

.option-btn.active {
  background-color: #002F6C; /* Blu Scuro */
  color: #fff;
  border-color: #002F6C;
}

.option-btn.disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background: #f9f9f9;
}

/* 4. Date e Checkbox */
.date-row {
  justify-content: space-between;
}

.date-inputs {
  display: flex;
  gap: 2rem;
  width: 60%;
}

.date-wrapper {
  flex: 1;
}

/* Checkbox Custom */
.checkbox-container {
  display: flex;
  align-items: center;
  cursor: pointer;
  position: relative;
  user-select: none;
}

.checkbox-container input {
  display: none;
}

.checkmark {
  width: 18px;
  height: 18px;
  border: 1px solid #999;
  margin-right: 10px;
  display: inline-block;
  position: relative;
}

.checkbox-container input:checked ~ .checkmark {
  background-color: #002F6C;
  border-color: #002F6C;
}

.checkbox-container input:checked ~ .checkmark::after {
  content: "";
  position: absolute;
  left: 5px;
  top: 1px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.label-text {
  font-size: 0.9rem;
  color: #333;
}

/* 5. Passeggeri */
.details-row {
  justify-content: flex-start;
  gap: 3rem;
  align-items: flex-start; /* Per allineare il popover correttamente */
}

.passenger-container {
  position: relative;
  width: 40%;
}

.pointer {
  cursor: pointer;
}

.dropdown-arrow {
  position: absolute;
  right: 5px;
  bottom: 10px;
  font-size: 0.8rem;
}

/* Modale Passeggeri */
.passenger-modal {
  position: absolute;
  top: 100%;
  right: 0; /* Allineato a destra come richiesto */
  width: 300px;
  background: #fff;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  z-index: 10;
  border: 1px solid #ddd;
  margin-top: 5px;
}

.modal-header {
  background: #333;
  color: #fff;
  padding: 10px 15px;
  font-weight: bold;
}

.modal-body {
  padding: 15px;
}

.counter-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.counter-controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.counter-controls button {
  width: 25px;
  height: 25px;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.counter-controls button:disabled {
  opacity: 0.3;
  cursor: default;
}

.modal-footer {
  padding: 10px;
  border-top: 1px solid #eee;
  text-align: right;
}

.ok-btn {
  background: #002F6C;
  color: #fff;
  border: none;
  padding: 5px 15px;
  cursor: pointer;
}

/* 7. Footer */
.footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end; /* Allinea il link in basso col bottone */
  margin-top: 3rem;
}

.footer-left {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  width: 40%;
}

.help-link {
  color: #666;
  text-decoration: underline;
  font-size: 0.85rem;
}

.search-btn {
  background-color: #E3000F; /* Rosso Brand */
  color: white;
  border: none;
  padding: 15px 40px;
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.search-btn:hover {
  background-color: #c2000d;
}
</style>