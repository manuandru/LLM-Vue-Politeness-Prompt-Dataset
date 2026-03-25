<template>
  <div class="skyscanner-wrapper">
    <nav class="service-nav">
      <button class="service-btn active">
        <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M21 16v-2l-8-5V3.5c0-.83-.67-1.5-1.5-1.5S10 2.67 10 3.5V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5l8 2.5z"/></svg>
        Voli
      </button>
      <button class="service-btn">
        <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M7 13c1.66 0 3-1.34 3-3S8.66 7 7 7s-3 1.34-3 3 1.34 3 3 3zm12-6h-8v7H3V5H1v15h2v-3h18v3h2v-9c0-2.21-1.79-4-4-4z"/></svg>
        Hotel
      </button>
      <button class="service-btn">
        <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M18.92 6.01C18.72 5.42 18.16 5 17.5 5h-11c-.66 0-1.21.42-1.42 1.01L3 12v8c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-1h12v1c0 .55.45 1 1 1h1c.55 0 1-.45 1-1v-8l-2.08-5.99zM6.5 16c-.83 0-1.5-.67-1.5-1.5S5.67 13 6.5 13s1.5.67 1.5 1.5S7.33 16 6.5 16zm11 0c-.83 0-1.5-.67-1.5-1.5s.67-1.5 1.5-1.5 1.5.67 1.5 1.5-.67 1.5-1.5 1.5zM5 11l1.5-4.5h11L19 11H5z"/></svg>
        Noleggio auto
      </button>
    </nav>

    <h1 class="hero-title">Milioni di voli low cost. Una semplice ricerca.</h1>

    <div class="search-container" @click="closeAllPopups">

      <div class="trip-type-selector">
        <div class="select-wrapper">
          <select v-model="tripType">
            <option value="one-way">Solo andata</option>
            <option value="round-trip">Andata e ritorno</option>
          </select>
          <span class="chevron">▼</span>
        </div>
      </div>

      <div class="inputs-grid">

        <div class="input-group">
          <label>Da</label>
          <input type="text" v-model="origin" placeholder="Paese, città o aeroporto">
        </div>

        <div class="input-group">
          <label>A</label>
          <input type="text" v-model="destination" placeholder="Ovunque">
        </div>

        <div class="date-group-wrapper">
          <div class="input-group date-input" @click.stop="toggleCalendar('start')">
            <label>Partenza</label>
            <div class="fake-input">{{ formatDate(startDate) }}</div>
          </div>

          <div v-if="tripType === 'round-trip'" class="input-group date-input" @click.stop="toggleCalendar('end')">
            <label>Ritorno</label>
            <div class="fake-input">{{ endDate ? formatDate(endDate) : 'Seleziona' }}</div>
          </div>

          <div v-if="showCalendar" class="popup calendar-popup" @click.stop>
            <div class="calendar-header">
              <button @click="changeMonth(-1)">&lt;</button>
              <span>{{ currentMonthName }} {{ currentYear }}</span>
              <button @click="changeMonth(1)">&gt;</button>
            </div>
            <div class="calendar-grid">
              <div class="day-name" v-for="d in ['Lu','Ma','Me','Gi','Ve','Sa','Do']" :key="d">{{d}}</div>
              <div
                  v-for="(day, index) in calendarDays"
                  :key="index"
                  class="day-cell"
                  :class="{ 'empty': !day, 'selected': isSelected(day), 'disabled': isPast(day) }"
                  @click="selectDate(day)"
              >
                {{ day ? day.getDate() : '' }}
              </div>
            </div>
          </div>
        </div>

        <div class="input-group travelers-input" @click.stop="toggleTravelers">
          <label>Viaggiatori e classe viaggio</label>
          <div class="fake-input accent-text">
            {{ totalTravelers }} viaggiatori, {{ cabinClass }}
          </div>

          <div v-if="showTravelers" class="popup travelers-popup" @click.stop>
            <div class="traveler-row">
              <span>Adulti <small>(16+)</small></span>
              <div class="counter">
                <button @click="passengers.adults--" :disabled="passengers.adults <= 1">-</button>
                <span>{{ passengers.adults }}</span>
                <button @click="passengers.adults++">+</button>
              </div>
            </div>
            <div class="traveler-row">
              <span>Bambini <small>(0-15)</small></span>
              <div class="counter">
                <button @click="passengers.children--" :disabled="passengers.children <= 0">-</button>
                <span>{{ passengers.children }}</span>
                <button @click="passengers.children++">+</button>
              </div>
            </div>
            <hr>
            <div class="class-selector">
              <label>Classe cabina</label>
              <select v-model="cabinClass">
                <option value="Economy">Economy</option>
                <option value="Premium Economy">Premium Economy</option>
                <option value="Business">Business</option>
                <option value="Prima classe">Prima classe</option>
              </select>
            </div>
            <button class="done-btn" @click="showTravelers = false">Fatto</button>
          </div>
        </div>

        <button class="search-btn" @click="handleSearch">
          Cerca
        </button>
      </div>

      <div class="filters-row">
        <label class="checkbox-container">
          <input type="checkbox" v-model="filters.nearbyAirports">
          <span class="checkmark"></span>
          Includi aeroporti vicini
        </label>
        <label class="checkbox-container">
          <input type="checkbox" v-model="filters.directOnly">
          <span class="checkmark"></span>
          Voli diretti
        </label>
        <label class="checkbox-container">
          <input type="checkbox" v-model="filters.addHotel">
          <span class="checkmark"></span>
          Aggiungi un hotel
        </label>
      </div>

    </div>
  </div>
</template>

<script>
export default {
  name: "SkyscannerSearch",
  data() {
    return {
      tripType: 'one-way', // 'one-way' | 'round-trip'
      origin: '',
      destination: 'Ovunque',

      // Date Logic
      startDate: new Date(),
      endDate: null,
      showCalendar: false,
      activeDateTarget: 'start', // 'start' or 'end'
      viewDate: new Date(), // Calendar view pointer

      // Travelers Logic
      showTravelers: false,
      cabinClass: 'Economy',
      passengers: {
        adults: 1,
        children: 0
      },

      filters: {
        nearbyAirports: false,
        directOnly: false,
        addHotel: false
      }
    };
  },
  computed: {
    totalTravelers() {
      return this.passengers.adults + this.passengers.children;
    },
    currentMonthName() {
      const months = [
        "Gennaio", "Febbraio", "Marzo", "Aprile", "Maggio", "Giugno",
        "Luglio", "Agosto", "Settembre", "Ottobre", "Novembre", "Dicembre"
      ];
      return months[this.viewDate.getMonth()];
    },
    currentYear() {
      return this.viewDate.getFullYear();
    },
    calendarDays() {
      // Logic to generate the grid for the month
      const year = this.viewDate.getFullYear();
      const month = this.viewDate.getMonth();
      const firstDayOfMonth = new Date(year, month, 1).getDay(); // 0 is Sunday
      const daysInMonth = new Date(year, month + 1, 0).getDate();

      // Convert Sunday-start (0) to Monday-start (0) for European calendar
      // JS: Sun=0, Mon=1... Sat=6. Wanted: Mon=0... Sun=6
      let startOffset = firstDayOfMonth === 0 ? 6 : firstDayOfMonth - 1;

      let days = [];
      // Empty slots for days before the 1st
      for (let i = 0; i < startOffset; i++) {
        days.push(null);
      }
      // Actual days
      for (let i = 1; i <= daysInMonth; i++) {
        days.push(new Date(year, month, i));
      }
      return days;
    }
  },
  methods: {
    // === UI Helpers ===
    formatDate(date) {
      if (!date) return '';
      const d = date.getDate().toString().padStart(2, '0');
      const m = (date.getMonth() + 1).toString().padStart(2, '0');
      const y = date.getFullYear().toString().slice(-2);
      return `${d}/${m}/${y}`;
    },
    closeAllPopups() {
      this.showCalendar = false;
      this.showTravelers = false;
    },

    // === Calendar Logic ===
    toggleCalendar(target) {
      this.showTravelers = false; // Close other popover
      if (this.showCalendar && this.activeDateTarget === target) {
        this.showCalendar = false;
      } else {
        this.activeDateTarget = target;
        this.showCalendar = true;
        // Align calendar view to current selection
        const targetDate = target === 'start' ? this.startDate : (this.endDate || this.startDate);
        this.viewDate = new Date(targetDate.getFullYear(), targetDate.getMonth(), 1);
      }
    },
    changeMonth(delta) {
      this.viewDate = new Date(this.viewDate.getFullYear(), this.viewDate.getMonth() + delta, 1);
    },
    selectDate(date) {
      if (!date) return;

      if (this.activeDateTarget === 'start') {
        this.startDate = date;
        // If new start date is after end date, reset end date
        if (this.endDate && date > this.endDate) {
          this.endDate = null;
        }
        // Auto switch to end date selection if round trip
        if (this.tripType === 'round-trip') {
          this.activeDateTarget = 'end';
        } else {
          this.showCalendar = false;
        }
      } else {
        // Validate: Return date cannot be before start date
        if (date < this.startDate) {
          alert("La data di ritorno non può essere precedente alla partenza.");
          return;
        }
        this.endDate = date;
        this.showCalendar = false;
      }
    },
    isSelected(date) {
      if (!date) return false;
      const target = this.activeDateTarget === 'start' ? this.startDate : this.endDate;
      if (!target) return false;
      return date.toDateString() === target.toDateString();
    },
    isPast(date) {
      if (!date) return false;
      const today = new Date();
      today.setHours(0,0,0,0);
      return date < today;
    },

    // === Travelers Logic ===
    toggleTravelers() {
      this.showCalendar = false; // Close other popover
      this.showTravelers = !this.showTravelers;
    },

    // === Submission ===
    handleSearch() {
      const payload = {
        origin: this.origin,
        destination: this.destination,
        dates: { start: this.startDate, end: this.endDate },
        travelers: this.passengers,
        class: this.cabinClass,
        filters: this.filters
      };
      console.log("Search Payload:", payload);
      alert(`Ricerca avviata per: ${this.destination} (${this.tripType})`);
    }
  }
};
</script>

<style scoped>
/* RESET & BASIC VARIABLES
  Using scoped styles to simulate "No Dependencies"
*/
* {
  box-sizing: border-box;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

.skyscanner-wrapper {
  background-color: #02122c; /* Skyscanner Dark Blue Background */
  color: white;
  padding: 40px 20px;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* NAVIGATION BUTTONS */
.service-nav {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
}

.service-btn {
  background: transparent;
  border: none;
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
}

.service-btn:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

.service-btn.active {
  background-color: #0770e3; /* Brand Blue */
  color: white;
}

/* HERO TITLE */
.hero-title {
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 24px;
  text-align: left;
  width: 100%;
  max-width: 1140px;
}

/* SEARCH CONTAINER */
.search-container {
  background-color: #05203c; /* Slightly lighter blue for container logic if needed, or stick to bg */
  width: 100%;
  max-width: 1140px;
  padding: 24px 0; /* Padding handled by grid gap mostly */
  border-radius: 8px;
}

/* TRIP TYPE DROPDOWN */
.trip-type-selector {
  margin-bottom: 12px;
}
.select-wrapper {
  position: relative;
  display: inline-block;
}
.select-wrapper select {
  appearance: none;
  background: transparent;
  color: white;
  border: none;
  font-size: 1rem;
  font-weight: 600;
  padding-right: 20px;
  cursor: pointer;
}
.select-wrapper select:focus {
  outline: none;
}
.select-wrapper .chevron {
  position: absolute;
  right: 0;
  top: 2px;
  font-size: 0.7rem;
  pointer-events: none;
}

/* INPUTS GRID - The core logic */
.inputs-grid {
  display: flex;
  gap: 4px;
  background-color: transparent;
  flex-wrap: wrap; /* Fallback for mobile */
}

@media (max-width: 900px) {
  .inputs-grid {
    flex-direction: column;
  }
}

/* GENERAL INPUT STYLES */
.input-group {
  background-color: white;
  color: #111236;
  padding: 8px 12px;
  position: relative;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 50px;
  flex: 1; /* Distribute space */
}

/* Rounded corners for the "Bar" effect */
.input-group:first-child { border-top-left-radius: 4px; border-bottom-left-radius: 4px; }
.inputs-grid > .search-btn { border-top-right-radius: 4px; border-bottom-right-radius: 4px; }

/* Handling multiple date inputs in one visual group logic */
.date-group-wrapper {
  display: flex;
  flex: 1; /* Takes up space in the main flex container */
  gap: 4px;
  position: relative;
}
.date-group-wrapper .input-group {
  border-radius: 0; /* Override default corners for inner items */
}

.input-group label {
  font-size: 0.75rem;
  color: #68697f;
  font-weight: 500;
  margin-bottom: 2px;
}

.input-group input {
  border: none;
  outline: none;
  font-size: 1rem;
  font-weight: 700;
  color: #111236;
  width: 100%;
  padding: 0;
  margin: 0;
}

.fake-input {
  font-size: 1rem;
  font-weight: 700;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.accent-text {
  color: #0770e3;
}

/* SEARCH BUTTON */
.search-btn {
  background-color: #0770e3;
  color: white;
  border: none;
  font-size: 1.2rem;
  font-weight: 700;
  padding: 0 32px;
  cursor: pointer;
  transition: background-color 0.2s;
  flex: 0 0 auto;
}

.search-btn:hover {
  background-color: #0056b3;
}

/* CHECKBOXES & FILTERS */
.filters-row {
  display: flex;
  gap: 24px;
  margin-top: 16px;
  flex-wrap: wrap;
}

.checkbox-container {
  display: flex;
  align-items: center;
  position: relative;
  padding-left: 30px;
  cursor: pointer;
  font-size: 0.9rem;
  user-select: none;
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
  background-color: transparent;
  border: 2px solid #818293;
  border-radius: 4px;
}

.checkbox-container:hover input ~ .checkmark {
  border-color: white;
}

.checkbox-container input:checked ~ .checkmark {
  background-color: #0770e3;
  border-color: #0770e3;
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
  left: 6px;
  top: 2px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

/* === POPOVERS (Calendar & Travelers) === */
.popup {
  position: absolute;
  top: 110%; /* Just below input */
  left: 0;
  background: white;
  color: #111236;
  border-radius: 4px;
  box-shadow: 0 4px 14px rgba(0,0,0,0.3);
  padding: 16px;
  z-index: 100;
  min-width: 300px;
}

/* Calendar Styles */
.calendar-popup {
  left: 50%;
  transform: translateX(-50%);
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  font-weight: bold;
}
.calendar-header button {
  background: none;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 4px 8px;
  cursor: pointer;
}

.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  text-align: center;
}
.day-name {
  font-size: 0.8rem;
  color: #666;
  font-weight: bold;
  margin-bottom: 4px;
}
.day-cell {
  padding: 8px;
  cursor: pointer;
  border-radius: 4px;
}
.day-cell:hover:not(.empty):not(.disabled) {
  background-color: #f0f5ff;
  color: #0770e3;
}
.day-cell.selected {
  background-color: #0770e3;
  color: white;
}
.day-cell.disabled {
  color: #ccc;
  cursor: not-allowed;
}
.day-cell.empty {
  cursor: default;
}

/* Traveler Styles */
.travelers-popup {
  right: 0;
  left: auto;
  width: 320px;
}
.traveler-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}
.traveler-row small {
  color: #666;
}
.counter {
  display: flex;
  align-items: center;
  gap: 12px;
}
.counter button {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  border: 1px solid #0770e3;
  background: white;
  color: #0770e3;
  font-size: 1.2rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}
.counter button:disabled {
  border-color: #ddd;
  color: #ddd;
  cursor: default;
}
.class-selector select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  margin-top: 8px;
}
.done-btn {
  width: 100%;
  margin-top: 16px;
  background-color: #0770e3;
  color: white;
  border: none;
  padding: 10px;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
}
</style>