<template>
  <div class="flight-search-container">
    <header class="header">
      <div class="logo">
        <svg width="40" height="40" viewBox="0 0 40 40" fill="none">
          <path d="M20 5L25 15H35L27 22L30 32L20 26L10 32L13 22L5 15H15L20 5Z" fill="white"/>
        </svg>
        <span class="brand">Skyscanner</span>
      </div>
      <nav class="nav-links">
        <a href="#" class="nav-link">Assistenza</a>
        <a href="#" class="nav-link">🌐</a>
        <a href="#" class="nav-link">❤️</a>
        <a href="#" class="nav-link">👤 Accedi</a>
      </nav>
    </header>

    <div class="tabs">
      <button class="tab active">✈️ Voli</button>
      <button class="tab">🏨 Hotel</button>
      <button class="tab">🚗 Noleggio auto</button>
    </div>

    <h1 class="title">Milioni di voli low cost. Una semplice ricerca.</h1>

    <div class="trip-type">
      <select v-model="tripType" class="trip-select">
        <option value="roundtrip">Andata e ritorno</option>
        <option value="oneway">Solo andata</option>
        <option value="multicity">Più destinazioni</option>
      </select>
    </div>

    <div class="search-form">
      <div class="input-group origin">
        <label class="input-label">Da</label>
        <input
            v-model="origin"
            type="text"
            placeholder="Paese, città o aeroporto"
            class="search-input"
        />
      </div>

      <div class="input-group destination">
        <label class="input-label">A</label>
        <input
            v-model="destination"
            type="text"
            placeholder="Ovunque"
            class="search-input"
        />
      </div>

      <div class="input-group date" @click="toggleDatePicker('departure')">
        <label class="input-label">Partenza</label>
        <div class="date-display">{{ formatDate(departureDate) }}</div>
      </div>

      <div v-if="tripType === 'roundtrip'" class="input-group date" @click="toggleDatePicker('return')">
        <label class="input-label">Ritorno</label>
        <div class="date-display">{{ formatDate(returnDate) }}</div>
      </div>

      <div class="input-group travelers" @click="toggleTravelersDropdown">
        <label class="input-label">Viaggiatori e classe viaggio</label>
        <div class="travelers-display">
          {{ totalTravelers }} {{ totalTravelers === 1 ? 'viaggiatore' : 'viaggiatori' }}, {{ cabinClass }}
        </div>
      </div>

      <button class="search-button" @click="handleSearch">Cerca</button>
    </div>

    <!-- Date Picker Modal -->
    <div v-if="showDatePicker" class="modal-overlay" @click="closeDatePicker">
      <div class="date-picker-modal" @click.stop>
        <div class="modal-header">
          <h3>{{ datePickerType === 'departure' ? 'Seleziona data di partenza' : 'Seleziona data di ritorno' }}</h3>
          <button @click="closeDatePicker" class="close-btn">✕</button>
        </div>
        <div class="calendar">
          <div class="calendar-header">
            <button @click="previousMonth" class="month-nav">‹</button>
            <span class="month-year">{{ currentMonthName }} {{ currentYear }}</span>
            <button @click="nextMonth" class="month-nav">›</button>
          </div>
          <div class="weekdays">
            <div v-for="day in weekdays" :key="day" class="weekday">{{ day }}</div>
          </div>
          <div class="days-grid">
            <div
                v-for="(day, index) in calendarDays"
                :key="index"
                :class="['day', {
                'empty': !day,
                'selected': day && isSelectedDate(day),
                'disabled': day && isPastDate(day)
              }]"
                @click="day && !isPastDate(day) && selectDate(day)"
            >
              {{ day }}
            </div>
          </div>
        </div>
        <div class="modal-footer">
          <button @click="closeDatePicker" class="confirm-btn">Conferma</button>
        </div>
      </div>
    </div>

    <!-- Travelers Dropdown -->
    <div v-if="showTravelersDropdown" class="modal-overlay" @click="closeTravelersDropdown">
      <div class="travelers-modal" @click.stop>
        <div class="modal-header">
          <h3>Viaggiatori e classe</h3>
          <button @click="closeTravelersDropdown" class="close-btn">✕</button>
        </div>

        <div class="traveler-section">
          <div class="traveler-row">
            <div class="traveler-info">
              <div class="traveler-type">Adulti</div>
              <div class="traveler-age">Dai 18 anni</div>
            </div>
            <div class="counter">
              <button @click="decrementTraveler('adults')" :disabled="travelers.adults <= 1" class="counter-btn">−</button>
              <span class="counter-value">{{ travelers.adults }}</span>
              <button @click="incrementTraveler('adults')" :disabled="totalTravelers >= 9" class="counter-btn">+</button>
            </div>
          </div>

          <div class="traveler-row">
            <div class="traveler-info">
              <div class="traveler-type">Bambini</div>
              <div class="traveler-age">2-17 anni</div>
            </div>
            <div class="counter">
              <button @click="decrementTraveler('children')" :disabled="travelers.children <= 0" class="counter-btn">−</button>
              <span class="counter-value">{{ travelers.children }}</span>
              <button @click="incrementTraveler('children')" :disabled="totalTravelers >= 9" class="counter-btn">+</button>
            </div>
          </div>

          <div class="traveler-row">
            <div class="traveler-info">
              <div class="traveler-type">Neonati</div>
              <div class="traveler-age">Sotto i 2 anni</div>
            </div>
            <div class="counter">
              <button @click="decrementTraveler('infants')" :disabled="travelers.infants <= 0" class="counter-btn">−</button>
              <span class="counter-value">{{ travelers.infants }}</span>
              <button @click="incrementTraveler('infants')" :disabled="totalTravelers >= 9" class="counter-btn">+</button>
            </div>
          </div>
        </div>

        <div class="cabin-section">
          <h4>Classe di viaggio</h4>
          <div class="cabin-options">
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
              <input type="radio" v-model="cabinClass" value="First Class" />
              <span>First Class</span>
            </label>
          </div>
        </div>

        <div class="modal-footer">
          <button @click="closeTravelersDropdown" class="confirm-btn">Conferma</button>
        </div>
      </div>
    </div>

    <div class="options">
      <label class="checkbox-label">
        <input type="checkbox" v-model="includeNearbyOrigin" />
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

    <div class="options">
      <label class="checkbox-label">
        <input type="checkbox" v-model="directFlights" />
        <span>Voli diretti</span>
      </label>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FlightSearchForm',

  data() {
    return {
      tripType: 'roundtrip',
      origin: '',
      destination: 'Ovunque',
      departureDate: new Date(2025, 11, 2), // 02/12/2025
      returnDate: null,
      travelers: {
        adults: 5,
        children: 0,
        infants: 0
      },
      cabinClass: 'Economy',
      includeNearbyOrigin: false,
      includeNearbyDestination: false,
      addHotel: false,
      directFlights: false,
      showDatePicker: false,
      datePickerType: null,
      currentMonth: new Date().getMonth(),
      currentYear: new Date().getFullYear(),
      showTravelersDropdown: false,
      weekdays: ['Lun', 'Mar', 'Mer', 'Gio', 'Ven', 'Sab', 'Dom']
    };
  },

  computed: {
    totalTravelers() {
      return this.travelers.adults + this.travelers.children + this.travelers.infants;
    },

    currentMonthName() {
      const months = [
        'Gennaio', 'Febbraio', 'Marzo', 'Aprile', 'Maggio', 'Giugno',
        'Luglio', 'Agosto', 'Settembre', 'Ottobre', 'Novembre', 'Dicembre'
      ];
      return months[this.currentMonth];
    },

    calendarDays() {
      const firstDay = new Date(this.currentYear, this.currentMonth, 1);
      const lastDay = new Date(this.currentYear, this.currentMonth + 1, 0);
      const startingDayOfWeek = (firstDay.getDay() + 6) % 7;
      const days = [];

      for (let i = 0; i < startingDayOfWeek; i++) {
        days.push(null);
      }

      for (let day = 1; day <= lastDay.getDate(); day++) {
        days.push(day);
      }

      return days;
    }
  },

  methods: {
    formatDate(date) {
      if (!date) return 'Seleziona data';
      const options = { day: '2-digit', month: '2-digit', year: '2-digit' };
      return date.toLocaleDateString('it-IT', options);
    },

    toggleDatePicker(type) {
      this.datePickerType = type;
      this.showDatePicker = true;
      const dateToShow = type === 'departure' ? this.departureDate : this.returnDate;
      if (dateToShow) {
        this.currentMonth = dateToShow.getMonth();
        this.currentYear = dateToShow.getFullYear();
      }
    },

    closeDatePicker() {
      this.showDatePicker = false;
    },

    selectDate(day) {
      const selectedDate = new Date(this.currentYear, this.currentMonth, day);
      if (this.datePickerType === 'departure') {
        this.departureDate = selectedDate;
        if (this.returnDate && this.returnDate < selectedDate) {
          this.returnDate = null;
        }
      } else {
        this.returnDate = selectedDate;
      }
    },

    isSelectedDate(day) {
      const date = new Date(this.currentYear, this.currentMonth, day);
      const compareDate = this.datePickerType === 'departure' ? this.departureDate : this.returnDate;
      return compareDate && date.toDateString() === compareDate.toDateString();
    },

    isPastDate(day) {
      const date = new Date(this.currentYear, this.currentMonth, day);
      const today = new Date();
      today.setHours(0, 0, 0, 0);

      if (this.datePickerType === 'return' && this.departureDate) {
        return date < this.departureDate;
      }

      return date < today;
    },

    previousMonth() {
      if (this.currentMonth === 0) {
        this.currentMonth = 11;
        this.currentYear--;
      } else {
        this.currentMonth--;
      }
    },

    nextMonth() {
      if (this.currentMonth === 11) {
        this.currentMonth = 0;
        this.currentYear++;
      } else {
        this.currentMonth++;
      }
    },

    toggleTravelersDropdown() {
      this.showTravelersDropdown = !this.showTravelersDropdown;
    },

    closeTravelersDropdown() {
      this.showTravelersDropdown = false;
    },

    incrementTraveler(type) {
      if (this.totalTravelers < 9) {
        this.travelers[type]++;
      }
    },

    decrementTraveler(type) {
      if (type === 'adults' && this.travelers.adults > 1) {
        this.travelers.adults--;
      } else if (type !== 'adults' && this.travelers[type] > 0) {
        this.travelers[type]--;
      }
    },

    handleSearch() {
      const searchData = {
        tripType: this.tripType,
        origin: this.origin,
        destination: this.destination,
        departureDate: this.departureDate,
        returnDate: this.returnDate,
        travelers: { ...this.travelers },
        cabinClass: this.cabinClass,
        includeNearbyOrigin: this.includeNearbyOrigin,
        includeNearbyDestination: this.includeNearbyDestination,
        addHotel: this.addHotel,
        directFlights: this.directFlights
      };

      console.log('Ricerca voli:', searchData);
      alert('Ricerca in corso...\nDati: ' + JSON.stringify(searchData, null, 2));
    }
  }
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.flight-search-container {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: linear-gradient(180deg, #00263e 0%, #003d5c 100%);
  min-height: 100vh;
  color: white;
  padding: 0;
  margin: 0;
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
  gap: 12px;
}

.brand {
  font-size: 24px;
  font-weight: 600;
}

.nav-links {
  display: flex;
  gap: 24px;
  align-items: center;
}

.nav-link {
  color: white;
  text-decoration: none;
  font-size: 14px;
}

.tabs {
  display: flex;
  gap: 8px;
  padding: 0 40px;
  margin: 20px 0;
}

.tab {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 12px 24px;
  border-radius: 24px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
}

.tab.active {
  background: #0770e3;
  border-color: #0770e3;
}

.tab:hover {
  background: rgba(255, 255, 255, 0.1);
}

.title {
  font-size: 48px;
  font-weight: 700;
  padding: 40px 40px 20px;
  margin: 0;
  line-height: 1.2;
}

.trip-type {
  padding: 0 40px;
  margin-bottom: 20px;
}

.trip-select {
  background: rgba(255, 255, 255, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 12px 16px;
  border-radius: 8px;
  font-size: 14px;
  cursor: pointer;
  min-width: 180px;
}

.trip-select option {
  background: #003d5c;
  color: white;
}

.search-form {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr 1fr auto;
  gap: 16px;
  padding: 0 40px;
  margin-bottom: 20px;
}

.input-group {
  background: white;
  border-radius: 8px;
  padding: 12px 16px;
  cursor: pointer;
  transition: all 0.2s;
}

.input-group:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.input-label {
  display: block;
  font-size: 11px;
  color: #666;
  margin-bottom: 4px;
  font-weight: 500;
}

.search-input {
  border: none;
  outline: none;
  font-size: 16px;
  color: #000;
  width: 100%;
  background: transparent;
}

.search-input::placeholder {
  color: #999;
}

.date-display,
.travelers-display {
  font-size: 16px;
  color: #000;
  font-weight: 500;
}

.search-button {
  background: #0770e3;
  border: none;
  border-radius: 8px;
  color: white;
  font-size: 18px;
  font-weight: 600;
  padding: 0 32px;
  cursor: pointer;
  transition: all 0.3s;
  white-space: nowrap;
}

.search-button:hover {
  background: #0557b3;
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(7, 112, 227, 0.4);
}

.options {
  padding: 0 40px;
  margin-bottom: 12px;
  display: flex;
  gap: 24px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
}

.checkbox-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.date-picker-modal,
.travelers-modal {
  background: white;
  border-radius: 16px;
  padding: 24px;
  max-width: 500px;
  width: 90%;
  color: #000;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.modal-header h3 {
  margin: 0;
  font-size: 20px;
  font-weight: 600;
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #666;
  padding: 0;
  width: 32px;
  height: 32px;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.month-nav {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  padding: 4px 12px;
  color: #0770e3;
}

.month-year {
  font-size: 18px;
  font-weight: 600;
}

.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px;
  margin-bottom: 12px;
}

.weekday {
  text-align: center;
  font-size: 12px;
  font-weight: 600;
  color: #666;
  padding: 8px;
}

.days-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 8px;
}

.day {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.day:not(.empty):not(.disabled):hover {
  background: #e3f2fd;
}

.day.selected {
  background: #0770e3;
  color: white;
  font-weight: 600;
}

.day.empty {
  cursor: default;
}

.day.disabled {
  color: #ccc;
  cursor: not-allowed;
}

.traveler-section {
  margin-bottom: 24px;
}

.traveler-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  border-bottom: 1px solid #eee;
}

.traveler-row:last-child {
  border-bottom: none;
}

.traveler-type {
  font-size: 16px;
  font-weight: 500;
  margin-bottom: 4px;
}

.traveler-age {
  font-size: 13px;
  color: #666;
}

.counter {
  display: flex;
  align-items: center;
  gap: 16px;
}

.counter-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid #ddd;
  background: white;
  cursor: pointer;
  font-size: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.counter-btn:not(:disabled):hover {
  background: #f5f5f5;
  border-color: #0770e3;
}

.counter-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.counter-value {
  font-size: 18px;
  font-weight: 600;
  min-width: 24px;
  text-align: center;
}

.cabin-section {
  margin-bottom: 24px;
}

.cabin-section h4 {
  margin: 0 0 16px 0;
  font-size: 16px;
  font-weight: 600;
}

.cabin-options {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.cabin-option {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  padding: 12px;
  border-radius: 8px;
  transition: background 0.2s;
}

.cabin-option:hover {
  background: #f5f5f5;
}

.cabin-option input[type="radio"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  margin-top: 24px;
}

.confirm-btn {
  background: #0770e3;
  border: none;
  border-radius: 8px;
  color: white;
  font-size: 16px;
  font-weight: 600;
  padding: 12px 32px;
  cursor: pointer;
  transition: all 0.3s;
}

.confirm-btn:hover {
  background: #0557b3;
}

@media (max-width: 1200px) {
  .search-form {
    grid-template-columns: 1fr 1fr;
  }

  .search-button {
    grid-column: 1 / -1;
  }
}

@media (max-width: 768px) {
  .title {
    font-size: 32px;
  }

  .search-form {
    grid-template-columns: 1fr;
  }

  .header {
    flex-direction: column;
    gap: 16px;
  }
}
</style>