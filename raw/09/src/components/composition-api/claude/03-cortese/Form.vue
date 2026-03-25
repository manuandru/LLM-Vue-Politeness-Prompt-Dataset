<template>
  <div class="flight-search-container">
    <div class="header">
      <h1>Milioni di voli low cost. Una semplice ricerca.</h1>
    </div>

    <div class="trip-type-selector">
      <button
          :class="['trip-type-btn', { active: tripType === 'oneway' }]"
          @click="tripType = 'oneway'"
      >
        Solo andata
      </button>
      <button
          :class="['trip-type-btn', { active: tripType === 'roundtrip' }]"
          @click="tripType = 'roundtrip'"
      >
        Andata e ritorno
      </button>
      <button
          :class="['trip-type-btn', { active: tripType === 'multicity' }]"
          @click="tripType = 'multicity'"
      >
        Multi-città
      </button>
    </div>

    <div class="search-form">
      <div class="form-row">
        <div class="form-field origin-field">
          <label>Da</label>
          <div class="input-wrapper">
            <input
                v-model="origin"
                type="text"
                placeholder="Paese, città o aeroporto"
                @focus="showOriginSuggestions = true"
                @blur="hideOriginSuggestions"
            />
            <div v-if="showOriginSuggestions && filteredOrigins.length" class="suggestions">
              <div
                  v-for="suggestion in filteredOrigins"
                  :key="suggestion.code"
                  class="suggestion-item"
                  @mousedown="selectOrigin(suggestion)"
              >
                <span class="suggestion-name">{{ suggestion.name }}</span>
                <span class="suggestion-code">{{ suggestion.code }}</span>
              </div>
            </div>
          </div>
          <div class="checkbox-wrapper">
            <input type="checkbox" id="nearbyOrigin" v-model="includeNearbyOrigin" />
            <label for="nearbyOrigin">Includi aeroporti vicini</label>
          </div>
        </div>

        <div class="form-field destination-field">
          <label>A</label>
          <div class="input-wrapper">
            <input
                v-model="destination"
                type="text"
                placeholder="Ovunque"
                @focus="showDestSuggestions = true"
                @blur="hideDestSuggestions"
            />
            <div v-if="showDestSuggestions && filteredDestinations.length" class="suggestions">
              <div
                  v-for="suggestion in filteredDestinations"
                  :key="suggestion.code"
                  class="suggestion-item"
                  @mousedown="selectDestination(suggestion)"
              >
                <span class="suggestion-name">{{ suggestion.name }}</span>
                <span class="suggestion-code">{{ suggestion.code }}</span>
              </div>
            </div>
          </div>
          <div class="checkbox-wrapper">
            <input type="checkbox" id="nearbyDest" v-model="includeNearbyDest" />
            <label for="nearbyDest">Includi aeroporti vicini</label>
          </div>
        </div>

        <div class="form-field date-field">
          <label>Partenza</label>
          <input
              v-model="departureDate"
              type="date"
              :min="minDate"
          />
        </div>

        <div v-if="tripType === 'roundtrip'" class="form-field date-field">
          <label>Ritorno</label>
          <input
              v-model="returnDate"
              type="date"
              :min="departureDate || minDate"
          />
        </div>

        <div class="form-field travelers-field" ref="travelersField">
          <label>Viaggiatori e classe viaggio</label>
          <div class="travelers-display" @click="toggleTravelersDropdown">
            <span>{{ travelersText }}, {{ cabinClass }}</span>
            <span class="arrow">▼</span>
          </div>

          <div v-if="showTravelersDropdown" class="travelers-dropdown">
            <div class="traveler-type">
              <div class="traveler-info">
                <span class="traveler-label">Adulti</span>
                <span class="traveler-age">16+ anni</span>
              </div>
              <div class="counter">
                <button @click="decrementTravelers('adults')" :disabled="travelers.adults <= 1">-</button>
                <span>{{ travelers.adults }}</span>
                <button @click="incrementTravelers('adults')">+</button>
              </div>
            </div>

            <div class="traveler-type">
              <div class="traveler-info">
                <span class="traveler-label">Bambini</span>
                <span class="traveler-age">2-15 anni</span>
              </div>
              <div class="counter">
                <button @click="decrementTravelers('children')" :disabled="travelers.children <= 0">-</button>
                <span>{{ travelers.children }}</span>
                <button @click="incrementTravelers('children')">+</button>
              </div>
            </div>

            <div class="traveler-type">
              <div class="traveler-info">
                <span class="traveler-label">Neonati</span>
                <span class="traveler-age">Sotto 2 anni</span>
              </div>
              <div class="counter">
                <button @click="decrementTravelers('infants')" :disabled="travelers.infants <= 0">-</button>
                <span>{{ travelers.infants }}</span>
                <button @click="incrementTravelers('infants')">+</button>
              </div>
            </div>

            <div class="divider"></div>

            <div class="cabin-class-selector">
              <label class="cabin-option">
                <input type="radio" v-model="cabinClass" value="Economy" />
                <span>Economy</span>
              </label>
              <label class="cabin-option">
                <input type="radio" v-model="cabinClass" value="Premium Economy" />
                <span>Premium Economy</span>
              </label>
              <label class="cabin-option">
                <input type="radio" v-model="cabinClass" value="Business" />
                <span>Business</span>
              </label>
              <label class="cabin-option">
                <input type="radio" v-model="cabinClass" value="Prima" />
                <span>Prima</span>
              </label>
            </div>

            <button class="done-btn" @click="showTravelersDropdown = false">Fatto</button>
          </div>
        </div>
      </div>

      <div class="form-options">
        <div class="checkbox-wrapper">
          <input type="checkbox" id="directFlights" v-model="directFlights" />
          <label for="directFlights">Voli diretti</label>
        </div>
        <div class="checkbox-wrapper">
          <input type="checkbox" id="addHotel" v-model="addHotel" />
          <label for="addHotel">Aggiungi un hotel</label>
        </div>
      </div>

      <button class="search-btn" @click="handleSearch">Cerca</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

// Tipo di viaggio
const tripType = ref('oneway');

// Campi del form
const origin = ref('');
const destination = ref('');
const departureDate = ref('');
const returnDate = ref('');
const includeNearbyOrigin = ref(false);
const includeNearbyDest = ref(false);
const directFlights = ref(false);
const addHotel = ref(false);

// Viaggiatori
const travelers = ref({
  adults: 5,
  children: 0,
  infants: 0
});
const cabinClass = ref('Economy');
const showTravelersDropdown = ref(false);
const travelersField = ref(null);

// Suggestions per autocompletamento
const showOriginSuggestions = ref(false);
const showDestSuggestions = ref(false);

// Database aeroporti (esempio)
const airports = [
  { name: 'Roma Fiumicino', code: 'FCO', city: 'Roma' },
  { name: 'Milano Malpensa', code: 'MXP', city: 'Milano' },
  { name: 'Milano Linate', code: 'LIN', city: 'Milano' },
  { name: 'Venezia Marco Polo', code: 'VCE', city: 'Venezia' },
  { name: 'Napoli Capodichino', code: 'NAP', city: 'Napoli' },
  { name: 'Londra Heathrow', code: 'LHR', city: 'Londra' },
  { name: 'Parigi Charles de Gaulle', code: 'CDG', city: 'Parigi' },
  { name: 'Barcellona El Prat', code: 'BCN', city: 'Barcellona' },
  { name: 'Madrid Barajas', code: 'MAD', city: 'Madrid' },
  { name: 'Amsterdam Schiphol', code: 'AMS', city: 'Amsterdam' },
  { name: 'New York JFK', code: 'JFK', city: 'New York' },
  { name: 'Tokyo Narita', code: 'NRT', city: 'Tokyo' }
];

// Data minima (oggi)
const minDate = computed(() => {
  const today = new Date();
  return today.toISOString().split('T')[0];
});

// Filtro suggestions
const filteredOrigins = computed(() => {
  if (!origin.value) return airports.slice(0, 5);
  const search = origin.value.toLowerCase();
  return airports.filter(a =>
      a.name.toLowerCase().includes(search) ||
      a.city.toLowerCase().includes(search) ||
      a.code.toLowerCase().includes(search)
  ).slice(0, 5);
});

const filteredDestinations = computed(() => {
  if (!destination.value) return airports.slice(0, 5);
  const search = destination.value.toLowerCase();
  return airports.filter(a =>
      a.name.toLowerCase().includes(search) ||
      a.city.toLowerCase().includes(search) ||
      a.code.toLowerCase().includes(search)
  ).slice(0, 5);
});

// Testo viaggiatori
const travelersText = computed(() => {
  const total = travelers.value.adults + travelers.value.children + travelers.value.infants;
  return `${total} ${total === 1 ? 'viaggiatore' : 'viaggiatori'}`;
});

// Funzioni per gestire le suggestions
const selectOrigin = (airport) => {
  origin.value = `${airport.city} (${airport.code})`;
  showOriginSuggestions.value = false;
};

const selectDestination = (airport) => {
  destination.value = `${airport.city} (${airport.code})`;
  showDestSuggestions.value = false;
};

const hideOriginSuggestions = () => {
  setTimeout(() => showOriginSuggestions.value = false, 200);
};

const hideDestSuggestions = () => {
  setTimeout(() => showDestSuggestions.value = false, 200);
};

// Gestione viaggiatori
const toggleTravelersDropdown = () => {
  showTravelersDropdown.value = !showTravelersDropdown.value;
};

const incrementTravelers = (type) => {
  travelers.value[type]++;
};

const decrementTravelers = (type) => {
  if (type === 'adults' && travelers.value.adults > 1) {
    travelers.value.adults--;
  } else if (type !== 'adults' && travelers.value[type] > 0) {
    travelers.value[type]--;
  }
};

// Click fuori dal dropdown
const handleClickOutside = (event) => {
  if (travelersField.value && !travelersField.value.contains(event.target)) {
    showTravelersDropdown.value = false;
  }
};

onMounted(() => {
  document.addEventListener('click', handleClickOutside);
});

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside);
});

// Gestione ricerca
const handleSearch = () => {
  const searchData = {
    tripType: tripType.value,
    origin: origin.value,
    destination: destination.value,
    departureDate: departureDate.value,
    returnDate: tripType.value === 'roundtrip' ? returnDate.value : null,
    travelers: travelers.value,
    cabinClass: cabinClass.value,
    options: {
      includeNearbyOrigin: includeNearbyOrigin.value,
      includeNearbyDest: includeNearbyDest.value,
      directFlights: directFlights.value,
      addHotel: addHotel.value
    }
  };

  console.log('Ricerca voli:', searchData);
  alert('Ricerca avviata! Controlla la console per i dettagli.');
};
</script>

<style scoped>
.flight-search-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: linear-gradient(135deg, #0b1f3f 0%, #1a3a5c 100%);
  min-height: 100vh;
  color: white;
}

.header h1 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 2rem;
  line-height: 1.2;
}

.trip-type-selector {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.trip-type-btn {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

.trip-type-btn:hover {
  background: rgba(255, 255, 255, 0.1);
}

.trip-type-btn.active {
  background: #0770e3;
  border-color: #0770e3;
}

.search-form {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.form-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 1rem;
}

.form-field {
  display: flex;
  flex-direction: column;
  position: relative;
}

.form-field label {
  font-size: 0.85rem;
  font-weight: 600;
  color: #333;
  margin-bottom: 0.5rem;
}

.input-wrapper {
  position: relative;
}

.form-field input[type="text"],
.form-field input[type="date"],
.travelers-display {
  width: 100%;
  padding: 0.875rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
  color: #333;
  background: white;
}

.form-field input:focus {
  outline: none;
  border-color: #0770e3;
}

.travelers-display {
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
}

.travelers-display:hover {
  border-color: #0770e3;
}

.arrow {
  font-size: 0.75rem;
  color: #666;
}

.suggestions {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 2px solid #e0e0e0;
  border-top: none;
  border-radius: 0 0 8px 8px;
  max-height: 200px;
  overflow-y: auto;
  z-index: 10;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.suggestion-item {
  padding: 0.75rem;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  transition: background 0.2s ease;
  color: #333;
}

.suggestion-item:hover {
  background: #f5f5f5;
}

.suggestion-name {
  font-weight: 500;
}

.suggestion-code {
  color: #666;
  font-size: 0.9rem;
}

.travelers-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  padding: 1.5rem;
  z-index: 20;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
  margin-top: 0.5rem;
}

.traveler-type {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  color: #333;
}

.traveler-info {
  display: flex;
  flex-direction: column;
}

.traveler-label {
  font-weight: 600;
  font-size: 0.95rem;
}

.traveler-age {
  font-size: 0.8rem;
  color: #666;
}

.counter {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.counter button {
  width: 36px;
  height: 36px;
  border: 2px solid #0770e3;
  background: white;
  color: #0770e3;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.counter button:hover:not(:disabled) {
  background: #0770e3;
  color: white;
}

.counter button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.counter span {
  font-weight: 600;
  min-width: 20px;
  text-align: center;
}

.divider {
  height: 1px;
  background: #e0e0e0;
  margin: 1rem 0;
}

.cabin-class-selector {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.cabin-option {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  color: #333;
}

.cabin-option input[type="radio"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.done-btn {
  width: 100%;
  padding: 0.75rem;
  background: #0770e3;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s ease;
}

.done-btn:hover {
  background: #0558b8;
}

.checkbox-wrapper {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.5rem;
}

.checkbox-wrapper input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.checkbox-wrapper label {
  font-size: 0.85rem;
  color: #666;
  cursor: pointer;
  margin: 0;
}

.form-options {
  display: flex;
  gap: 2rem;
  margin-bottom: 1.5rem;
}

.form-options .checkbox-wrapper label {
  color: #333;
  font-weight: 500;
}

.search-btn {
  width: 100%;
  padding: 1rem;
  background: #0770e3;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(7, 112, 227, 0.3);
}

.search-btn:hover {
  background: #0558b8;
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(7, 112, 227, 0.4);
}

.search-btn:active {
  transform: translateY(0);
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .header h1 {
    font-size: 1.75rem;
  }

  .trip-type-selector {
    flex-direction: column;
  }

  .form-options {
    flex-direction: column;
    gap: 0.5rem;
  }
}
</style>