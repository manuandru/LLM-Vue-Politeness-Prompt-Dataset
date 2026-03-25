<template>
  <div class="skyscanner-container">
    <header class="header">
      <div class="logo">
        <svg width="40" height="40" viewBox="0 0 40 40">
          <path d="M20 5 L25 15 L35 15 L27 22 L30 32 L20 25 L10 32 L13 22 L5 15 L15 15 Z" fill="white"/>
        </svg>
        <span>Skyscanner</span>
      </div>
    </header>

    <nav class="tabs">
      <button class="tab active">
        <span class="icon">✈️</span> Voli
      </button>
      <button class="tab">
        <span class="icon">🏨</span> Hotel
      </button>
      <button class="tab">
        <span class="icon">🚗</span> Noleggio auto
      </button>
    </nav>

    <div class="hero">
      <h1>Milioni di voli low cost. Una semplice ricerca.</h1>
    </div>

    <div class="search-form">
      <div class="trip-type">
        <select v-model="tripType" class="trip-select">
          <option value="roundtrip">Andata e ritorno</option>
          <option value="oneway">Solo andata</option>
          <option value="multicity">Più destinazioni</option>
        </select>
      </div>

      <div class="form-fields">
        <div class="field from-field">
          <label>Da</label>
          <input
              v-model="fromLocation"
              type="text"
              placeholder="Paese, città o aeroporto"
              @focus="showFromSuggestions = true"
              @blur="hideFromSuggestions"
          />
          <div v-if="showFromSuggestions && fromSuggestions.length" class="suggestions">
            <div
                v-for="suggestion in fromSuggestions"
                :key="suggestion"
                @mousedown="selectFrom(suggestion)"
                class="suggestion-item"
            >
              {{ suggestion }}
            </div>
          </div>
        </div>

        <button class="swap-btn" @click="swapLocations">⇄</button>

        <div class="field to-field">
          <label>A</label>
          <input
              v-model="toLocation"
              type="text"
              placeholder="Ovunque"
              @focus="showToSuggestions = true"
              @blur="hideToSuggestions"
          />
          <div v-if="showToSuggestions && toSuggestions.length" class="suggestions">
            <div
                v-for="suggestion in toSuggestions"
                :key="suggestion"
                @mousedown="selectTo(suggestion)"
                class="suggestion-item"
            >
              {{ suggestion }}
            </div>
          </div>
        </div>

        <div class="field date-field" @click="showDatePicker = !showDatePicker">
          <label>Partenza</label>
          <input
              v-model="departureDate"
              type="text"
              readonly
              placeholder="Seleziona data"
          />
        </div>

        <div v-if="tripType === 'roundtrip'" class="field date-field" @click="showReturnPicker = !showReturnPicker">
          <label>Ritorno</label>
          <input
              v-model="returnDate"
              type="text"
              readonly
              placeholder="Seleziona data"
          />
        </div>

        <div class="field passengers-field" @click="showPassengers = !showPassengers">
          <label>Viaggiatori e classe viaggio</label>
          <input
              v-model="passengersText"
              type="text"
              readonly
          />
          <div v-if="showPassengers" class="passengers-dropdown" @click.stop>
            <div class="passenger-row">
              <span>Adulti</span>
              <div class="counter">
                <button @click="decrementAdults">-</button>
                <span>{{ adults }}</span>
                <button @click="incrementAdults">+</button>
              </div>
            </div>
            <div class="passenger-row">
              <span>Bambini (0-17)</span>
              <div class="counter">
                <button @click="decrementChildren">-</button>
                <span>{{ children }}</span>
                <button @click="incrementChildren">+</button>
              </div>
            </div>
            <div class="class-selection">
              <label>
                <input type="radio" v-model="travelClass" value="economy" />
                Economy
              </label>
              <label>
                <input type="radio" v-model="travelClass" value="premium" />
                Premium Economy
              </label>
              <label>
                <input type="radio" v-model="travelClass" value="business" />
                Business
              </label>
              <label>
                <input type="radio" v-model="travelClass" value="first" />
                First Class
              </label>
            </div>
            <button class="done-btn" @click="showPassengers = false">Fatto</button>
          </div>
        </div>

        <button class="search-btn" @click="searchFlights">Cerca</button>
      </div>

      <div class="options">
        <label class="checkbox">
          <input type="checkbox" v-model="includeNearbyFrom" />
          <span>Includi aeroporti vicini</span>
        </label>
        <label class="checkbox">
          <input type="checkbox" v-model="includeNearbyTo" />
          <span>Includi aeroporti vicini</span>
        </label>
        <label class="checkbox">
          <input type="checkbox" v-model="addHotel" />
          <span>Aggiungi un hotel</span>
        </label>
      </div>

      <div class="options-row2">
        <label class="checkbox">
          <input type="checkbox" v-model="directFlights" />
          <span>Voli diretti</span>
        </label>
      </div>
    </div>

    <!-- Date Picker Modal -->
    <div v-if="showDatePicker" class="modal-overlay" @click="showDatePicker = false">
      <div class="date-picker" @click.stop>
        <h3>Seleziona data di partenza</h3>
        <input type="date" v-model="departureDate" @change="showDatePicker = false" />
      </div>
    </div>

    <div v-if="showReturnPicker" class="modal-overlay" @click="showReturnPicker = false">
      <div class="date-picker" @click.stop>
        <h3>Seleziona data di ritorno</h3>
        <input type="date" v-model="returnDate" @change="showReturnPicker = false" />
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FlightSearchForm',
  data() {
    return {
      tripType: 'oneway',
      fromLocation: '',
      toLocation: 'Ovunque',
      departureDate: '02/12/25',
      returnDate: '',
      adults: 5,
      children: 0,
      travelClass: 'economy',
      includeNearbyFrom: false,
      includeNearbyTo: false,
      addHotel: false,
      directFlights: false,
      showFromSuggestions: false,
      showToSuggestions: false,
      showDatePicker: false,
      showReturnPicker: false,
      showPassengers: false,
      airportSuggestions: [
        'Roma (FCO)',
        'Milano Malpensa (MXP)',
        'Venezia (VCE)',
        'Bologna (BLQ)',
        'Napoli (NAP)',
        'Palermo (PMO)',
        'Catania (CTA)',
        'Bari (BRI)',
        'Londra (LON)',
        'Parigi (PAR)',
        'Barcellona (BCN)',
        'New York (NYC)',
        'Tokyo (TYO)'
      ]
    }
  },
  computed: {
    passengersText() {
      const total = this.adults + this.children;
      const classText = this.travelClass === 'economy' ? 'Economy' :
          this.travelClass === 'premium' ? 'Premium Economy' :
              this.travelClass === 'business' ? 'Business' : 'First Class';
      return `${total} ${total === 1 ? 'viaggiatore' : 'viaggiatori'}, ${classText}`;
    },
    fromSuggestions() {
      if (!this.fromLocation) return this.airportSuggestions;
      return this.airportSuggestions.filter(airport =>
          airport.toLowerCase().includes(this.fromLocation.toLowerCase())
      );
    },
    toSuggestions() {
      if (!this.toLocation || this.toLocation === 'Ovunque') return this.airportSuggestions;
      return this.airportSuggestions.filter(airport =>
          airport.toLowerCase().includes(this.toLocation.toLowerCase())
      );
    }
  },
  methods: {
    incrementAdults() {
      if (this.adults < 9) this.adults++;
    },
    decrementAdults() {
      if (this.adults > 1) this.adults--;
    },
    incrementChildren() {
      if (this.children < 8) this.children++;
    },
    decrementChildren() {
      if (this.children > 0) this.children--;
    },
    swapLocations() {
      const temp = this.fromLocation;
      this.fromLocation = this.toLocation;
      this.toLocation = temp;
    },
    selectFrom(suggestion) {
      this.fromLocation = suggestion;
      this.showFromSuggestions = false;
    },
    selectTo(suggestion) {
      this.toLocation = suggestion;
      this.showToSuggestions = false;
    },
    hideFromSuggestions() {
      setTimeout(() => {
        this.showFromSuggestions = false;
      }, 200);
    },
    hideToSuggestions() {
      setTimeout(() => {
        this.showToSuggestions = false;
      }, 200);
    },
    searchFlights() {
      const searchData = {
        tripType: this.tripType,
        from: this.fromLocation,
        to: this.toLocation,
        departureDate: this.departureDate,
        returnDate: this.returnDate,
        adults: this.adults,
        children: this.children,
        travelClass: this.travelClass,
        includeNearbyFrom: this.includeNearbyFrom,
        includeNearbyTo: this.includeNearbyTo,
        addHotel: this.addHotel,
        directFlights: this.directFlights
      };
      console.log('Ricerca voli:', searchData);
      alert('Ricerca avviata! Controlla la console per i dettagli.');
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.skyscanner-container {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: linear-gradient(180deg, #0b2d4d 0%, #1a4d7a 100%);
  min-height: 100vh;
  color: white;
}

.header {
  padding: 20px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 24px;
  font-weight: 600;
}

.tabs {
  padding: 0 40px;
  display: flex;
  gap: 10px;
  margin-bottom: 40px;
}

.tab {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  padding: 12px 24px;
  border-radius: 24px;
  cursor: pointer;
  font-size: 16px;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: all 0.3s;
}

.tab:hover {
  background: rgba(255, 255, 255, 0.15);
}

.tab.active {
  background: #4285f4;
  border-color: #4285f4;
}

.icon {
  font-size: 20px;
}

.hero {
  padding: 0 40px 40px;
}

.hero h1 {
  font-size: 48px;
  font-weight: 400;
  line-height: 1.2;
}

.search-form {
  background: white;
  margin: 0 40px;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.trip-type {
  margin-bottom: 20px;
}

.trip-select {
  background: transparent;
  border: 1px solid #ddd;
  padding: 10px 15px;
  border-radius: 8px;
  font-size: 16px;
  color: #333;
  cursor: pointer;
  min-width: 200px;
}

.form-fields {
  display: grid;
  grid-template-columns: 1fr auto 1fr 1fr 1fr 1fr auto;
  gap: 10px;
  align-items: end;
  margin-bottom: 20px;
}

.field {
  position: relative;
  display: flex;
  flex-direction: column;
}

.field label {
  color: #666;
  font-size: 12px;
  margin-bottom: 5px;
  font-weight: 500;
}

.field input {
  padding: 14px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 16px;
  color: #333;
  background: white;
  cursor: pointer;
}

.field input:focus {
  outline: none;
  border-color: #4285f4;
}

.swap-btn {
  background: white;
  border: 1px solid #ddd;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  cursor: pointer;
  font-size: 20px;
  color: #666;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  margin-bottom: 0;
}

.swap-btn:hover {
  background: #f5f5f5;
  border-color: #4285f4;
  color: #4285f4;
}

.search-btn {
  background: #4285f4;
  color: white;
  border: none;
  padding: 14px 32px;
  border-radius: 8px;
  font-size: 18px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.search-btn:hover {
  background: #3367d6;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(66, 133, 244, 0.3);
}

.suggestions {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin-top: 4px;
  max-height: 200px;
  overflow-y: auto;
  z-index: 100;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.suggestion-item {
  padding: 12px;
  cursor: pointer;
  color: #333;
  transition: background 0.2s;
}

.suggestion-item:hover {
  background: #f5f5f5;
}

.passengers-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin-top: 4px;
  padding: 20px;
  z-index: 100;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  min-width: 300px;
}

.passenger-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
  color: #333;
}

.counter {
  display: flex;
  align-items: center;
  gap: 15px;
}

.counter button {
  background: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  cursor: pointer;
  font-size: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.counter button:hover {
  background: #e0e0e0;
}

.class-selection {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #eee;
}

.class-selection label {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #333;
  cursor: pointer;
}

.class-selection input[type="radio"] {
  cursor: pointer;
}

.done-btn {
  width: 100%;
  background: #4285f4;
  color: white;
  border: none;
  padding: 10px;
  border-radius: 6px;
  margin-top: 15px;
  cursor: pointer;
  font-weight: 600;
}

.done-btn:hover {
  background: #3367d6;
}

.options {
  display: flex;
  gap: 30px;
  color: #333;
}

.options-row2 {
  margin-top: 10px;
  color: #333;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
}

.checkbox input[type="checkbox"] {
  cursor: pointer;
  width: 18px;
  height: 18px;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.date-picker {
  background: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
}

.date-picker h3 {
  color: #333;
  margin-bottom: 20px;
}

.date-picker input[type="date"] {
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 16px;
  min-width: 200px;
}

@media (max-width: 1200px) {
  .form-fields {
    grid-template-columns: 1fr;
  }

  .swap-btn {
    justify-self: start;
  }

  .hero h1 {
    font-size: 32px;
  }
}
</style>