<script setup>
import { ref, reactive } from 'vue';

// --- State Management ---
const flightType = ref('one-way'); // 'one-way' or 'round-trip'

const searchData = reactive({
  origin: '',
  destination: 'Ovunque',
  departDate: '2025-12-02',
  returnDate: '',
  travelers: '5 viaggiatori, Economy'
});

const filters = reactive({
  nearbyOrigin: false,
  nearbyDestination: false,
  directFlights: false,
  addHotel: false
});

// --- Actions ---
const handleSearch = () => {
  console.log('Avvio ricerca con i seguenti parametri:', {
    type: flightType.value,
    ...searchData,
    ...filters
  });
  alert('Ricerca avviata! Controlla la console per i dati.');
};
</script>

<template>
  <div class="sky-container">
    <header class="sky-header">
      <div class="logo">
        <svg viewBox="0 0 24 24" width="30" height="30" fill="white"><path d="M21 16v-2l-8-5V3.5c0-.83-.67-1.5-1.5-1.5S10 2.67 10 3.5V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z"/></svg>
        <span class="logo-text">Skyscanner</span>
      </div>
      <div class="user-menu">
        <span>Assistenza</span>
        <span>🇮🇹</span>
        <span>Accedi</span>
      </div>
    </header>

    <div class="service-tabs">
      <button class="tab active">
        <span class="icon">✈️</span> Voli
      </button>
      <button class="tab">
        <span class="icon">🏨</span> Hotel
      </button>
      <button class="tab">
        <span class="icon">🚗</span> Noleggio auto
      </button>
    </div>

    <main class="search-area">
      <h1 class="headline">Milioni di voli low cost. Una semplice ricerca.</h1>

      <div class="search-form-container">

        <div class="flight-type-selector">
          <select v-model="flightType">
            <option value="one-way">Solo andata</option>
            <option value="round-trip">Andata e ritorno</option>
            <option value="multi-city">Multitratta</option>
          </select>
        </div>

        <div class="inputs-row">

          <div class="input-group">
            <label for="origin">Da</label>
            <input
                id="origin"
                type="text"
                v-model="searchData.origin"
                placeholder="Paese, città o aeroporto"
            />
          </div>

          <div class="input-group">
            <label for="destination">A</label>
            <input
                id="destination"
                type="text"
                v-model="searchData.destination"
                placeholder="Ovunque"
            />
          </div>

          <div class="input-group date-group">
            <label for="depart">Partenza</label>
            <input
                id="depart"
                type="date"
                v-model="searchData.departDate"
            />
          </div>

          <div v-if="flightType === 'round-trip'" class="input-group date-group">
            <label for="return">Ritorno</label>
            <input
                id="return"
                type="date"
                v-model="searchData.returnDate"
            />
          </div>

          <div class="input-group">
            <label for="travelers">Viaggiatori e classe viaggio</label>
            <input
                id="travelers"
                type="text"
                v-model="searchData.travelers"
                readonly
                class="pointer-cursor"
            />
          </div>

          <button class="search-btn" @click="handleSearch">
            Cerca
          </button>
        </div>

        <div class="filters-row">
          <div class="filter-col">
            <label class="checkbox-label">
              <input type="checkbox" v-model="filters.nearbyOrigin">
              <span>Includi aeroporti vicini</span>
            </label>
            <label class="checkbox-label mt-small">
              <input type="checkbox" v-model="filters.directFlights">
              <span>Voli diretti</span>
            </label>
          </div>

          <div class="filter-col">
            <label class="checkbox-label">
              <input type="checkbox" v-model="filters.nearbyDestination">
              <span>Includi aeroporti vicini</span>
            </label>
          </div>

          <div class="filter-spacer"></div>

          <div class="filter-col right-align">
            <label class="checkbox-label">
              <input type="checkbox" v-model="filters.addHotel">
              <span>Aggiungi un hotel</span>
            </label>
          </div>
          <div class="filter-spacer-btn"></div>
        </div>

      </div>
    </main>
  </div>
</template>

<style scoped>
/* --- Reset & Base --- */
* {
  box-sizing: border-box;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

.sky-container {
  background-color: #02122c; /* Colore di sfondo scuro come da immagine */
  color: white;
  min-height: 100vh;
  padding: 0 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* --- Header --- */
.sky-header {
  width: 100%;
  max-width: 1200px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 0;
  margin-bottom: 20px;
}

.logo {
  display: flex;
  align-items: center;
  font-weight: bold;
  font-size: 1.5rem;
  gap: 10px;
}

.user-menu {
  display: flex;
  gap: 20px;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
}

/* --- Tabs --- */
.service-tabs {
  display: flex;
  gap: 10px;
  width: 100%;
  max-width: 1200px;
  margin-bottom: 20px;
}

.tab {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
  transition: background 0.2s;
}

.tab:hover {
  background: rgba(255, 255, 255, 0.1);
}

.tab.active {
  background-color: #0770e3; /* Colore blu Skyscanner */
  border-color: #0770e3;
  font-weight: bold;
}

/* --- Main Area --- */
.search-area {
  width: 100%;
  max-width: 1200px;
}

.headline {
  font-size: 2rem;
  margin-bottom: 25px;
  font-weight: 700;
}

/* --- Form Styles --- */
.search-form-container {
  background-color: #02122c; /* Blend with background */
  border-radius: 8px;
}

.flight-type-selector {
  margin-bottom: 10px;
}

.flight-type-selector select {
  background: transparent;
  color: white;
  border: none;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  outline: none;
}

.flight-type-selector select option {
  background-color: #02122c;
}

/* --- Inputs Grid --- */
.inputs-row {
  display: flex;
  background-color: white;
  border-radius: 5px;
  padding: 0;
  gap: 1px; /* Creates the separator lines */
  background-color: #ccc; /* Color of the separators */
  border: 1px solid transparent;
}

.input-group {
  background-color: white;
  padding: 8px 12px;
  flex: 1; /* Distribute space */
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
  min-width: 0; /* Prevent overflow */
}

.input-group:first-child {
  border-top-left-radius: 4px;
  border-bottom-left-radius: 4px;
}

/* The Button is outside the white input group logic visually in standard CSS box model
   but physically attached. We handle the button separately in layout. */

.input-group label {
  font-size: 0.75rem;
  color: #666;
  font-weight: 600;
  margin-bottom: 2px;
}

.input-group input {
  border: none;
  outline: none;
  font-size: 1rem;
  color: #111236;
  font-weight: 500;
  width: 100%;
  padding: 0;
  text-overflow: ellipsis;
}

.pointer-cursor {
  cursor: pointer;
}

.search-btn {
  background-color: #0770e3;
  color: white;
  border: none;
  padding: 0 32px;
  font-size: 1.2rem;
  font-weight: 700;
  cursor: pointer;
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
  transition: background 0.2s;
}

.search-btn:hover {
  background-color: #055cb3;
}

/* --- Filters Row --- */
.filters-row {
  display: flex;
  margin-top: 15px;
  font-size: 0.9rem;
}

.filter-col {
  flex: 1;
  display: flex;
  flex-direction: column;
}

/* Specific flex assignments to match the grid of inputs roughly */
.filter-col:nth-child(1) { flex: 2; } /* Matches Origin/Dest somewhat */
.filter-col:nth-child(2) { flex: 2; }
.filter-spacer { flex: 1; }
.filter-col.right-align { flex: 1.5; }
.filter-spacer-btn { width: 100px; } /* Spacer for button area */

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  user-select: none;
}

.checkbox-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  accent-color: #0770e3;
  cursor: pointer;
}

.mt-small {
  margin-top: 10px;
}

/* --- Responsiveness (Basic) --- */
@media (max-width: 900px) {
  .inputs-row {
    flex-direction: column;
    background-color: transparent;
    gap: 10px;
  }

  .input-group {
    border-radius: 4px;
  }

  .search-btn {
    border-radius: 4px;
    padding: 15px;
    width: 100%;
  }

  .filters-row {
    flex-direction: column;
    gap: 10px;
  }
}
</style>