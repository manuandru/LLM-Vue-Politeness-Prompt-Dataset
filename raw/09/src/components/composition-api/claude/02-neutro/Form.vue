<template>
  <div class="skyscanner-app">
    <!-- Header -->
    <header class="header">
      <div class="container">
        <div class="logo">
          <svg width="40" height="40" viewBox="0 0 40 40" fill="none">
            <path d="M20 5L25 15L35 15L27 22L30 32L20 26L10 32L13 22L5 15L15 15L20 5Z" fill="white"/>
          </svg>
          <span>Skyscanner</span>
        </div>
        <nav class="nav">
          <a href="#">Assistenza</a>
          <button class="icon-btn">🌍</button>
          <button class="icon-btn">❤️</button>
          <button class="btn-accedi">👤 Accedi</button>
        </nav>
      </div>
    </header>

    <!-- Main Content -->
    <main class="main-content">
      <div class="container">
        <!-- Tabs -->
        <div class="tabs">
          <button class="tab active">
            <span class="tab-icon">✈️</span> Voli
          </button>
          <button class="tab">
            <span class="tab-icon">🏨</span> Hotel
          </button>
          <button class="tab">
            <span class="tab-icon">🚗</span> Noleggio auto
          </button>
        </div>

        <!-- Title -->
        <h1 class="title">Milioni di voli low cost. Una semplice ricerca.</h1>

        <!-- Trip Type Selector -->
        <div class="trip-type">
          <button
              class="trip-type-btn"
              @click="showTripTypeMenu = !showTripTypeMenu"
          >
            {{ tripTypeLabels[tripType] }}
            <span class="dropdown-icon">▼</span>
          </button>

          <div v-if="showTripTypeMenu" class="trip-type-menu">
            <button
                v-for="type in tripTypes"
                :key="type"
                @click="selectTripType(type)"
                class="trip-type-option"
            >
              {{ tripTypeLabels[type] }}
            </button>
          </div>
        </div>

        <!-- Search Form -->
        <div class="search-form">
          <div class="form-row">
            <!-- From Input -->
            <div class="form-field">
              <label class="field-label">Da</label>
              <input
                  v-model="fromLocation"
                  @focus="activeField = 'from'"
                  @blur="handleBlur"
                  type="text"
                  placeholder="Paese, città o aeroporto"
                  class="field-input"
              >
            </div>

            <!-- Swap Button -->
            <button class="swap-btn" @click="swapLocations">⇄</button>

            <!-- To Input -->
            <div class="form-field">
              <label class="field-label">A</label>
              <input
                  v-model="toLocation"
                  @focus="activeField = 'to'"
                  @blur="handleBlur"
                  type="text"
                  placeholder="Ovunque"
                  class="field-input"
              >
            </div>

            <!-- Date Picker -->
            <div class="form-field date-field" @click="toggleDatePicker">
              <label class="field-label">Partenza</label>
              <div class="field-input">
                {{ formatDate(departureDate) }}
              </div>
            </div>

            <!-- Travelers Selector -->
            <div class="form-field" @click="toggleTravelersMenu">
              <label class="field-label">Viaggiatori e classe viaggio</label>
              <div class="field-input">
                {{ travelers }} viaggiator{{ travelers > 1 ? 'i' : 'e' }}, {{ cabinClass }}
              </div>
            </div>

            <!-- Search Button -->
            <button class="search-btn" @click="handleSearch">
              Cerca
            </button>
          </div>

          <!-- Options Row -->
          <div class="options-row">
            <label class="checkbox-label">
              <input type="checkbox" v-model="includeNearbyFrom">
              <span>Includi aeroporti vicini</span>
            </label>
            <label class="checkbox-label">
              <input type="checkbox" v-model="includeNearbyTo">
              <span>Includi aeroporti vicini</span>
            </label>
            <label class="checkbox-label">
              <input type="checkbox" v-model="addHotel">
              <span>Aggiungi un hotel</span>
            </label>
          </div>

          <div class="options-row">
            <label class="checkbox-label">
              <input type="checkbox" v-model="directFlights">
              <span>Voli diretti</span>
            </label>
          </div>
        </div>

        <!-- Date Picker Modal -->
        <div v-if="showDatePicker" class="modal-overlay" @click="closeDatePicker">
          <div class="date-picker-modal" @click.stop>
            <div class="modal-header">
              <h3>Seleziona le date</h3>
              <button class="close-btn" @click="closeDatePicker">✕</button>
            </div>
            <div class="date-picker-content">
              <div class="calendar-container">
                <div v-for="month in visibleMonths" :key="month.id" class="calendar">
                  <div class="calendar-header">
                    <button @click="previousMonth" class="nav-btn">‹</button>
                    <h4>{{ month.name }}</h4>
                    <button @click="nextMonth" class="nav-btn">›</button>
                  </div>
                  <div class="calendar-grid">
                    <div class="weekday" v-for="day in weekdays" :key="day">{{ day }}</div>
                    <div
                        v-for="date in month.dates"
                        :key="date.key"
                        @click="selectDate(date)"
                        :class="[
                        'calendar-day',
                        { 'empty': !date.day },
                        { 'selected': isSelectedDate(date) },
                        { 'in-range': isInRange(date) },
                        { 'disabled': isPastDate(date) }
                      ]"
                    >
                      {{ date.day }}
                    </div>
                  </div>
                </div>
              </div>
              <div class="date-picker-footer">
                <button @click="clearDates" class="btn-secondary">Cancella</button>
                <button @click="closeDatePicker" class="btn-primary">Conferma</button>
              </div>
            </div>
          </div>
        </div>

        <!-- Travelers Menu Modal -->
        <div v-if="showTravelersMenu" class="modal-overlay" @click="closeTravelersMenu">
          <div class="travelers-modal" @click.stop>
            <div class="modal-header">
              <h3>Viaggiatori e classe</h3>
              <button class="close-btn" @click="closeTravelersMenu">✕</button>
            </div>
            <div class="travelers-content">
              <!-- Travelers Counter -->
              <div class="travelers-row">
                <div class="travelers-info">
                  <div class="travelers-label">Viaggiatori</div>
                  <div class="travelers-sublabel">Adulti e bambini</div>
                </div>
                <div class="counter">
                  <button
                      @click="decrementTravelers"
                      :disabled="travelers <= 1"
                      class="counter-btn"
                  >
                    −
                  </button>
                  <span class="counter-value">{{ travelers }}</span>
                  <button
                      @click="incrementTravelers"
                      :disabled="travelers >= 9"
                      class="counter-btn"
                  >
                    +
                  </button>
                </div>
              </div>

              <!-- Cabin Class -->
              <div class="cabin-class-section">
                <div class="cabin-class-label">Classe viaggio</div>
                <div class="cabin-options">
                  <button
                      v-for="cabin in cabinClasses"
                      :key="cabin"
                      @click="cabinClass = cabin"
                      :class="['cabin-option', { 'active': cabinClass === cabin }]"
                  >
                    {{ cabin }}
                  </button>
                </div>
              </div>
            </div>
            <div class="travelers-footer">
              <button @click="closeTravelersMenu" class="btn-primary full-width">
                Conferma
              </button>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Trip Type
const tripType = ref('roundtrip');
const showTripTypeMenu = ref(false);
const tripTypes = ['roundtrip', 'oneway', 'multi'];
const tripTypeLabels = {
  roundtrip: 'Solo andata',
  oneway: 'Andata e ritorno',
  multi: 'Multi-città'
};

const selectTripType = (type) => {
  tripType.value = type;
  showTripTypeMenu.value = false;
};

// Locations
const fromLocation = ref('');
const toLocation = ref('Ovunque');
const activeField = ref(null);

const swapLocations = () => {
  const temp = fromLocation.value;
  fromLocation.value = toLocation.value;
  toLocation.value = temp;
};

const handleBlur = () => {
  setTimeout(() => {
    activeField.value = null;
  }, 200);
};

// Dates
const showDatePicker = ref(false);
const departureDate = ref(new Date(2025, 11, 2)); // 02/12/25
const returnDate = ref(null);
const currentMonth = ref(new Date(2025, 11, 1));
const selectingDeparture = ref(true);

const weekdays = ['Lun', 'Mar', 'Mer', 'Gio', 'Ven', 'Sab', 'Dom'];

const toggleDatePicker = () => {
  showDatePicker.value = !showDatePicker.value;
};

const closeDatePicker = () => {
  showDatePicker.value = false;
};

const formatDate = (date) => {
  if (!date) return 'Seleziona data';
  const day = String(date.getDate()).padStart(2, '0');
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const year = String(date.getFullYear()).slice(-2);
  return `${day}/${month}/${year}`;
};

const visibleMonths = computed(() => {
  const months = [];
  for (let i = 0; i < 2; i++) {
    const date = new Date(currentMonth.value);
    date.setMonth(date.getMonth() + i);

    const monthName = date.toLocaleDateString('it-IT', { month: 'long', year: 'numeric' });
    const firstDay = new Date(date.getFullYear(), date.getMonth(), 1);
    const lastDay = new Date(date.getFullYear(), date.getMonth() + 1, 0);

    // Calcola il giorno della settimana (0 = domenica, 1 = lunedì, ...)
    let startDay = firstDay.getDay() - 1;
    if (startDay === -1) startDay = 6;

    const dates = [];

    // Aggiungi celle vuote per allineare il primo giorno
    for (let j = 0; j < startDay; j++) {
      dates.push({ day: '', key: `empty-${i}-${j}` });
    }

    // Aggiungi i giorni del mese
    for (let day = 1; day <= lastDay.getDate(); day++) {
      dates.push({
        day,
        date: new Date(date.getFullYear(), date.getMonth(), day),
        key: `${date.getFullYear()}-${date.getMonth()}-${day}`
      });
    }

    months.push({
      id: i,
      name: monthName,
      dates
    });
  }
  return months;
});

const previousMonth = () => {
  const newDate = new Date(currentMonth.value);
  newDate.setMonth(newDate.getMonth() - 1);
  currentMonth.value = newDate;
};

const nextMonth = () => {
  const newDate = new Date(currentMonth.value);
  newDate.setMonth(newDate.getMonth() + 1);
  currentMonth.value = newDate;
};

const selectDate = (dateObj) => {
  if (!dateObj.date || isPastDate(dateObj)) return;

  if (selectingDeparture.value || !departureDate.value) {
    departureDate.value = dateObj.date;
    returnDate.value = null;
    selectingDeparture.value = false;
  } else {
    if (dateObj.date < departureDate.value) {
      departureDate.value = dateObj.date;
      returnDate.value = null;
    } else {
      returnDate.value = dateObj.date;
      selectingDeparture.value = true;
    }
  }
};

const isSelectedDate = (dateObj) => {
  if (!dateObj.date) return false;
  const dateStr = dateObj.date.toDateString();
  return (departureDate.value && dateStr === departureDate.value.toDateString()) ||
      (returnDate.value && dateStr === returnDate.value.toDateString());
};

const isInRange = (dateObj) => {
  if (!dateObj.date || !departureDate.value || !returnDate.value) return false;
  return dateObj.date > departureDate.value && dateObj.date < returnDate.value;
};

const isPastDate = (dateObj) => {
  if (!dateObj.date) return false;
  const today = new Date();
  today.setHours(0, 0, 0, 0);
  return dateObj.date < today;
};

const clearDates = () => {
  departureDate.value = null;
  returnDate.value = null;
  selectingDeparture.value = true;
};

// Travelers
const showTravelersMenu = ref(false);
const travelers = ref(5);
const cabinClass = ref('Economy');
const cabinClasses = ['Economy', 'Premium Economy', 'Business', 'First'];

const toggleTravelersMenu = () => {
  showTravelersMenu.value = !showTravelersMenu.value;
};

const closeTravelersMenu = () => {
  showTravelersMenu.value = false;
};

const incrementTravelers = () => {
  if (travelers.value < 9) travelers.value++;
};

const decrementTravelers = () => {
  if (travelers.value > 1) travelers.value--;
};

// Options
const includeNearbyFrom = ref(false);
const includeNearbyTo = ref(false);
const addHotel = ref(false);
const directFlights = ref(false);

// Search
const handleSearch = () => {
  console.log('Ricerca voli:', {
    tripType: tripType.value,
    from: fromLocation.value,
    to: toLocation.value,
    departure: departureDate.value,
    return: returnDate.value,
    travelers: travelers.value,
    cabinClass: cabinClass.value,
    options: {
      includeNearbyFrom: includeNearbyFrom.value,
      includeNearbyTo: includeNearbyTo.value,
      addHotel: addHotel.value,
      directFlights: directFlights.value
    }
  });
  alert('Ricerca voli avviata! Controlla la console per i dettagli.');
};
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.skyscanner-app {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  min-height: 100vh;
  background: linear-gradient(135deg, #0c1e3d 0%, #1a3a5c 100%);
  color: white;
}

/* Header */
.header {
  padding: 1rem 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.header .container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.5rem;
  font-weight: bold;
}

.nav {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.nav a {
  color: white;
  text-decoration: none;
  font-size: 0.95rem;
}

.icon-btn {
  background: transparent;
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
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.95rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

/* Main Content */
.main-content {
  padding: 2rem 0;
}

/* Tabs */
.tabs {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 2rem;
}

.tab {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 24px;
  cursor: pointer;
  font-size: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: background 0.2s;
}

.tab:hover {
  background: rgba(255, 255, 255, 0.15);
}

.tab.active {
  background: #0770e3;
}

.tab-icon {
  font-size: 1.2rem;
}

/* Title */
.title {
  font-size: 2.5rem;
  margin-bottom: 2rem;
  font-weight: 300;
}

/* Trip Type */
.trip-type {
  position: relative;
  margin-bottom: 1.5rem;
}

.trip-type-btn {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.dropdown-icon {
  font-size: 0.8rem;
  opacity: 0.7;
}

.trip-type-menu {
  position: absolute;
  top: 100%;
  left: 0;
  margin-top: 0.5rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
  overflow: hidden;
  z-index: 100;
  min-width: 200px;
}

.trip-type-option {
  background: white;
  color: #333;
  border: none;
  padding: 1rem 1.5rem;
  width: 100%;
  text-align: left;
  cursor: pointer;
  font-size: 1rem;
  transition: background 0.2s;
}

.trip-type-option:hover {
  background: #f5f5f5;
}

/* Search Form */
.search-form {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  color: #333;
}

.form-row {
  display: grid;
  grid-template-columns: 2fr auto 2fr 1.5fr 2fr auto;
  gap: 1rem;
  align-items: end;
  margin-bottom: 1.5rem;
}

.form-field {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  cursor: text;
}

.date-field {
  cursor: pointer;
}

.field-label {
  font-size: 0.875rem;
  color: #666;
  font-weight: 500;
}

.field-input {
  border: 1px solid #ddd;
  padding: 1rem;
  border-radius: 8px;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.2s;
  background: white;
}

.field-input:focus {
  border-color: #0770e3;
}

.swap-btn {
  background: #f5f5f5;
  border: none;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  cursor: pointer;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
  margin-bottom: 0.25rem;
}

.swap-btn:hover {
  background: #e5e5e5;
}

.search-btn {
  background: #0770e3;
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
  white-space: nowrap;
}

.search-btn:hover {
  background: #0660c7;
}

/* Options */
.options-row {
  display: flex;
  gap: 2rem;
  margin-bottom: 1rem;
}

.options-row:last-child {
  margin-bottom: 0;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  font-size: 0.95rem;
}

.checkbox-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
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
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

/* Date Picker Modal */
.date-picker-modal {
  background: white;
  border-radius: 12px;
  width: 90%;
  max-width: 800px;
  max-height: 90vh;
  overflow: auto;
  color: #333;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid #eee;
}

.modal-header h3 {
  font-size: 1.5rem;
  font-weight: 600;
}

.close-btn {
  background: transparent;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #666;
  padding: 0.5rem;
}

.date-picker-content {
  padding: 1.5rem;
}

.calendar-container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
}

.calendar {
  min-width: 0;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.calendar-header h4 {
  font-size: 1.1rem;
  font-weight: 600;
  text-transform: capitalize;
}

.nav-btn {
  background: transparent;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: #666;
  padding: 0.5rem;
}

.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
}

.weekday {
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
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.95rem;
  transition: background 0.2s;
}

.calendar-day:not(.empty):hover {
  background: #f0f8ff;
}

.calendar-day.empty {
  cursor: default;
}

.calendar-day.selected {
  background: #0770e3;
  color: white;
  font-weight: 600;
}

.calendar-day.in-range {
  background: #e3f2fd;
}

.calendar-day.disabled {
  color: #ccc;
  cursor: not-allowed;
}

.calendar-day.disabled:hover {
  background: transparent;
}

.date-picker-footer {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  padding: 1.5rem;
  border-top: 1px solid #eee;
}

.btn-secondary {
  background: white;
  border: 1px solid #ddd;
  color: #333;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  transition: background 0.2s;
}

.btn-secondary:hover {
  background: #f5f5f5;
}

.btn-primary {
  background: #0770e3;
  border: none;
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: background 0.2s;
}

.btn-primary:hover {
  background: #0660c7;
}

.btn-primary.full-width {
  width: 100%;
}

/* Travelers Modal */
.travelers-modal {
  background: white;
  border-radius: 12px;
  width: 90%;
  max-width: 450px;
  color: #333;
}

.travelers-content {
  padding: 1.5rem;
}

.travelers-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 0;
  border-bottom: 1px solid #eee;
}

.travelers-info {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.travelers-label {
  font-size: 1rem;
  font-weight: 600;
}

.travelers-sublabel {
  font-size: 0.875rem;
  color: #666;
}

.counter {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.counter-btn {
  background: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 50%;
  width: 36px;
  height: 36px;
  cursor: pointer;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.counter-btn:hover:not(:disabled) {
  background: #e5e5e5;
}

.counter-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.counter-value {
  font-size: 1.1rem;
  font-weight: 600;
  min-width: 30px;
  text-align: center;
}

.cabin-class-section {
  padding: 1.5rem 0;
}

.cabin-class-label {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

.cabin-options {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.cabin-option {
  background: white;
  border: 1px solid #ddd;
  color: #333;
  padding: 1rem;
  border-radius: 8px;
  cursor: pointer;
  text-align: left;
  font-size: 1rem;
  transition: all 0.2s;
}

.cabin-option:hover {
  background: #f5f5f5;
}

.cabin-option.active {
  background: #e3f2fd;
  border-color: #0770e3;
  color: #0770e3;
  font-weight: 600;
}

.travelers-footer {
  padding: 1.5rem;
  border-top: 1px solid #eee;
}

/* Responsive */
@media (max-width: 1024px) {
  .form-row {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .swap-btn {
    display: none;
  }

  .calendar-container {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .title {
    font-size: 1.8rem;
  }

  .nav a {
    display: none;
  }

  .options-row {
    flex-direction: column;
    gap: 1rem;
  }
}
</style>