<template>
  <div class="skyscanner-container">
    <header class="header">
      <div class="logo">
        <svg width="32" height="32" viewBox="0 0 32 32" fill="white">
          <path d="M16 4l4 8h8l-6.5 6 2.5 9-8-5-8 5 2.5-9L4 12h8z"/>
        </svg>
        <span class="logo-text">Skyscanner</span>
      </div>
      <nav class="nav">
        <span>Assistenza</span>
        <span>🌐</span>
        <span>♡</span>
        <span>👤 Accedi</span>
      </nav>
    </header>

    <div class="tabs">
      <button class="tab active">
        ✈️ Voli
      </button>
      <button class="tab">
        🏨 Hotel
      </button>
      <button class="tab">
        🚗 Noleggio auto
      </button>
    </div>

    <div class="content">
      <h1 class="title">Milioni di voli low cost. Una semplice ricerca.</h1>

      <div class="trip-type">
        <select v-model="tripType" class="trip-select">
          <option value="oneway">Solo andata</option>
          <option value="return">Andata e ritorno</option>
          <option value="multi">Multi-città</option>
        </select>
      </div>

      <form @submit.prevent="handleSearch" class="search-form">
        <div class="form-row">
          <div class="input-group">
            <label class="input-label">Da</label>
            <input
                v-model="departure"
                type="text"
                placeholder="Paese, città o aeroporto"
                class="form-input"
            />
          </div>

          <div class="input-group">
            <label class="input-label">A</label>
            <input
                v-model="destination"
                type="text"
                placeholder="Ovunque"
                class="form-input"
            />
          </div>

          <div class="input-group">
            <label class="input-label">Partenza</label>
            <input
                v-model="departureDate"
                type="date"
                class="form-input"
            />
          </div>

          <div class="input-group" v-if="tripType === 'return'">
            <label class="input-label">Ritorno</label>
            <input
                v-model="returnDate"
                type="date"
                class="form-input"
            />
          </div>

          <div class="input-group travelers-group">
            <label class="input-label">Viaggiatori e classe viaggio</label>
            <div class="travelers-input" @click="showTravelersDropdown = !showTravelersDropdown">
              <span>{{ travelers }} viaggiator{{ travelers > 1 ? 'i' : 'e' }}, {{ travelClass }}</span>
              <span class="dropdown-arrow">▼</span>
            </div>

            <div v-if="showTravelersDropdown" class="travelers-dropdown">
              <div class="travelers-control">
                <span>Viaggiatori</span>
                <div class="counter">
                  <button type="button" @click="decrementTravelers" class="counter-btn">−</button>
                  <span class="counter-value">{{ travelers }}</span>
                  <button type="button" @click="incrementTravelers" class="counter-btn">+</button>
                </div>
              </div>

              <div class="class-selection">
                <label class="class-option">
                  <input type="radio" v-model="travelClass" value="Economy" />
                  <span>Economy</span>
                </label>
                <label class="class-option">
                  <input type="radio" v-model="travelClass" value="Premium Economy" />
                  <span>Premium Economy</span>
                </label>
                <label class="class-option">
                  <input type="radio" v-model="travelClass" value="Business" />
                  <span>Business</span>
                </label>
                <label class="class-option">
                  <input type="radio" v-model="travelClass" value="First Class" />
                  <span>First Class</span>
                </label>
              </div>
            </div>
          </div>

          <button type="submit" class="search-button">
            Cerca
          </button>
        </div>

        <div class="options-row">
          <label class="checkbox-label">
            <input type="checkbox" v-model="includeNearbyDeparture" />
            <span>Includi aeroporti vicini</span>
          </label>

          <label class="checkbox-label">
            <input type="checkbox" v-model="includeNearbyDestination" />
            <span>Includi aeroporti vicini</span>
          </label>

          <label class="checkbox-label">
            <input type="checkbox" v-model="addHotel" />
            <span>Aggiungi un hotel</span>
          </label>
        </div>

        <div class="options-row">
          <label class="checkbox-label">
            <input type="checkbox" v-model="directFlights" />
            <span>Voli diretti</span>
          </label>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const tripType = ref('oneway');
const departure = ref('');
const destination = ref('Ovunque');
const departureDate = ref('2025-12-02');
const returnDate = ref('');
const travelers = ref(5);
const travelClass = ref('Economy');
const includeNearbyDeparture = ref(false);
const includeNearbyDestination = ref(false);
const addHotel = ref(false);
const directFlights = ref(false);
const showTravelersDropdown = ref(false);

const incrementTravelers = () => {
  if (travelers.value < 8) {
    travelers.value++;
  }
};

const decrementTravelers = () => {
  if (travelers.value > 1) {
    travelers.value--;
  }
};

const handleSearch = () => {
  const searchData = {
    tripType: tripType.value,
    departure: departure.value,
    destination: destination.value,
    departureDate: departureDate.value,
    returnDate: returnDate.value,
    travelers: travelers.value,
    travelClass: travelClass.value,
    includeNearbyDeparture: includeNearbyDeparture.value,
    includeNearbyDestination: includeNearbyDestination.value,
    addHotel: addHotel.value,
    directFlights: directFlights.value
  };

  console.log('Ricerca voli con parametri:', searchData);
  alert('Ricerca avviata! Controlla la console per i dettagli.');
};
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.skyscanner-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #0c1e3d 0%, #1a3a5c 100%);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  color: white;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-text {
  font-size: 24px;
  font-weight: 600;
}

.nav {
  display: flex;
  gap: 30px;
  align-items: center;
  font-size: 14px;
}

.nav span {
  cursor: pointer;
}

.tabs {
  display: flex;
  gap: 10px;
  padding: 0 40px;
  margin-top: 20px;
}

.tab {
  background: transparent;
  border: none;
  color: white;
  padding: 12px 24px;
  border-radius: 24px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s;
}

.tab.active {
  background: #2d5a8e;
}

.tab:hover:not(.active) {
  background: rgba(255, 255, 255, 0.1);
}

.content {
  padding: 40px;
  max-width: 1400px;
  margin: 0 auto;
}

.title {
  font-size: 42px;
  font-weight: 400;
  margin-bottom: 30px;
  line-height: 1.2;
}

.trip-type {
  margin-bottom: 20px;
}

.trip-select {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 10px 15px;
  border-radius: 8px;
  font-size: 14px;
  cursor: pointer;
  min-width: 150px;
}

.trip-select option {
  background: #1a3a5c;
  color: white;
}

.search-form {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 20px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr auto;
  gap: 15px;
  margin-bottom: 15px;
}

.input-group {
  display: flex;
  flex-direction: column;
  position: relative;
}

.input-label {
  font-size: 12px;
  margin-bottom: 5px;
  color: rgba(255, 255, 255, 0.8);
}

.form-input {
  background: white;
  border: 2px solid transparent;
  border-radius: 8px;
  padding: 12px 15px;
  font-size: 16px;
  color: #333;
  outline: none;
  transition: border-color 0.3s;
}

.form-input:focus {
  border-color: #00a698;
}

.travelers-group {
  position: relative;
}

.travelers-input {
  background: white;
  border: 2px solid transparent;
  border-radius: 8px;
  padding: 12px 15px;
  font-size: 16px;
  color: #333;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  min-width: 250px;
}

.dropdown-arrow {
  font-size: 12px;
}

.travelers-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
  padding: 20px;
  margin-top: 5px;
  z-index: 100;
  color: #333;
}

.travelers-control {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.counter {
  display: flex;
  align-items: center;
  gap: 15px;
}

.counter-btn {
  background: #e0e0e0;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  font-size: 20px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.3s;
}

.counter-btn:hover {
  background: #d0d0d0;
}

.counter-value {
  font-size: 18px;
  font-weight: 600;
  min-width: 30px;
  text-align: center;
}

.class-selection {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.class-option {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  padding: 8px;
  border-radius: 6px;
  transition: background 0.3s;
}

.class-option:hover {
  background: #f5f5f5;
}

.class-option input[type="radio"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.search-button {
  background: #0770e3;
  border: none;
  border-radius: 8px;
  padding: 12px 40px;
  font-size: 18px;
  font-weight: 600;
  color: white;
  cursor: pointer;
  transition: background 0.3s;
  align-self: end;
}

.search-button:hover {
  background: #0557b8;
}

.options-row {
  display: flex;
  gap: 30px;
  margin-top: 10px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

@media (max-width: 1200px) {
  .form-row {
    grid-template-columns: 1fr 1fr;
  }

  .search-button {
    grid-column: 1 / -1;
  }
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .title {
    font-size: 28px;
  }

  .options-row {
    flex-direction: column;
    gap: 15px;
  }
}
</style>