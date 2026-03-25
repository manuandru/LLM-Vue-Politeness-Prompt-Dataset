<script setup>
import { ref, computed, reactive, watch } from 'vue';

// --- STATO DEL FORM ---

// 1. Tipo Viaggio
const tripType = ref('roundtrip'); // 'roundtrip', 'oneway', 'multicity'

// 2. Tratta
const locations = reactive({
  origin: '',
  destination: ''
});

// 3. Date
const dates = reactive({
  departure: '',
  return: ''
});

// Gestione visualizzazione placeholder date
const dateInputType = reactive({
  departure: 'text',
  return: 'text'
});

// 4. Passeggeri
const showPassengerModal = ref(false);
const passengers = reactive({
  adults: 1,
  children: 0,
  infants: 0
});

// 5. Classe
const travelClass = ref('economy'); // 'economy', 'business', 'first'

// 6. Codice Promo
const promoCode = ref('');

// --- LOGICA ---

// Swap Locations
const swapLocations = () => {
  const temp = locations.origin;
  locations.origin = locations.destination;
  locations.destination = temp;
};

// Logica Date
watch(() => dates.departure, (newVal) => {
  if (tripType.value === 'roundtrip' && dates.return && newVal > dates.return) {
    dates.return = newVal; // Se partenza è dopo il ritorno, allinea il ritorno
  }
});

watch(() => tripType.value, (newVal) => {
  if (newVal === 'oneway') {
    dates.return = ''; // Resetta ritorno se solo andata
  }
});

// Label dinamica Checkbox
const flexibleLabel = computed(() => {
  return tripType.value === 'oneway' 
    ? 'Date di viaggio flessibili (+ / - 7 giorni)' 
    : 'Date di viaggio flessibili (+ / - 3 giorni)';
});

// Logica Passeggeri
const passengerSummary = computed(() => {
  const total = passengers.adults + passengers.children + passengers.infants;
  const parts = [];
  if (passengers.adults > 0) parts.push(`${passengers.adults} Adulti`);
  if (passengers.children > 0) parts.push(`${passengers.children} Bambini`);
  if (passengers.infants > 0) parts.push(`${passengers.infants} Neonati`);
  
  // Se troppo lungo, mostra solo il totale
  if (parts.join(', ').length > 25) return `${total} Passeggeri`;
  return parts.join(', ');
});

const updatePassenger = (type, operation) => {
  const current = passengers[type];
  const limits = {
    adults: { min: 1, max: 4 },
    children: { min: 0, max: 3 },
    infants: { min: 0, max: 3 }
  };

  if (operation === 'inc' && current < limits[type].max) {
    passengers[type]++;
  } else if (operation === 'dec' && current > limits[type].min) {
    passengers[type]--;
  }
};

const togglePassengerModal = () => {
  showPassengerModal.value = !showPassengerModal.value;
};

// Funzione Submit (Mock)
const searchFlights = () => {
  console.log('Ricerca avviata con:', {
    tripType: tripType.value,
    locations,
    dates,
    passengers,
    travelClass: travelClass.value,
    promoCode: promoCode.value
  });
  alert("Ricerca voli avviata! (Controlla la console)");
};

</script>

<template>
  <div class="page-container">
    <div class="card-container">
      
      <div class="tabs-header">
        <div class="tab active">Prenota un volo</div>
        <div class="tab disabled">Accedi alle mie prenotazioni</div>
        <div class="tab disabled">Check-in</div>
        <div class="tab disabled">Stato del volo</div>
      </div>

      <div class="form-body">

        <div class="row route-row">
          <div class="input-group icon-right">
            <input type="text" v-model="locations.origin" placeholder="Città o Aeroporto" />
            <span class="icon-plane">✈</span>
            <label>Da</label>
          </div>

          <button class="swap-btn" @click="swapLocations" title="Inverti destinazioni">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M7 16V4M7 4L3 8M7 4L11 8M17 8V20M17 20L21 16M17 20L13 16" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>

          <div class="input-group icon-right">
            <input type="text" v-model="locations.destination" placeholder="Città o Aeroporto" />
            <span class="icon-plane">✈</span>
            <label>A</label>
          </div>
        </div>

        <div class="row trip-type-row">
          <div class="btn-group">
            <button 
              :class="['type-btn', { active: tripType === 'roundtrip' }]" 
              @click="tripType = 'roundtrip'"
            >
              ⇄ Andata e ritorno
            </button>
            <button 
              :class="['type-btn', { active: tripType === 'oneway' }]" 
              @click="tripType = 'oneway'"
            >
              → Andata
            </button>
            <button 
              class="type-btn disabled" 
              disabled
            >
              ⇶ Multidestinazione
            </button>
          </div>
        </div>

        <div class="row dates-row">
          <div class="input-group">
            <input 
              :type="dateInputType.departure" 
              v-model="dates.departure" 
              placeholder="Data Partenza"
              @focus="dateInputType.departure = 'date'"
              @blur="!dates.departure && (dateInputType.departure = 'text')"
            />
            <label>Partenza</label>
          </div>

          <div class="input-group" v-if="tripType === 'roundtrip'">
            <input 
              :type="dateInputType.return" 
              v-model="dates.return" 
              :min="dates.departure"
              placeholder="Data Ritorno"
              @focus="dateInputType.return = 'date'"
              @blur="!dates.return && (dateInputType.return = 'text')"
            />
            <label>Ritorno</label>
          </div>

          <div class="checkbox-group">
            <label class="checkbox-container">
              <input type="checkbox" />
              <span class="checkmark"></span>
              <span class="checkbox-text">{{ flexibleLabel }}</span>
            </label>
          </div>
        </div>

        <div class="row passengers-class-row">
          
          <div class="input-group passenger-wrapper">
            <input 
              type="text" 
              readonly 
              :value="passengerSummary" 
              @click="togglePassengerModal"
              class="passenger-input"
            />
            <label>Passeggeri</label>
            <span class="dropdown-arrow">▼</span>

            <div class="passenger-modal" v-if="showPassengerModal">
              <div class="modal-header">Who is flying?</div>
              
              <div class="counter-row">
                <span>Adulti</span>
                <div class="controls">
                  <button @click="updatePassenger('adults', 'dec')" :disabled="passengers.adults <= 1">-</button>
                  <span class="count">{{ passengers.adults }}</span>
                  <button @click="updatePassenger('adults', 'inc')" :disabled="passengers.adults >= 4">+</button>
                </div>
              </div>

              <div class="counter-row">
                <span>Bambini</span>
                <div class="controls">
                  <button @click="updatePassenger('children', 'dec')" :disabled="passengers.children <= 0">-</button>
                  <span class="count">{{ passengers.children }}</span>
                  <button @click="updatePassenger('children', 'inc')" :disabled="passengers.children >= 3">+</button>
                </div>
              </div>

              <div class="counter-row">
                <span>Neonati</span>
                <div class="controls">
                  <button @click="updatePassenger('infants', 'dec')" :disabled="passengers.infants <= 0">-</button>
                  <span class="count">{{ passengers.infants }}</span>
                  <button @click="updatePassenger('infants', 'inc')" :disabled="passengers.infants >= 3">+</button>
                </div>
              </div>

              <button class="modal-ok-btn" @click="showPassengerModal = false">OK</button>
            </div>
          </div>

          <div class="btn-group class-group">
            <button 
              v-for="c in ['economy', 'business', 'first']" 
              :key="c"
              :class="['type-btn', { active: travelClass === c }]" 
              @click="travelClass = c"
            >
              {{ c.charAt(0).toUpperCase() + c.slice(1) }}
            </button>
          </div>
        </div>

        <div class="footer-row">
          <div class="footer-left">
            <div class="input-group">
              <input type="text" v-model="promoCode" placeholder="Codice promozionale" />
              <span class="icon-promo">%</span>
            </div>
            <a href="#" class="help-link">Procedura guidata e domande frequenti</a>
          </div>

          <div class="footer-right">
            <button class="search-btn" @click="searchFlights">
              Cerca Voli
            </button>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<style scoped>
/* RESET & BASE */
* {
  box-sizing: border-box;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

/* LAYOUT PAGINA */
.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-color: #333333; /* Sfondo scuro */
  padding: 20px;
}

/* CARD CONTENITORE */
.card-container {
  background: white;
  min-width: 900px;
  max-width: 1000px;
  width: 100%;
  padding: 3rem;
  border-radius: 8px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.3);
}

/* 1. TABS HEADER */
.tabs-header {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  border-bottom: 1px solid #eee;
}

.tab {
  padding-bottom: 10px;
  cursor: pointer;
  font-size: 1rem;
}

.tab.active {
  font-weight: bold;
  color: #000;
  border-bottom: 3px solid #E3000F; /* Rosso */
}

.tab.disabled {
  color: #999;
  cursor: default;
}

/* STILI GENERALI INPUT (Underline Style) */
.input-group {
  position: relative;
  width: 100%;
  padding-top: 10px; /* Spazio per la label flottante se si volesse implementare, qui per aria */
}

.input-group input {
  width: 100%;
  border: none;
  border-bottom: 1px solid #ccc;
  padding: 10px 0;
  font-size: 1.1rem;
  outline: none;
  background: transparent;
  color: #333;
  transition: border-color 0.3s;
}

.input-group input:focus {
  border-bottom-color: #002F6C;
}

/* Label statica sopra o placeholder-like */
.input-group label {
  position: absolute;
  top: -5px;
  left: 0;
  font-size: 0.75rem;
  color: #666;
  text-transform: uppercase;
  font-weight: 600;
}

/* Icone dentro input */
.icon-right {
  position: relative;
}
.icon-plane, .icon-promo, .dropdown-arrow {
  position: absolute;
  right: 5px;
  bottom: 10px;
  color: #666;
  font-size: 1.2rem;
  pointer-events: none;
}
.dropdown-arrow {
  font-size: 0.8rem;
  bottom: 15px;
}

/* ROW UTILS */
.row {
  margin-bottom: 2rem;
  display: flex;
  align-items: flex-end;
}

/* 2. ROUTE ROW */
.route-row {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
}

.swap-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  flex-shrink: 0;
  color: #002F6C;
  margin: 0 10px 5px 10px; /* Align visualmente con input bottom */
  transition: transform 0.2s;
}
.swap-btn:hover {
  background-color: #f0f0f0;
  transform: rotate(180deg);
}

/* 3. BUTTON GROUPS (Trip Type & Class) */
.trip-type-row {
  justify-content: flex-start;
}

.btn-group {
  display: flex;
  gap: 0; 
}

.type-btn {
  padding: 10px 20px;
  border: 1px solid #ccc;
  background: white;
  color: #333;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.2s;
}

.type-btn:first-child {
  border-top-left-radius: 4px;
  border-bottom-left-radius: 4px;
}
.type-btn:last-child {
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
}
.type-btn:not(:last-child) {
  border-right: none; 
}

.type-btn.active {
  background-color: #002F6C; /* Blu Scuro */
  color: white;
  border-color: #002F6C;
}

.type-btn.disabled {
  background-color: #f9f9f9;
  color: #aaa;
  cursor: not-allowed;
}

/* 4. DATES GRID */
.dates-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1.5fr; /* Partenza, Ritorno, Checkbox */
  gap: 2rem;
  align-items: center;
}

/* Checkbox Style */
.checkbox-group {
  display: flex;
  justify-content: flex-end; /* Allinea a destra */
  align-items: center;
  height: 100%;
  padding-bottom: 5px;
}

.checkbox-container {
  display: block;
  position: relative;
  padding-left: 30px;
  cursor: pointer;
  font-size: 0.95rem;
  user-select: none;
  color: #333;
}

.checkbox-container input {
  position: absolute;
  opacity: 0;
  cursor: pointer;
  height: 0;
  width: 0;
}

.checkmark {
  position: absolute;
  top: 0;
  left: 0;
  height: 20px;
  width: 20px;
  background-color: #fff;
  border: 1px solid #999;
  border-radius: 3px;
}

.checkbox-container:hover input ~ .checkmark {
  background-color: #eee;
}

.checkbox-container input:checked ~ .checkmark {
  background-color: #002F6C;
  border-color: #002F6C;
}

.checkmark:after {
  content: "";
  position: absolute;
  display: none;
}

.checkbox-container input:checked ~ .checkmark:after {
  display: block;
}

.checkbox-container .checkmark:after {
  left: 7px;
  top: 3px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

/* 5. PASSENGERS & CLASS */
.passengers-class-row {
  display: flex;
  justify-content: flex-start;
  gap: 3rem;
  position: relative; /* Per contesto posizionamento modale se necessario */
}

.passenger-wrapper {
  width: 40%;
  position: relative;
}

.passenger-input {
  cursor: pointer;
}

.class-group {
  flex-grow: 1;
  justify-content: flex-start;
  align-items: flex-end;
  padding-bottom: 5px;
}

/* MODALE PASSEGGERI */
.passenger-modal {
  position: absolute;
  top: 0;
  left: 105%; /* A destra del contenitore input */
  width: 300px;
  background: white;
  border: 1px solid #ddd;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
  padding: 1rem;
  z-index: 100;
  border-radius: 4px;
}

/* Triangolo/Freccia laterale per il modale */
.passenger-modal::before {
  content: '';
  position: absolute;
  top: 20px;
  left: -10px;
  border-width: 10px 10px 10px 0;
  border-color: transparent white transparent transparent;
  border-style: solid;
}

.modal-header {
  background-color: #333;
  color: white;
  padding: 10px;
  margin: -1rem -1rem 1rem -1rem; /* Full width header */
  font-weight: bold;
  border-top-left-radius: 4px;
  border-top-right-radius: 4px;
}

.counter-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  font-size: 0.95rem;
}

.controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.controls button {
  width: 30px;
  height: 30px;
  background: #f0f0f0;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

.controls button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.count {
  width: 20px;
  text-align: center;
  font-weight: bold;
}

.modal-ok-btn {
  width: 100%;
  padding: 8px;
  background: #002F6C;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 10px;
}

/* 6. FOOTER */
.footer-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: 3rem;
  margin-bottom: 0;
}

.footer-left {
  width: 40%;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.help-link {
  font-size: 0.85rem;
  color: #002F6C;
  text-decoration: none;
  margin-top: 5px;
}
.help-link:hover {
  text-decoration: underline;
}

.footer-right {
  flex-grow: 1;
  display: flex;
  justify-content: flex-end;
}

.search-btn {
  background-color: #E3000F;
  color: white;
  border: none;
  padding: 15px 40px;
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 5px;
  cursor: pointer;
  box-shadow: 0 4px 6px rgba(227, 0, 15, 0.3);
  transition: background 0.2s;
}

.search-btn:hover {
  background-color: #c0000d;
}

</style>