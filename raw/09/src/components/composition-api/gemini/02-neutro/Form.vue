<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

// --- STATO DEL FORM ---
const tripType = ref('round-trip'); // 'one-way', 'round-trip'
const origin = ref('');
const destination = ref('');
const departureDate = ref(new Date());
const returnDate = ref(null);

// Stato Viaggiatori & Classe
const travelers = ref({
  adults: 1,
  children: 0,
  cabinClass: 'Economy'
});

// Stato Interfaccia (Popovers)
const showDatePicker = ref(false);
const showTravelerPicker = ref(false);
const datePickerMode = ref('departure'); // 'departure' o 'return'

// --- LOGICA DATE PICKER (Custom senza librerie) ---
const currentCalendarMonth = ref(new Date().getMonth());
const currentCalendarYear = ref(new Date().getFullYear());
const weekDays = ['Lun', 'Mar', 'Mer', 'Gio', 'Ven', 'Sab', 'Dom'];
const monthNames = ['Gennaio', 'Febbraio', 'Marzo', 'Aprile', 'Maggio', 'Giugno', 'Luglio', 'Agosto', 'Settembre', 'Ottobre', 'Novembre', 'Dicembre'];

// Calcola i giorni da mostrare nel calendario
const calendarDays = computed(() => {
  const days = [];
  const firstDay = new Date(currentCalendarYear.value, currentCalendarMonth.value, 1).getDay();
  // Aggiustamento per far iniziare la settimana di Lunedì (0 = Domenica in JS)
  const startOffset = firstDay === 0 ? 6 : firstDay - 1;
  const daysInMonth = new Date(currentCalendarYear.value, currentCalendarMonth.value + 1, 0).getDate();

  // Giorni vuoti iniziali
  for (let i = 0; i < startOffset; i++) days.push(null);
  // Giorni del mese
  for (let i = 1; i <= daysInMonth; i++) {
    days.push(new Date(currentCalendarYear.value, currentCalendarMonth.value, i));
  }
  return days;
});

const navigateMonth = (step) => {
  let newMonth = currentCalendarMonth.value + step;
  if (newMonth > 11) {
    currentCalendarMonth.value = 0;
    currentCalendarYear.value++;
  } else if (newMonth < 0) {
    currentCalendarMonth.value = 11;
    currentCalendarYear.value--;
  } else {
    currentCalendarMonth.value = newMonth;
  }
};

const selectDate = (date) => {
  if (!date) return;

  if (datePickerMode.value === 'departure') {
    departureDate.value = date;
    // Se è andata e ritorno e la data ritorno è precedente, resettala o spostala
    if (tripType.value === 'round-trip' && returnDate.value && returnDate.value < date) {
      returnDate.value = null;
      datePickerMode.value = 'return'; // Passa automaticamente alla selezione ritorno
    } else {
      showDatePicker.value = false;
    }
  } else {
    // Controllo validità data ritorno
    if (date < departureDate.value) {
      departureDate.value = date; // Se clicchi prima, diventa la partenza
      returnDate.value = null;
    } else {
      returnDate.value = date;
      showDatePicker.value = false;
    }
  }
};

const openDatePicker = (mode) => {
  datePickerMode.value = mode;
  showDatePicker.value = true;
  showTravelerPicker.value = false;
};

// Formattazione data per input (DD/MM/YY)
const formatDate = (date) => {
  if (!date) return tripType.value === 'one-way' ? '' : 'Aggiungi ritorno';
  return new Intl.DateTimeFormat('it-IT', { day: '2-digit', month: '2-digit', year: '2-digit' }).format(date);
};

// --- LOGICA VIAGGIATORI ---
const updateTravelers = (type, delta) => {
  const newValue = travelers.value[type] + delta;
  if (type === 'adults' && newValue < 1) return; // Minimo 1 adulto
  if (type === 'children' && newValue < 0) return;
  travelers.value[type] = newValue;
};

const travelerSummary = computed(() => {
  const total = travelers.value.adults + travelers.value.children;
  return `${total} viaggiator${total === 1 ? 'e' : 'i'}, ${travelers.value.cabinClass}`;
});

// --- UTILS GENERICHE ---
const swapLocations = () => {
  const temp = origin.value;
  origin.value = destination.value;
  destination.value = temp;
};

const handleSearch = () => {
  alert(`Ricerca avviata:\nDa: ${origin.value || 'Ovunque'}\nA: ${destination.value || 'Ovunque'}\nPartenza: ${formatDate(departureDate.value)}\nRitorno: ${formatDate(returnDate.value)}\nViaggiatori: ${travelerSummary.value}`);
};

// Chiudi popover cliccando fuori
const containerRef = ref(null);
const handleClickOutside = (e) => {
  if (containerRef.value && !containerRef.value.contains(e.target)) {
    showDatePicker.value = false;
    showTravelerPicker.value = false;
  }
};

onMounted(() => document.addEventListener('click', handleClickOutside));
onUnmounted(() => document.removeEventListener('click', handleClickOutside));

</script>

<template>
  <div class="skyscanner-wrapper">
    <header class="header">
      <div class="logo">
        <svg viewBox="0 0 148 30" width="150" height="30" fill="white">
          <path d="M29.2 13.9c-2.4-.6-3.8-1.2-3.8-2.6 0-1.2 1.2-2.1 3.4-2.1 2 0 3.7.8 4.6 1.3l1.8-3.6C33.7 6.1 31.5 5 28.9 5c-4.6 0-7.8 2.7-7.8 6.3 0 4 2.8 5.6 6.8 6.6 2.6.6 3.6 1.4 3.6 2.7 0 1.3-1.4 2.3-3.7 2.3-2.6 0-4.8-1.1-5.7-1.7l-2 3.6c1.5 1.1 4.2 2.3 7.6 2.3 5 0 8.1-2.8 8.1-6.6.1-4.2-2.8-5.8-6.6-6.6zM6.8 17.5c-.8-1-1.6-1.5-2.2-1.5-.7 0-1.1.5-1.1 1.2 0 1.2 1.6 2.9 4 5.7 1.4 1.6 2.8 3.3 2.8 5.4 0 3.2-2.4 5.9-6.2 5.9-2.3 0-4.3-.9-5.2-1.5l1.8-3.4c.7.4 2.2 1.1 3.5 1.1 1.1 0 1.7-.6 1.7-1.4 0-1.1-1.4-2.7-3.6-5.4-1.6-1.9-2.7-3.5-2.7-5.5C-.4 15 2 12.3 5.4 12.3c2 0 3.8.8 4.7 1.3l-1.8 3.3c-.5-.3-1-.9-1.5-1.4z"/>
          <text x="40" y="22" font-family="Arial" font-weight="bold" font-size="20">Skyscanner</text>
        </svg>
      </div>
      <div class="nav-actions">
        <span>Assistenza</span>
        <span>IT / € EUR</span>
        <button class="login-btn">Accedi</button>
      </div>
    </header>

    <main class="main-content">
      <h1 class="hero-title">Milioni di voli low cost. Una semplice ricerca.</h1>

      <div class="search-container" ref="containerRef">
        <div class="form-header">
          <div class="trip-type-selector">
            <label>
              <select v-model="tripType" class="unstyled-select">
                <option value="round-trip">Andata e ritorno</option>
                <option value="one-way">Solo andata</option>
                <option value="multi-city">Multitratta</option>
              </select>
              <svg class="chevron-icon" width="10" height="6" viewBox="0 0 10 6" fill="none"><path d="M1 1L5 5L9 1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
            </label>
            <span class="divider">|</span>
            <span class="traveler-trigger" @click="showTravelerPicker = !showTravelerPicker">
                    {{ travelerSummary }}
                    <svg class="chevron-icon" width="10" height="6" viewBox="0 0 10 6" fill="none"><path d="M1 1L5 5L9 1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                </span>
          </div>
        </div>

        <div class="form-grid">

          <div class="input-group">
            <label>Da</label>
            <input type="text" v-model="origin" placeholder="Paese, città o aeroporto">
            <div class="checkbox-inline">
              <input type="checkbox" id="nearby-orig"> <label for="nearby-orig">Includi aeroporti vicini</label>
            </div>
          </div>

          <button class="swap-btn" @click="swapLocations" title="Inverti destinazioni">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M7 16V4M7 4L3 8M7 4L11 8M17 8V20M17 20L21 16M17 20L13 16"/></svg>
          </button>

          <div class="input-group">
            <label>A</label>
            <input type="text" v-model="destination" placeholder="Ovunque">
            <div class="checkbox-inline">
              <input type="checkbox" id="nearby-dest"> <label for="nearby-dest">Includi aeroporti vicini</label>
            </div>
          </div>

          <div class="date-group">
            <div class="input-group date-input" @click="openDatePicker('departure')">
              <label>Partenza</label>
              <div class="fake-input">{{ formatDate(departureDate) }}</div>
            </div>
            <div class="input-group date-input"
                 :class="{ disabled: tripType === 'one-way' }"
                 @click="tripType !== 'one-way' && openDatePicker('return')">
              <label>Ritorno</label>
              <div class="fake-input">{{ formatDate(returnDate) }}</div>
            </div>
          </div>

          <button class="search-btn" @click="handleSearch">
            Cerca
          </button>
        </div>

        <div class="bottom-options">
          <label class="checkbox-option">
            <input type="checkbox"> Voli diretti
          </label>
          <label class="checkbox-option">
            <input type="checkbox"> Aggiungi un hotel
          </label>
        </div>

        <div v-if="showTravelerPicker" class="popover traveler-popover">
          <div class="popover-row">
            <label>Classe</label>
            <select v-model="travelers.cabinClass" class="cabin-select">
              <option value="Economy">Economy</option>
              <option value="Premium Economy">Premium Economy</option>
              <option value="Business">Business</option>
              <option value="First">First Class</option>
            </select>
          </div>
          <div class="popover-row counter-row">
            <div class="counter-label">
              <span>Adulti</span>
              <small>16+ anni</small>
            </div>
            <div class="counter-controls">
              <button @click="updateTravelers('adults', -1)" :disabled="travelers.adults <= 1">-</button>
              <span>{{ travelers.adults }}</span>
              <button @click="updateTravelers('adults', 1)">+</button>
            </div>
          </div>
          <div class="popover-row counter-row">
            <div class="counter-label">
              <span>Bambini</span>
              <small>0-15 anni</small>
            </div>
            <div class="counter-controls">
              <button @click="updateTravelers('children', -1)" :disabled="travelers.children <= 0">-</button>
              <span>{{ travelers.children }}</span>
              <button @click="updateTravelers('children', 1)">+</button>
            </div>
          </div>
          <div class="popover-footer">
            <button class="done-btn" @click="showTravelerPicker = false">Fatto</button>
          </div>
        </div>

        <div v-if="showDatePicker" class="popover calendar-popover">
          <div class="calendar-header">
            <button @click="navigateMonth(-1)">&lt;</button>
            <span>{{ monthNames[currentCalendarMonth] }} {{ currentCalendarYear }}</span>
            <button @click="navigateMonth(1)">&gt;</button>
          </div>
          <div class="calendar-grid">
            <div v-for="day in weekDays" :key="day" class="weekday">{{ day }}</div>
            <div v-for="(date, index) in calendarDays" :key="index"
                 class="day"
                 :class="{
                        'empty': !date,
                        'selected': date && (date.getTime() === departureDate?.getTime() || date.getTime() === returnDate?.getTime()),
                        'in-range': date && departureDate && returnDate && date > departureDate && date < returnDate
                     }"
                 @click="selectDate(date)">
              {{ date ? date.getDate() : '' }}
            </div>
          </div>
        </div>

      </div>
    </main>
  </div>
</template>

<style scoped>
/* --- RESET & BASE --- */
* {
  box-sizing: border-box;
}

.skyscanner-wrapper {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #02122c; /* Colore sfondo esatto */
  min-height: 100vh;
  color: white;
  padding: 0 20px;
}

/* --- HEADER --- */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 0;
  max-width: 1200px;
  margin: 0 auto;
}

.nav-actions {
  display: flex;
  gap: 20px;
  align-items: center;
  font-size: 14px;
  font-weight: 600;
}

.login-btn {
  background: transparent;
  border: 1px solid white;
  color: white;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 700;
}

/* --- HERO --- */
.main-content {
  max-width: 1200px;
  margin: 40px auto 0;
}

.hero-title {
  font-size: 32px;
  margin-bottom: 24px;
  font-weight: 700;
}

/* --- FORM CONTAINER --- */
.search-container {
  background: #05203c;
  border-radius: 4px; /* Angoli leggermente arrotondati */
  position: relative;
  padding-bottom: 20px;
}

/* --- FORM HEADER (Trip Type) --- */
.form-header {
  display: flex;
  gap: 15px;
  margin-bottom: 12px;
  font-size: 14px;
  font-weight: 500;
}

.unstyled-select {
  background: transparent;
  border: none;
  color: white;
  font-size: 14px;
  font-weight: 500;
  appearance: none;
  cursor: pointer;
  margin-right: 5px;
}

.trip-type-selector label, .traveler-trigger {
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}

.divider {
  opacity: 0.5;
}

/* --- FORM GRID --- */
.form-grid {
  display: flex;
  gap: 4px; /* Lo spazio sottile tra gli input */
  background: transparent;
  border-radius: 4px;
  align-items: stretch;
  height: 60px; /* Altezza fissa per allineamento */
  position: relative;
}

.input-group {
  background: white;
  color: #111236;
  padding: 8px 12px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
  flex-grow: 1;
  min-width: 0;
}

.input-group:first-child {
  border-top-left-radius: 4px;
  border-bottom-left-radius: 4px;
}

/* Labels e Inputs */
.input-group label {
  font-size: 12px;
  color: #444;
  font-weight: 500;
  margin-bottom: 2px;
}

.input-group input, .fake-input {
  border: none;
  outline: none;
  font-size: 16px;
  font-weight: 700;
  color: #111236;
  width: 100%;
  padding: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.fake-input {
  cursor: pointer;
  line-height: 1.2;
}

/* Gruppo Date */
.date-group {
  display: flex;
  flex-grow: 1.5;
  gap: 1px;
  background: #ccc; /* Divisore sottile */
}

.date-input {
  flex-grow: 1;
  cursor: pointer;
}

.date-input.disabled {
  background: #e6e6e6;
  cursor: not-allowed;
  color: #999;
}
.date-input.disabled .fake-input {
  color: #999;
}


/* Checkbox interni agli input (Position absolute bottom) */
.checkbox-inline {
  position: absolute;
  bottom: -30px;
  left: 0;
  color: white;
  font-size: 12px;
  display: flex;
  align-items: center;
  gap: 6px;
  white-space: nowrap;
}

/* Swap Button */
.swap-btn {
  position: absolute;
  left: 24%; /* Aggiustamento empirico */
  top: 50%;
  transform: translate(-50%, -50%);
  background: white;
  border: 1px solid #ddd;
  border-radius: 50%;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  color: #0062e3;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.swap-btn:hover {
  background: #f0f0f0;
}

/* Search Button */
.search-btn {
  background-color: #0062e3;
  color: white;
  border: none;
  font-size: 20px;
  font-weight: 700;
  padding: 0 32px;
  cursor: pointer;
  border-radius: 4px;
  margin-left: 8px; /* Staccato dal gruppo */
}

.search-btn:hover {
  background-color: #0053bf;
}

/* --- BOTTOM OPTIONS --- */
.bottom-options {
  margin-top: 40px; /* Spazio per i checkbox interni */
  display: flex;
  gap: 20px;
  font-size: 14px;
}

.checkbox-option {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

/* --- POPOVERS (Modals) --- */
.popover {
  position: absolute;
  top: 110px;
  background: white;
  color: #111236;
  border-radius: 8px;
  box-shadow: 0 4px 14px rgba(0,0,0,0.3);
  padding: 16px;
  z-index: 100;
  width: 320px;
}

.traveler-popover {
  left: 150px;
}

.calendar-popover {
  left: 40%;
  width: 350px;
}

/* Stili Traveler Popover */
.popover-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.cabin-select {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  width: 100%;
}

.counter-label {
  display: flex;
  flex-direction: column;
}
.counter-label span { font-weight: 700; }
.counter-label small { color: #666; font-size: 12px; }

.counter-controls {
  display: flex;
  align-items: center;
  gap: 12px;
}

.counter-controls button {
  width: 32px;
  height: 32px;
  border: 1px solid #0062e3;
  background: white;
  color: #0062e3;
  border-radius: 50%;
  font-size: 18px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.counter-controls button:disabled {
  border-color: #ccc;
  color: #ccc;
  cursor: default;
}

.popover-footer {
  text-align: right;
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px solid #eee;
}

.done-btn {
  background: #0062e3;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  font-weight: 700;
  cursor: pointer;
}

/* Stili Calendar Popover */
.calendar-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  font-weight: 700;
}

.calendar-header button {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 18px;
}

.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  text-align: center;
  gap: 2px;
}

.weekday {
  font-size: 12px;
  color: #666;
  margin-bottom: 5px;
}

.day {
  padding: 8px 0;
  cursor: pointer;
  border-radius: 4px;
  font-size: 14px;
}

.day:hover:not(.empty) {
  background: #f0f4f9;
}

.day.selected {
  background: #0062e3;
  color: white;
}

.day.in-range {
  background: #e6f0fc;
}

/* --- RESPONSIVE (Basic) --- */
@media (max-width: 900px) {
  .form-grid {
    flex-direction: column;
    height: auto;
    gap: 10px;
    background: transparent;
  }

  .input-group, .date-group {
    border-radius: 4px;
    width: 100%;
  }

  .search-btn {
    margin-left: 0;
    width: 100%;
    padding: 12px;
  }

  .swap-btn {
    display: none; /* Nascondi swap su mobile per semplicità */
  }

  .checkbox-inline {
    position: static;
    margin-top: 5px;
  }

  .bottom-options {
    margin-top: 20px;
    flex-direction: column;
  }
}
</style>