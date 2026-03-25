<script setup>
import { ref, reactive, computed } from 'vue';

// --- Stato del Form ---
const tripType = ref('one-way'); // 'one-way' | 'round-trip'
const showPassengerMenu = ref(false);

const formData = reactive({
  origin: '',
  destination: 'Ovunque',
  departDate: new Date().toISOString().substr(0, 10), // Data odierna
  returnDate: '',
  nearbyOrigin: false,
  nearbyDest: false,
  directFlights: false,
  addHotel: false,
});

const passengers = reactive({
  adults: 1,
  children: 0,
  cabinClass: 'Economy'
});

// --- Computed Properties ---

// Genera la stringa riassuntiva (es: "2 Viaggiatori, Economy")
const passengersSummary = computed(() => {
  const total = passengers.adults + passengers.children;
  const label = total === 1 ? 'Viaggiatore' : 'Viaggiatori';
  return `${total} ${label}, ${passengers.cabinClass}`;
});

// Gestione layout dinamico della griglia in base al tipo di viaggio
const gridColumnsClass = computed(() => {
  return tripType.value === 'round-trip'
      ? 'grid-cols-round-trip'
      : 'grid-cols-one-way';
});

// --- Metodi ---

const togglePassengerMenu = () => {
  showPassengerMenu.value = !showPassengerMenu.value;
};

const handleSearch = () => {
  console.log("Ricerca avviata con i seguenti parametri:", {
    tipo: tripType.value,
    dati: formData,
    passeggeri: passengers
  });
  alert(`Ricerca avviata per: ${formData.destination}`);
};

// Chiude il menu passeggeri se si clicca fuori (simulato con overlay trasparente)
const closePassengerMenu = () => {
  showPassengerMenu.value = false;
};
</script>

<template>
  <div class="skyscanner-container">

    <header class="header-tabs">
      <button class="tab-btn active">Voli</button>
      <button class="tab-btn">Hotel</button>
      <button class="tab-btn">Noleggio auto</button>
    </header>

    <h1 class="main-title">Milioni di voli low cost. Una semplice ricerca.</h1>

    <div class="controls-row">
      <div class="select-wrapper">
        <select v-model="tripType" class="trip-select">
          <option value="one-way">Solo andata</option>
          <option value="round-trip">Andata e ritorno</option>
        </select>
        <span class="chevron">▼</span>
      </div>
      <div class="passengers-label">
        {{ passengersSummary }}
      </div>
    </div>

    <div class="search-form-grid" :class="gridColumnsClass">

      <div class="input-group">
        <label>Da</label>
        <input type="text" v-model="formData.origin" placeholder="Paese, città o aeroporto" />
      </div>

      <div class="input-group">
        <label>A</label>
        <input type="text" v-model="formData.destination" placeholder="Ovunque" />
      </div>

      <div class="input-group date-group">
        <label>Partenza</label>
        <input type="date" v-model="formData.departDate" />
      </div>

      <div v-if="tripType === 'round-trip'" class="input-group date-group">
        <label>Ritorno</label>
        <input type="date" v-model="formData.returnDate" />
      </div>

      <div class="input-group passenger-group">
        <label>Viaggiatori e classe viaggio</label>
        <button type="button" class="passenger-btn" @click.stop="togglePassengerMenu">
          {{ passengersSummary }}
        </button>

        <div v-if="showPassengerMenu" class="passenger-popover">
          <div class="popover-row">
            <span>Adulti</span>
            <div class="counter">
              <button @click="passengers.adults > 1 ? passengers.adults-- : null" :disabled="passengers.adults <= 1">-</button>
              <span>{{ passengers.adults }}</span>
              <button @click="passengers.adults++">+</button>
            </div>
          </div>
          <div class="popover-row">
            <span>Bambini</span>
            <div class="counter">
              <button @click="passengers.children > 0 ? passengers.children-- : null" :disabled="passengers.children <= 0">-</button>
              <span>{{ passengers.children }}</span>
              <button @click="passengers.children++">+</button>
            </div>
          </div>
          <div class="popover-row">
            <span>Classe</span>
            <select v-model="passengers.cabinClass">
              <option>Economy</option>
              <option>Business</option>
              <option>Prima Classe</option>
            </select>
          </div>
          <button class="done-btn" @click="closePassengerMenu">Fatto</button>
        </div>
        <div v-if="showPassengerMenu" class="overlay" @click="closePassengerMenu"></div>
      </div>

      <button class="search-btn" @click="handleSearch">
        Cerca
      </button>
    </div>

    <div class="options-footer">
      <div class="checkbox-wrapper">
        <input type="checkbox" id="nearbyOrigin" v-model="formData.nearbyOrigin">
        <label for="nearbyOrigin">Includi aeroporti vicini</label>
      </div>

      <div class="checkbox-wrapper">
        <input type="checkbox" id="nearbyDest" v-model="formData.nearbyDest">
        <label for="nearbyDest">Includi aeroporti vicini (Destinazione)</label>
      </div>

      <div class="checkbox-wrapper">
        <input type="checkbox" id="directFlights" v-model="formData.directFlights">
        <label for="directFlights">Voli diretti</label>
      </div>

      <div class="checkbox-wrapper">
        <input type="checkbox" id="addHotel" v-model="formData.addHotel">
        <label for="addHotel">Aggiungi un hotel</label>
      </div>
    </div>

  </div>
</template>

<style scoped>
/* --- Variabili e Reset --- */
:root {
  --sk-blue: #006ce4;
  --sk-dark-bg: #02122c;
  --sk-text-light: #ffffff;
  --sk-text-gray: #b2b2b2;
  --sk-input-bg: #ffffff;
  --sk-radius: 8px; /* Un po' più stondato come nel moderno web design */
}

.skyscanner-container {
  background-color: #02122c; /* Colore di sfondo scuro come da immagine */
  color: white;
  padding: 2rem;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  border-radius: 8px;
  max-width: 1200px;
  margin: 0 auto;
}

/* --- Header --- */
.header-tabs {
  margin-bottom: 1.5rem;
  display: flex;
  gap: 1rem;
}

.tab-btn {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.2s;
}

.tab-btn.active, .tab-btn:hover {
  background: #006ce4;
}

.main-title {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 2rem;
}

/* --- Controlli Superiori --- */
.controls-row {
  display: flex;
  gap: 1rem;
  margin-bottom: 1rem;
  align-items: center;
}

.select-wrapper {
  position: relative;
  display: inline-block;
}

.trip-select {
  appearance: none;
  background: transparent;
  color: white;
  border: none;
  font-size: 1rem;
  font-weight: 600;
  padding-right: 20px;
  cursor: pointer;
}

.trip-select:focus {
  outline: none;
}

.trip-select option {
  background-color: #02122c;
  color: white;
}

.chevron {
  font-size: 0.7rem;
  margin-left: 5px;
  pointer-events: none;
}

/* --- Griglia del Form --- */
.search-form-grid {
  display: grid;
  gap: 4px; /* Spazio sottile tra gli input */
  background: transparent;
  align-items: stretch;
}

/* Layout Solo Andata: 4 colonne di input + 1 bottone */
.grid-cols-one-way {
  grid-template-columns: 2fr 2fr 1fr 2fr auto;
}

/* Layout Andata e Ritorno: 5 colonne di input + 1 bottone */
.grid-cols-round-trip {
  grid-template-columns: 1.5fr 1.5fr 1fr 1fr 2fr auto;
}

/* Stili comuni degli input */
.input-group {
  background: white;
  padding: 10px 14px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
  height: 60px;
}

/* Arrotondamento angoli esterni della barra */
.input-group:first-child { border-top-left-radius: 8px; border-bottom-left-radius: 8px; }

/* Adatta l'ultimo elemento prima del bottone */
.passenger-group {
  /* Nessun bordo speciale qui perché c'è il bottone dopo */
}

.input-group label {
  font-size: 0.75rem;
  color: #666;
  font-weight: 600;
  margin-bottom: 2px;
}

.input-group input {
  border: none;
  font-size: 1rem;
  font-weight: 600;
  color: #111;
  width: 100%;
  padding: 0;
  outline: none;
}

.input-group input::placeholder {
  color: #aaa;
  font-weight: 400;
}

.passenger-btn {
  background: transparent;
  border: none;
  text-align: left;
  padding: 0;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  width: 100%;
  color: #111;
}

/* --- Bottone Cerca --- */
.search-btn {
  background-color: #006ce4;
  color: white;
  border: none;
  font-size: 1.2rem;
  font-weight: 700;
  padding: 0 2rem;
  cursor: pointer;
  border-top-right-radius: 8px;
  border-bottom-right-radius: 8px;
  transition: background 0.2s;
  height: 60px;
}

.search-btn:hover {
  background-color: #005bb5;
}

/* --- Footer Checkboxes --- */
.options-footer {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
  margin-top: 1.5rem;
}

.checkbox-wrapper {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.checkbox-wrapper input[type="checkbox"] {
  width: 18px;
  height: 18px;
  accent-color: #006ce4;
  cursor: pointer;
}

.checkbox-wrapper label {
  font-size: 0.9rem;
  cursor: pointer;
}

/* --- Popover Passeggeri --- */
.passenger-popover {
  position: absolute;
  top: 100%;
  left: 0;
  width: 300px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.3);
  padding: 1rem;
  z-index: 100;
  margin-top: 8px;
  color: #111;
}

.popover-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.counter {
  display: flex;
  align-items: center;
  gap: 10px;
}

.counter button {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  border: 1px solid #ddd;
  background: white;
  cursor: pointer;
  color: #006ce4;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.counter button:disabled {
  color: #ccc;
  border-color: #eee;
  cursor: not-allowed;
}

.done-btn {
  width: 100%;
  padding: 0.5rem;
  background: #006ce4;
  color: white;
  border: none;
  border-radius: 4px;
  font-weight: 600;
  cursor: pointer;
}

.overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  z-index: 90;
  background: transparent;
}

/* --- Responsive per schermi piccoli --- */
@media (max-width: 768px) {
  .search-form-grid, .grid-cols-one-way, .grid-cols-round-trip {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .input-group:first-child, .search-btn {
    border-radius: 8px;
  }
}
</style>