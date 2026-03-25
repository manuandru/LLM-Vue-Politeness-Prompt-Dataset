<template>
  <div class="skyscanner-app">
    <!-- Header -->
    <header class="header">
      <div class="header-content">
        <div class="logo">
          <svg width="40" height="40" viewBox="0 0 40 40" fill="none">
            <path d="M20 5L25 15H15L20 5Z" fill="white"/>
            <path d="M10 15L15 25H5L10 15Z" fill="white"/>
            <path d="M30 15L35 25H25L30 15Z" fill="white"/>
            <path d="M20 15L25 25H15L20 15Z" fill="white"/>
          </svg>
          <span class="logo-text">Skyscanner</span>
        </div>
        <nav class="header-nav">
          <a href="#" class="nav-link">Assistenza</a>
          <button class="icon-btn">🌐</button>
          <button class="icon-btn">♥</button>
          <button class="btn-accedi">Accedi</button>
        </nav>
      </div>
    </header>

    <!-- Tabs -->
    <div class="tabs-container">
      <div class="tabs">
        <button class="tab active">
          <span class="tab-icon">✈️</span>
          Voli
        </button>
        <button class="tab">
          <span class="tab-icon">🏨</span>
          Hotel
        </button>
        <button class="tab">
          <span class="tab-icon">🚗</span>
          Noleggio auto
        </button>
      </div>
    </div>

    <!-- Main Content -->
    <main class="main-content">
      <h1 class="main-title">Milioni di voli low cost. Una semplice ricerca.</h1>

      <!-- Trip Type Selector -->
      <div class="trip-type-selector">
        <button class="dropdown-btn" @click="toggleTripTypeDropdown">
          {{ tripTypeLabel }}
          <span class="arrow">▼</span>
        </button>
        <div v-if="showTripTypeDropdown" class="dropdown-menu">
          <button @click="selectTripType('oneway')" class="dropdown-item">Solo andata</button>
          <button @click="selectTripType('return')" class="dropdown-item">Andata e ritorno</button>
          <button @click="selectTripType('multi')" class="dropdown-item">Multi-città</button>
        </div>
      </div>

      <!-- Search Form -->
      <div class="search-form">
        <!-- From Input -->
        <div class="form-field from-field">
          <label class="field-label">Da</label>
          <input
              type="text"
              v-model="fromLocation"
              @focus="showFromSuggestions = true"
              @blur="hideFromSuggestions"
              placeholder="Paese, città o aeroporto"
              class="field-input"
          />
          <div v-if="showFromSuggestions && fromLocation" class="suggestions-dropdown">
            <div
                v-for="suggestion in filteredFromSuggestions"
                :key="suggestion.code"
                @mousedown="selectFromLocation(suggestion)"
                class="suggestion-item"
            >
              <span class="suggestion-icon">✈️</span>
              <div class="suggestion-info">
                <div class="suggestion-name">{{ suggestion.name }}</div>
                <div class="suggestion-code">{{ suggestion.code }}</div>
              </div>
            </div>
          </div>
          <div class="checkbox-container">
            <input type="checkbox" id="nearbyFrom" v-model="includeNearbyFrom" />
            <label for="nearbyFrom">Includi aeroporti vicini</label>
          </div>
        </div>

        <!-- To Input -->
        <div class="form-field to-field">
          <label class="field-label">A</label>
          <input
              type="text"
              v-model="toLocation"
              @focus="showToSuggestions = true"
              @blur="hideToSuggestions"
              placeholder="Ovunque"
              class="field-input"
          />
          <div v-if="showToSuggestions && toLocation" class="suggestions-dropdown">
            <div
                v-for="suggestion in filteredToSuggestions"
                :key="suggestion.code"
                @mousedown="selectToLocation(suggestion)"
                class="suggestion-item"
            >
              <span class="suggestion-icon">✈️</span>
              <div class="suggestion-info">
                <div class="suggestion-name">{{ suggestion.name }}</div>
                <div class="suggestion-code">{{ suggestion.code }}</div>
              </div>
            </div>
          </div>
          <div class="checkbox-container">
            <input type="checkbox" id="nearbyTo" v-model="includeNearbyTo" />
            <label for="nearbyTo">Includi aeroporti vicini</label>
          </div>
        </div>

        <!-- Departure Date -->
        <div class="form-field date-field" @click="openCalendar('departure')">
          <label class="field-label">Partenza</label>
          <div class="field-input date-display">{{ formattedDepartureDate }}</div>
        </div>

        <!-- Return Date -->
        <div v-if="tripType !== 'oneway'" class="form-field date-field" @click="openCalendar('return')">
          <label class="field-label">Ritorno</label>
          <div class="field-input date-display">{{ formattedReturnDate }}</div>
        </div>

        <!-- Travelers & Class -->
        <div class="form-field travelers-field" @click="toggleTravelersDropdown">
          <label class="field-label">Viaggiatori e classe viaggio</label>
          <div class="field-input">{{ travelersLabel }}</div>
        </div>

        <!-- Search Button -->
        <button class="search-btn" @click="handleSearch">Cerca</button>
      </div>

      <!-- Additional Options -->
      <div class="additional-options">
        <div class="checkbox-option">
          <input type="checkbox" id="directFlights" v-model="directFlights" />
          <label for="directFlights">Voli diretti</label>
        </div>
        <div class="checkbox-option">
          <input type="checkbox" id="addHotel" v-model="addHotel" />
          <label for="addHotel">Aggiungi un hotel</label>
        </div>
      </div>
    </main>

    <!-- Calendar Modal -->
    <div v-if="showCalendar" class="modal-overlay" @click="closeCalendar">
      <div class="calendar-modal" @click.stop>
        <div class="calendar-header">
          <h3>Seleziona le date</h3>
          <button class="close-btn" @click="closeCalendar">✕</button>
        </div>
        <div class="calendar-navigation">
          <button @click="previousMonth" class="nav-btn">‹</button>
          <span class="month-year">{{ currentMonthYear }}</span>
          <button @click="nextMonth" class="nav-btn">›</button>
        </div>
        <div class="calendar-grid">
          <div class="weekday-header" v-for="day in weekDays" :key="day">{{ day }}</div>
          <div
              v-for="date in calendarDays"
              :key="date.key"
              :class="['calendar-day', {
              'other-month': !date.isCurrentMonth,
              'selected': isDateSelected(date),
              'in-range': isDateInRange(date),
              'disabled': isDateDisabled(date)
            }]"
              @click="selectDate(date)"
          >
            {{ date.day }}
          </div>
        </div>
        <div class="calendar-footer">
          <button @click="closeCalendar" class="btn-done">Fatto</button>
        </div>
      </div>
    </div>

    <!-- Travelers Dropdown -->
    <div v-if="showTravelersDropdown" class="modal-overlay" @click="closeTravelersDropdown">
      <div class="travelers-modal" @click.stop>
        <div class="travelers-header">
          <h3>Viaggiatori e classe</h3>
          <button class="close-btn" @click="closeTravelersDropdown">✕</button>
        </div>

        <div class="travelers-content">
          <!-- Adults -->
          <div class="traveler-row">
            <div class="traveler-info">
              <div class="traveler-label">Adulti</div>
              <div class="traveler-sublabel">Dai 18 anni in su</div>
            </div>
            <div class="counter">
              <button @click="decrementAdults" :disabled="adults <= 1" class="counter-btn">−</button>
              <span class="counter-value">{{ adults }}</span>
              <button @click="incrementAdults" :disabled="totalTravelers >= 9" class="counter-btn">+</button>
            </div>
          </div>

          <!-- Children -->
          <div class="traveler-row">
            <div class="traveler-info">
              <div class="traveler-label">Bambini</div>
              <div class="traveler-sublabel">2-17 anni</div>
            </div>
            <div class="counter">
              <button @click="decrementChildren" :disabled="children <= 0" class="counter-btn">−</button>
              <span class="counter-value">{{ children }}</span>
              <button @click="incrementChildren" :disabled="totalTravelers >= 9" class="counter-btn">+</button>
            </div>
          </div>

          <!-- Infants -->
          <div class="traveler-row">
            <div class="traveler-info">
              <div class="traveler-label">Neonati</div>
              <div class="traveler-sublabel">Meno di 2 anni</div>
            </div>
            <div class="counter">
              <button @click="decrementInfants" :disabled="infants <= 0" class="counter-btn">−</button>
              <span class="counter-value">{{ infants }}</span>
              <button @click="incrementInfants" :disabled="infants >= adults" class="counter-btn">+</button>
            </div>
          </div>

          <!-- Class Selection -->
          <div class="class-selection">
            <div class="class-label">Classe</div>
            <div class="class-options">
              <button
                  v-for="cabin in cabinClasses"
                  :key="cabin.value"
                  @click="selectCabinClass(cabin.value)"
                  :class="['class-btn', { active: cabinClass === cabin.value }]"
              >
                {{ cabin.label }}
              </button>
            </div>
          </div>
        </div>

        <div class="travelers-footer">
          <button @click="closeTravelersDropdown" class="btn-done">Fatto</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SkyscannerFlightSearch',
  data() {
    return {
      // Trip configuration
      tripType: 'return',
      showTripTypeDropdown: false,

      // Location data
      fromLocation: '',
      toLocation: 'Ovunque',
      showFromSuggestions: false,
      showToSuggestions: false,
      includeNearbyFrom: false,
      includeNearbyTo: false,

      // Airport suggestions database
      airports: [
        { name: 'Milano Malpensa', code: 'MXP', city: 'Milano' },
        { name: 'Milano Linate', code: 'LIN', city: 'Milano' },
        { name: 'Roma Fiumicino', code: 'FCO', city: 'Roma' },
        { name: 'Roma Ciampino', code: 'CIA', city: 'Roma' },
        { name: 'Venezia Marco Polo', code: 'VCE', city: 'Venezia' },
        { name: 'Napoli Capodichino', code: 'NAP', city: 'Napoli' },
        { name: 'Firenze Peretola', code: 'FLR', city: 'Firenze' },
        { name: 'Bologna Marconi', code: 'BLQ', city: 'Bologna' },
        { name: 'Torino Caselle', code: 'TRN', city: 'Torino' },
        { name: 'Catania Fontanarossa', code: 'CTA', city: 'Catania' },
        { name: 'Palermo Falcone-Borsellino', code: 'PMO', city: 'Palermo' },
        { name: 'Bari Karol Wojtyła', code: 'BRI', city: 'Bari' },
        { name: 'London Heathrow', code: 'LHR', city: 'London' },
        { name: 'Paris Charles de Gaulle', code: 'CDG', city: 'Paris' },
        { name: 'Barcelona El Prat', code: 'BCN', city: 'Barcelona' },
        { name: 'New York JFK', code: 'JFK', city: 'New York' },
        { name: 'Dubai International', code: 'DXB', city: 'Dubai' },
      ],

      // Date data
      departureDate: null,
      returnDate: null,
      showCalendar: false,
      calendarMode: 'departure', // 'departure' or 'return'
      currentMonth: new Date().getMonth(),
      currentYear: new Date().getFullYear(),
      weekDays: ['Lun', 'Mar', 'Mer', 'Gio', 'Ven', 'Sab', 'Dom'],

      // Travelers data
      adults: 5,
      children: 0,
      infants: 0,
      cabinClass: 'economy',
      showTravelersDropdown: false,
      cabinClasses: [
        { value: 'economy', label: 'Economy' },
        { value: 'premium', label: 'Premium Economy' },
        { value: 'business', label: 'Business' },
        { value: 'first', label: 'First Class' }
      ],

      // Additional options
      directFlights: false,
      addHotel: false
    };
  },
  computed: {
    tripTypeLabel() {
      const labels = {
        oneway: 'Solo andata',
        return: 'Andata e ritorno',
        multi: 'Multi-città'
      };
      return labels[this.tripType] || 'Solo andata';
    },

    filteredFromSuggestions() {
      if (!this.fromLocation) return [];
      const search = this.fromLocation.toLowerCase();
      return this.airports.filter(airport =>
          airport.name.toLowerCase().includes(search) ||
          airport.city.toLowerCase().includes(search) ||
          airport.code.toLowerCase().includes(search)
      ).slice(0, 5);
    },

    filteredToSuggestions() {
      if (!this.toLocation || this.toLocation === 'Ovunque') return [];
      const search = this.toLocation.toLowerCase();
      return this.airports.filter(airport =>
          airport.name.toLowerCase().includes(search) ||
          airport.city.toLowerCase().includes(search) ||
          airport.code.toLowerCase().includes(search)
      ).slice(0, 5);
    },

    formattedDepartureDate() {
      if (!this.departureDate) return '02/12/25';
      return this.formatDate(this.departureDate);
    },

    formattedReturnDate() {
      if (!this.returnDate) return 'Seleziona data';
      return this.formatDate(this.returnDate);
    },

    currentMonthYear() {
      const months = ['Gennaio', 'Febbraio', 'Marzo', 'Aprile', 'Maggio', 'Giugno',
        'Luglio', 'Agosto', 'Settembre', 'Ottobre', 'Novembre', 'Dicembre'];
      return `${months[this.currentMonth]} ${this.currentYear}`;
    },

    calendarDays() {
      const firstDay = new Date(this.currentYear, this.currentMonth, 1);
      const lastDay = new Date(this.currentYear, this.currentMonth + 1, 0);
      const prevLastDay = new Date(this.currentYear, this.currentMonth, 0);

      const days = [];

      // Adjust for Monday start (1 = Monday in getDay when adjusted)
      let firstDayOfWeek = firstDay.getDay();
      firstDayOfWeek = firstDayOfWeek === 0 ? 6 : firstDayOfWeek - 1;

      // Previous month days
      for (let i = firstDayOfWeek - 1; i >= 0; i--) {
        const day = prevLastDay.getDate() - i;
        days.push({
          day,
          date: new Date(this.currentYear, this.currentMonth - 1, day),
          isCurrentMonth: false,
          key: `prev-${day}`
        });
      }

      // Current month days
      for (let day = 1; day <= lastDay.getDate(); day++) {
        days.push({
          day,
          date: new Date(this.currentYear, this.currentMonth, day),
          isCurrentMonth: true,
          key: `current-${day}`
        });
      }

      // Next month days
      const remainingDays = 42 - days.length; // 6 rows * 7 days
      for (let day = 1; day <= remainingDays; day++) {
        days.push({
          day,
          date: new Date(this.currentYear, this.currentMonth + 1, day),
          isCurrentMonth: false,
          key: `next-${day}`
        });
      }

      return days;
    },

    travelersLabel() {
      const total = this.totalTravelers;
      const classLabel = this.cabinClasses.find(c => c.value === this.cabinClass)?.label || 'Economy';
      return `${total} ${total === 1 ? 'viaggiatore' : 'viaggiatori'}, ${classLabel}`;
    },

    totalTravelers() {
      return this.adults + this.children + this.infants;
    }
  },
  methods: {
    // Trip type methods
    toggleTripTypeDropdown() {
      this.showTripTypeDropdown = !this.showTripTypeDropdown;
    },

    selectTripType(type) {
      this.tripType = type;
      this.showTripTypeDropdown = false;
      if (type === 'oneway') {
        this.returnDate = null;
      }
    },

    // Location methods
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

    selectFromLocation(airport) {
      this.fromLocation = `${airport.city} (${airport.code})`;
      this.showFromSuggestions = false;
    },

    selectToLocation(airport) {
      this.toLocation = `${airport.city} (${airport.code})`;
      this.showToSuggestions = false;
    },

    // Calendar methods
    openCalendar(mode) {
      this.calendarMode = mode;
      this.showCalendar = true;

      // Set current month based on selected date
      if (mode === 'departure' && this.departureDate) {
        this.currentMonth = this.departureDate.getMonth();
        this.currentYear = this.departureDate.getFullYear();
      } else if (mode === 'return' && this.returnDate) {
        this.currentMonth = this.returnDate.getMonth();
        this.currentYear = this.returnDate.getFullYear();
      }
    },

    closeCalendar() {
      this.showCalendar = false;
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

    selectDate(dateObj) {
      if (this.isDateDisabled(dateObj)) return;

      if (this.calendarMode === 'departure') {
        this.departureDate = dateObj.date;

        // Auto-switch to return date selection if return trip
        if (this.tripType === 'return') {
          this.calendarMode = 'return';

          // If return date is before departure, clear it
          if (this.returnDate && this.returnDate < this.departureDate) {
            this.returnDate = null;
          }
        } else {
          this.closeCalendar();
        }
      } else {
        this.returnDate = dateObj.date;
        this.closeCalendar();
      }
    },

    isDateSelected(dateObj) {
      if (this.calendarMode === 'departure' && this.departureDate) {
        return this.isSameDay(dateObj.date, this.departureDate);
      } else if (this.calendarMode === 'return' && this.returnDate) {
        return this.isSameDay(dateObj.date, this.returnDate);
      }
      return false;
    },

    isDateInRange(dateObj) {
      if (!this.departureDate || !this.returnDate) return false;
      return dateObj.date > this.departureDate && dateObj.date < this.returnDate;
    },

    isDateDisabled(dateObj) {
      const today = new Date();
      today.setHours(0, 0, 0, 0);

      // Disable past dates
      if (dateObj.date < today) return true;

      // For return date, disable dates before departure
      if (this.calendarMode === 'return' && this.departureDate) {
        return dateObj.date <= this.departureDate;
      }

      return false;
    },

    isSameDay(date1, date2) {
      return date1.getDate() === date2.getDate() &&
          date1.getMonth() === date2.getMonth() &&
          date1.getFullYear() === date2.getFullYear();
    },

    formatDate(date) {
      const day = String(date.getDate()).padStart(2, '0');
      const month = String(date.getMonth() + 1).padStart(2, '0');
      const year = String(date.getFullYear()).slice(-2);
      return `${day}/${month}/${year}`;
    },

    // Travelers methods
    toggleTravelersDropdown() {
      this.showTravelersDropdown = !this.showTravelersDropdown;
    },

    closeTravelersDropdown() {
      this.showTravelersDropdown = false;
    },

    incrementAdults() {
      if (this.totalTravelers < 9) {
        this.adults++;
      }
    },

    decrementAdults() {
      if (this.adults > 1) {
        this.adults--;
        // Ensure infants don't exceed adults
        if (this.infants > this.adults) {
          this.infants = this.adults;
        }
      }
    },

    incrementChildren() {
      if (this.totalTravelers < 9) {
        this.children++;
      }
    },

    decrementChildren() {
      if (this.children > 0) {
        this.children--;
      }
    },

    incrementInfants() {
      if (this.infants < this.adults) {
        this.infants++;
      }
    },

    decrementInfants() {
      if (this.infants > 0) {
        this.infants--;
      }
    },

    selectCabinClass(value) {
      this.cabinClass = value;
    },

    // Search method
    handleSearch() {
      const searchData = {
        tripType: this.tripType,
        from: this.fromLocation,
        to: this.toLocation,
        departureDate: this.departureDate,
        returnDate: this.returnDate,
        adults: this.adults,
        children: this.children,
        infants: this.infants,
        cabinClass: this.cabinClass,
        directFlights: this.directFlights,
        addHotel: this.addHotel,
        includeNearbyFrom: this.includeNearbyFrom,
        includeNearbyTo: this.includeNearbyTo
      };

      console.log('Search initiated with:', searchData);
      alert('Ricerca voli in corso...\n\n' + JSON.stringify(searchData, null, 2));
    }
  },
  mounted() {
    // Initialize with default departure date (02/12/25)
    this.departureDate = new Date(2025, 11, 2); // Month is 0-indexed
  }
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.skyscanner-app {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: linear-gradient(135deg, #0c1e3d 0%, #1a3a5c 100%);
  min-height: 100vh;
  color: white;
}

/* Header Styles */
.header {
  padding: 1rem 2rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.header-content {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.logo-text {
  font-size: 1.5rem;
  font-weight: 600;
}

.header-nav {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.nav-link {
  color: white;
  text-decoration: none;
  font-size: 0.95rem;
}

.icon-btn {
  background: none;
  border: none;
  color: white;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 0.5rem;
}

.btn-accedi {
  background: transparent;
  border: 1px solid white;
  color: white;
  padding: 0.5rem 1.5rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 500;
}

.btn-accedi:hover {
  background: rgba(255, 255, 255, 0.1);
}

/* Tabs */
.tabs-container {
  padding: 1.5rem 2rem 0;
  max-width: 1400px;
  margin: 0 auto;
}

.tabs {
  display: flex;
  gap: 0.5rem;
}

.tab {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 20px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.95rem;
}

.tab.active {
  background: #0062e3;
}

.tab:hover:not(.active) {
  background: rgba(255, 255, 255, 0.15);
}

.tab-icon {
  font-size: 1.1rem;
}

/* Main Content */
.main-content {
  max-width: 1400px;
  margin: 0 auto;
  padding: 3rem 2rem;
}

.main-title {
  font-size: 2.5rem;
  font-weight: 400;
  margin-bottom: 2rem;
}

/* Trip Type Selector */
.trip-type-selector {
  position: relative;
  margin-bottom: 1.5rem;
  display: inline-block;
}

.dropdown-btn {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.95rem;
}

.dropdown-btn:hover {
  background: rgba(255, 255, 255, 0.15);
}

.arrow {
  font-size: 0.8rem;
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  margin-top: 0.5rem;
  background: white;
  border-radius: 4px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  overflow: hidden;
  z-index: 100;
  min-width: 200px;
}

.dropdown-item {
  background: none;
  border: none;
  color: #333;
  padding: 0.75rem 1rem;
  width: 100%;
  text-align: left;
  cursor: pointer;
  font-size: 0.95rem;
}

.dropdown-item:hover {
  background: #f5f5f5;
}

/* Search Form */
.search-form {
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr 1.5fr auto;
  gap: 1rem;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.form-field {
  position: relative;
  display: flex;
  flex-direction: column;
}

.field-label {
  font-size: 0.85rem;
  color: #666;
  margin-bottom: 0.5rem;
  font-weight: 500;
}
.field-input {
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 0.75rem;
  font-size: 0.95rem;
  color: #333;
  outline: none;
  background: white;
}
.field-input:focus {
  border-color: #0062e3;
}
.date-field .field-input,
.travelers-field .field-input {
  cursor: pointer;
  display: flex;
  align-items: center;
}
.date-field .field-input:hover,
.travelers-field .field-input:hover {
  background: #f9f9f9;
}
.checkbox-container {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.5rem;
  font-size: 0.85rem;
  color: #666;
}
.checkbox-container input[type="checkbox"] {
  cursor: pointer;
}
.checkbox-container label {
  cursor: pointer;
}
/* Suggestions Dropdown */
.suggestions-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  margin-top: 0.5rem;
  background: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  z-index: 100;
  max-height: 300px;
  overflow-y: auto;
}
.suggestion-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.75rem 1rem;
  cursor: pointer;
  border-bottom: 1px solid #f0f0f0;
}
.suggestion-item:last-child {
  border-bottom: none;
}
.suggestion-item:hover {
  background: #f5f5f5;
}
.suggestion-icon {
  font-size: 1.2rem;
}
.suggestion-info {
  flex: 1;
}
.suggestion-name {
  font-size: 0.95rem;
  color: #333;
  font-weight: 500;
}
.suggestion-code {
  font-size: 0.85rem;
  color: #999;
}
/* Search Button */
.search-btn {
  background: #0062e3;
  border: none;
  color: white;
  padding: 0 2rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  align-self: flex-end;
  height: 48px;
}
.search-btn:hover {
  background: #0052c2;
}
/* Additional Options */
.additional-options {
  display: flex;
  gap: 2rem;
  margin-top: 1rem;
}
.checkbox-option {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.checkbox-option input[type="checkbox"] {
  cursor: pointer;
  width: 18px;
  height: 18px;
}
.checkbox-option label {
  cursor: pointer;
  font-size: 0.95rem;
}
/* Modal Overlay */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}
/* Calendar Modal */
.calendar-modal {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  width: 90%;
  max-width: 500px;
  color: #333;
}
.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}
.calendar-header h3 {
  font-size: 1.3rem;
  font-weight: 600;
}
.close-btn {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #666;
  padding: 0;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}
.close-btn:hover {
  background: #f5f5f5;
}
.calendar-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}
.nav-btn {
  background: none;
  border: 1px solid #ddd;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #333;
}
.nav-btn:hover {
  background: #f5f5f5;
}
.month-year {
  font-size: 1.1rem;
  font-weight: 600;
}
.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 0.5rem;
}
.weekday-header {
  text-align: center;
  font-size: 0.85rem;
  font-weight: 600;
  color: #666;
  padding: 0.5rem;
}
.calendar-day {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.2s;
}
.calendar-day:hover:not(.disabled):not(.other-month) {
  background: #f0f0f0;
}
.calendar-day.other-month {
  color: #ccc;
  cursor: default;
}
.calendar-day.disabled {
  color: #ddd;
  cursor: not-allowed;
}
.calendar-day.selected {
  background: #0062e3;
  color: white;
}
.calendar-day.in-range {
  background: #e3f2ff;
  color: #0062e3;
}
.calendar-footer {
  margin-top: 1.5rem;
  display: flex;
  justify-content: flex-end;
}
.btn-done {
  background: #0062e3;
  border: none;
  color: white;
  padding: 0.75rem 2rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 600;
}
.btn-done:hover {
  background: #0052c2;
}
/* Travelers Modal */
.travelers-modal {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  width: 90%;
  max-width: 450px;
  color: #333;
}
.travelers-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}
.travelers-header h3 {
  font-size: 1.3rem;
  font-weight: 600;
}
.travelers-content {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}
.traveler-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid #f0f0f0;
}
.traveler-row:last-of-type {
  border-bottom: none;
}
.traveler-info {
  flex: 1;
}
.traveler-label {
  font-size: 1rem;
  font-weight: 500;
  margin-bottom: 0.25rem;
}
.traveler-sublabel {
  font-size: 0.85rem;
  color: #666;
}
.counter {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.counter-btn {
  width: 36px;
  height: 36px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #0062e3;
  font-weight: 600;
}
.counter-btn:hover:not(:disabled) {
  background: #f5f5f5;
}
.counter-btn:disabled {
  color: #ddd;
  cursor: not-allowed;
}
.counter-value {
  font-size: 1.1rem;
  font-weight: 600;
  min-width: 24px;
  text-align: center;
}
.class-selection {
  padding-top: 1rem;
}
.class-label {
  font-size: 1rem;
  font-weight: 500;
  margin-bottom: 1rem;
}
.class-options {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
.class-btn {
  background: white;
  border: 1px solid #ddd;
  padding: 0.75rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  text-align: left;
  font-size: 0.95rem;
  transition: all 0.2s;
}
.class-btn:hover {
  background: #f9f9f9;
}
.class-btn.active {
  background: #e3f2ff;
  border-color: #0062e3;
  color: #0062e3;
  font-weight: 500;
}
.travelers-footer {
  margin-top: 2rem;
  display: flex;
  justify-content: flex-end;
}
/* Responsive Design */
@media (max-width: 1024px) {
  .search-form {
    grid-template-columns: 1fr 1fr;
  }
  .search-btn {
    grid-column: 1 / -1;
  }
}
@media (max-width: 768px) {
  .main-title {
    font-size: 1.8rem;
  }
  .search-form {
    grid-template-columns: 1fr;
  }
  .header-content {
    flex-direction: column;
    gap: 1rem;
  }
  .tabs {
    flex-wrap: wrap;
  }
}
</style>