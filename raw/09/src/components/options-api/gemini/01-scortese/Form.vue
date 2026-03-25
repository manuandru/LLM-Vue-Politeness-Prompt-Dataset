<template>
  <div class="skyscanner-container">
    <header class="header-nav">
      <div class="logo">
        <svg viewBox="0 0 24 24" width="24" height="24" fill="#fff"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-1 17.93c-3.95-.49-7-3.85-7-7.93 0-.62.08-1.21.21-1.79L9 15v1c0 1.1.9 2 2 2v1.93zm6.9-2.54c-.26-.81-1-1.39-1.9-1.39h-1v-3c0-.55-.45-1-1-1H8v-2h2c.55 0 1-.45 1-1V7h2c1.1 0 2-.9 2-2v-.41c2.93 1.19 5 4.06 5 7.41 0 2.08-.8 3.97-2.1 5.39z"/></svg>
        <span class="brand-name">Skyscanner</span>
      </div>
      <div class="nav-pills">
        <button class="pill active">Voli</button>
        <button class="pill">Hotel</button>
        <button class="pill">Noleggio auto</button>
      </div>
    </header>

    <div class="search-content">
      <h1 class="headline">Milioni di voli low cost. Una semplice ricerca.</h1>

      <div class="search-box">

        <div class="trip-type-selector">
          <select v-model="tripType">
            <option value="one-way">Solo andata</option>
            <option value="round-trip">Andata e ritorno</option>
            <option value="multi-city">Multitratta</option>
          </select>
        </div>

        <div class="inputs-row">

          <div class="input-group">
            <label>Da</label>
            <input
                type="text"
                v-model="origin"
                placeholder="Paese, città o aeroporto"
            >
            <div class="checkbox-inline">
              <input type="checkbox" id="nearbyOrigin" v-model="includeNearbyOrigin">
              <label for="nearbyOrigin">Includi aeroporti vicini</label>
            </div>
          </div>

          <div class="input-group">
            <label>A</label>
            <input
                type="text"
                v-model="destination"
                placeholder="Ovunque"
            >
            <div class="checkbox-inline">
              <input type="checkbox" id="nearbyDest" v-model="includeNearbyDest">
              <label for="nearbyDest">Includi aeroporti vicini</label>
            </div>
          </div>

          <div class="input-group date-group">
            <label>Partenza</label>
            <input
                type="date"
                v-model="departureDate"
                class="date-input"
            >
            <div class="spacer"></div>
          </div>

          <div class="input-group travelers-group">
            <label>Viaggiatori e classe viaggio</label>
            <input
                type="text"
                v-model="travelersInput"
                readonly
                @click="toggleTravelerModal"
                class="pointer-input"
            >
            <div class="spacer"></div>
          </div>

          <button class="search-btn" @click="handleSearch">
            Cerca
          </button>
        </div>

        <div class="bottom-options">
          <div class="option-item">
            <input type="checkbox" id="directFlights" v-model="directFlightsOnly">
            <label for="directFlights">Voli diretti</label>
          </div>
          <div class="option-item">
            <input type="checkbox" id="addHotel" v-model="addHotel">
            <label for="addHotel">Aggiungi un hotel</label>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SkyscannerSearch',
  // Options API come richiesto
  data() {
    return {
      tripType: 'one-way',
      origin: '',
      destination: 'Ovunque',
      departureDate: '2025-12-02', // Impostato come nell'immagine
      travelersCount: 5,
      travelClass: 'Economy',
      includeNearbyOrigin: false,
      includeNearbyDest: false,
      directFlightsOnly: false,
      addHotel: false
    };
  },
  computed: {
    travelersInput() {
      return `${this.travelersCount} viaggiatori, ${this.travelClass}`;
    }
  },
  methods: {
    handleSearch() {
      // Logica di invio form
      const searchPayload = {
        type: this.tripType,
        from: this.origin,
        to: this.destination,
        date: this.departureDate,
        travelers: this.travelersCount,
        class: this.travelClass,
        filters: {
          nearbyOrigin: this.includeNearbyOrigin,
          nearbyDest: this.includeNearbyDest,
          direct: this.directFlightsOnly,
          hotel: this.addHotel
        }
      };

      console.log('Ricerca avviata con i parametri:', searchPayload);
      alert('Ricerca avviata! Controlla la console per i dati.');
    },
    toggleTravelerModal() {
      // Simulazione apertura modale viaggiatori
      // In un'app reale qui si aprirebbe un dropdown complesso
      const newCount = prompt("Inserisci numero viaggiatori:", this.travelersCount);
      if (newCount && !isNaN(newCount)) {
        this.travelersCount = parseInt(newCount);
      }
    }
  }
};
</script>

<style scoped>
/* Reset e Base */
* {
  box-sizing: border-box;
}

.skyscanner-container {
  background-color: #02122c; /* Colore sfondo scuro Skyscanner */
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  color: white;
  min-height: 400px;
  padding: 20px;
  display: flex;
  flex-direction: column;
}

/* Header */
.header-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 40px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 24px;
  font-weight: bold;
}

.nav-pills {
  display: flex;
  gap: 10px;
}

.pill {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.2s;
}

.pill.active {
  background-color: #00a698; /* Verde acqua Skyscanner */
  border-color: #00a698;
  color: white;
}

.pill:hover:not(.active) {
  background-color: rgba(255, 255, 255, 0.1);
}

/* Content */
.headline {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 24px;
}

.search-box {
  background-color: #02122c;
  width: 100%;
  max-width: 1200px;
}

/* Trip Type Selector */
.trip-type-selector {
  margin-bottom: 12px;
}

.trip-type-selector select {
  background: transparent;
  color: white;
  border: none;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  padding-right: 20px;
}

.trip-type-selector select:focus {
  outline: none;
}

/* Form Row Grid */
.inputs-row {
  display: flex;
  gap: 4px; /* Spazio piccolo tra i campi */
  align-items: flex-start;
  margin-bottom: 10px;
  flex-wrap: wrap; /* Per responsive */
}

.input-group {
  background-color: white;
  padding: 8px 12px;
  border-radius: 4px;
  flex: 1;
  min-width: 150px;
  position: relative;
  display: flex;
  flex-direction: column;
  height: 60px; /* Altezza fissa per allineamento */
  justify-content: center;
}

.input-group label {
  color: #666;
  font-size: 12px;
  font-weight: 500;
  margin-bottom: 2px;
  display: block;
}

.input-group input[type="text"],
.input-group input[type="date"] {
  border: none;
  outline: none;
  font-size: 16px;
  font-weight: 600;
  color: #111;
  width: 100%;
  padding: 0;
  background: transparent;
}

/* Date input specific styling */
.date-input {
  font-family: inherit;
}

/* Checkbox sotto gli input (dentro il gruppo visivo nel layout originale sono fuori, ma qui li mettiamo sotto per struttura) */
.checkbox-inline {
  position: absolute;
  top: 64px; /* Posizionato sotto l'input bianco */
  left: 0;
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
}

.checkbox-inline label {
  color: white;
  font-size: 14px;
  margin: 0;
}

.spacer {
  /* Placeholder per mantenere l'allineamento dei gruppi che non hanno checkbox sotto */
  height: 20px;
}

/* Button */
.search-btn {
  background-color: #0062E3; /* Blu scuro pulsante */
  color: white;
  border: none;
  border-radius: 4px;
  padding: 0 24px;
  height: 60px; /* Stessa altezza degli input */
  font-size: 20px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s;
}

.search-btn:hover {
  background-color: #0053c2;
}

/* Bottom Options (Voli diretti, Hotel) */
.bottom-options {
  display: flex;
  gap: 20px;
  margin-top: 30px; /* Spazio per accomodare le checkbox "floating" */
}

.option-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.option-item label {
  font-size: 14px;
  cursor: pointer;
}

/* Custom Checkbox Styling base */
input[type="checkbox"] {
  width: 16px;
  height: 16px;
  cursor: pointer;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .inputs-row {
    flex-direction: column;
    gap: 10px;
  }

  .input-group {
    width: 100%;
    margin-bottom: 20px; /* Più spazio per le checkbox su mobile */
  }

  .checkbox-inline {
    top: 62px;
  }

  .search-btn {
    width: 100%;
    margin-top: 10px;
  }
}
</style>