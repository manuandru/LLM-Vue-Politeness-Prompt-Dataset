<template>
  <form class="skyscanner-form" @submit.prevent="onSearch" aria-labelledby="form-title">
    <header class="form-header">
      <h1 id="form-title">Milioni di voli low cost. Una semplice ricerca.</h1>
    </header>

    <div class="form-controls">

      <!-- Tipo viaggio -->
      <fieldset class="trip-type" aria-label="Tipo di viaggio">
        <label for="tripType">Tipo viaggio</label>
        <select id="tripType" v-model="state.tripType" @change="onTripTypeChange" aria-describedby="tripTypeDesc">
          <option value="oneway">Solo andata</option>
          <option value="roundtrip">Andata e ritorno</option>
        </select>
        <small id="tripTypeDesc" class="visually-hidden">Seleziona solo andata o andata e ritorno</small>
      </fieldset>

      <!-- Origine -->
      <fieldset class="location-field" aria-label="Partenza">
        <label for="origin">Da</label>
        <div class="autocomplete">
          <input
              id="origin"
              type="text"
              inputmode="search"
              placeholder="Paese, città o aeroporto"
              autocomplete="off"
              v-model="state.originQuery"
              @input="updateOriginSuggestions"
              @focus="originFocused = true"
              @blur="delayedHide('origin')"
              aria-autocomplete="list"
              aria-controls="origin-list"
              :aria-expanded="originFocused && originSuggestions.length > 0"
          />
          <ul id="origin-list" class="suggestions" v-if="originFocused && originSuggestions.length">
            <li
                v-for="(s, idx) in originSuggestions"
                :key="`o-${idx}`"
                @mousedown.prevent="chooseOrigin(s)"
                role="option"
            >{{ s.label }}</li>
          </ul>
        </div>

        <label class="checkbox-inline">
          <input type="checkbox" v-model="state.originIncludeNearby" />
          Includi aeroporti vicini
        </label>
      </fieldset>

      <!-- Destinazione -->
      <fieldset class="location-field" aria-label="Destinazione">
        <label for="destination">A</label>
        <div class="autocomplete">
          <input
              id="destination"
              type="text"
              inputmode="search"
              placeholder="Ovunque"
              autocomplete="off"
              v-model="state.destinationQuery"
              @input="updateDestinationSuggestions"
              @focus="destinationFocused = true"
              @blur="delayedHide('destination')"
              aria-autocomplete="list"
              aria-controls="dest-list"
              :aria-expanded="destinationFocused && destinationSuggestions.length > 0"
          />
          <ul id="dest-list" class="suggestions" v-if="destinationFocused && destinationSuggestions.length">
            <li
                v-for="(s, idx) in destinationSuggestions"
                :key="`d-${idx}`"
                @mousedown.prevent="chooseDestination(s)"
                role="option"
            >{{ s.label }}</li>
          </ul>
        </div>

        <label class="checkbox-inline">
          <input type="checkbox" v-model="state.destinationIncludeNearby" />
          Includi aeroporti vicini
        </label>
      </fieldset>

      <!-- Date -->
      <fieldset class="date-field" aria-label="Date viaggio">
        <label for="departDate">Partenza</label>
        <input id="departDate" type="date" v-model="state.departDate" :min="minDate" required />

        <div v-if="state.tripType === 'roundtrip'">
          <label for="returnDate">Ritorno</label>
          <input
              id="returnDate"
              type="date"
              v-model="state.returnDate"
              :min="state.departDate || minDate"
              required
          />
        </div>
      </fieldset>

      <!-- Viaggiatori e classe -->
      <fieldset class="travellers-field" aria-label="Viaggiatori e classe di viaggio">
        <label for="travellersSummary">Viaggiatori e classe viaggio</label>
        <button
            id="travellersSummary"
            type="button"
            class="travellers-summary"
            @click="toggleTravellers"
            :aria-expanded="travellersOpen"
            aria-haspopup="dialog"
        >
          {{ travellersSummary }}
        </button>

        <div class="travellers-panel" v-if="travellersOpen" role="dialog" aria-modal="false">
          <div class="counter-row" v-for="part in travellerParts" :key="part.key">
            <div class="counter-label">{{ part.label }}</div>
            <div class="counter-controls">
              <button type="button" @click="decrement(part.key)" :disabled="state.travellers[part.key] === part.min">−</button>
              <span class="counter-value">{{ state.travellers[part.key] }}</span>
              <button type="button" @click="increment(part.key)" :disabled="state.travellers[part.key] === part.max">+</button>
            </div>
          </div>

          <div class="class-select">
            <label for="cabin">Classe</label>
            <select id="cabin" v-model="state.cabin">
              <option value="Economy">Economy</option>
              <option value="Premium Economy">Premium Economy</option>
              <option value="Business">Business</option>
              <option value="First">First</option>
            </select>
          </div>

          <div class="traveller-actions">
            <button type="button" class="btn close" @click="toggleTravellers">Fatto</button>
            <button type="button" class="btn reset" @click="resetTravellers">Reset</button>
          </div>
        </div>
      </fieldset>

      <!-- Extra options -->
      <fieldset class="extras" aria-label="Opzioni aggiuntive">
        <label class="checkbox-inline">
          <input type="checkbox" v-model="state.directOnly" />
          Voli diretti
        </label>
        <label class="checkbox-inline">
          <input type="checkbox" v-model="state.addHotel" />
          Aggiungi un hotel
        </label>
      </fieldset>

      <!-- Search -->
      <div class="actions">
        <button type="submit" class="search-button" :disabled="searching">Cerca</button>
      </div>

    </div>

    <!-- Error area -->
    <div class="form-errors" role="status" aria-live="polite" v-if="errors.length">
      <ul>
        <li v-for="(e, i) in errors" :key="i" class="error">{{ e }}</li>
      </ul>
    </div>
  </form>
</template>

<script setup>
/*
  Skyscanner-like flight search form (Vue 3 SFC)
  - Uses Composition API via <script setup>
  - No external dependencies
  - Semantically structured
  - Basic local autocomplete (static dataset)
  - Uses native date inputs for calendar selection
*/

import { ref, reactive, computed, watch } from 'vue';

/* -------------------------
   Static dataset for autocomplete
   In real app this should be replaced by an API call.
   Each item has a code and label (city / airport).
   ------------------------- */
const AIRPORTS = [
  { code: 'FCO', label: 'Roma Fiumicino (FCO) - Italia' },
  { code: 'CIA', label: 'Roma Ciampino (CIA) - Italia' },
  { code: 'MXP', label: 'Milano Malpensa (MXP) - Italia' },
  { code: 'LIN', label: 'Milano Linate (LIN) - Italia' },
  { code: 'VCE', label: 'Venezia Marco Polo (VCE) - Italia' },
  { code: 'NAP', label: 'Napoli (NAP) - Italia' },
  { code: 'GOA', label: 'Genova (GOA) - Italia' },
  { code: 'BLQ', label: 'Bologna (BLQ) - Italia' },
  { code: 'LON', label: 'Londra (qualsiasi aeroporto) - Regno Unito' },
  { code: 'NYC', label: 'New York (qualsiasi aeroporto) - USA' },
  { code: 'PAR', label: 'Parigi (qualsiasi aeroporto) - Francia' },
  { code: 'ANY', label: 'Ovunque' }
];

/* -------------------------
   Reactive state
   ------------------------- */
const state = reactive({
  tripType: 'oneway', // 'oneway' | 'roundtrip'
  originQuery: '',
  destinationQuery: 'Ovunque',
  originIncludeNearby: false,
  destinationIncludeNearby: false,
  origin: null, // chosen airport object
  destination: null,
  departDate: '',
  returnDate: '',
  travellers: { adults: 1, children: 0, infants: 0 },
  cabin: 'Economy',
  directOnly: false,
  addHotel: false
});

const minDate = (() => {
  const d = new Date();
  d.setHours(0, 0, 0, 0);
  const iso = d.toISOString().slice(0, 10);
  return iso;
})();

/* UI state */
const originSuggestions = ref([]);
const destinationSuggestions = ref([]);
const originFocused = ref(false);
const destinationFocused = ref(false);
const travellersOpen = ref(false);
const searching = ref(false);
const errors = ref([]);

/* Traveller parts config for UI generation */
const travellerParts = [
  { key: 'adults', label: 'Adulti', min: 1, max: 9 },
  { key: 'children', label: 'Bambini (2-11)', min: 0, max: 8 },
  { key: 'infants', label: 'Neonati (<2)', min: 0, max: 8 }
];

/* -------------------------
   Computed
   ------------------------- */
const travellersSummary = computed(() => {
  const total =
      state.travellers.adults + state.travellers.children + state.travellers.infants;
  return `${total} viaggiatori, ${state.cabin}`;
});

/* -------------------------
   Helpers
   ------------------------- */
function searchAirports(query) {
  if (!query || !query.trim()) return AIRPORTS.slice(0, 6);
  const q = query.toLowerCase();
  return AIRPORTS.filter(a => a.label.toLowerCase().includes(q) || a.code.toLowerCase().includes(q)).slice(0, 8);
}

/* Autocomplete handlers */
function updateOriginSuggestions() {
  originSuggestions.value = searchAirports(state.originQuery);
}

function updateDestinationSuggestions() {
  destinationSuggestions.value = searchAirports(state.destinationQuery);
}

function chooseOrigin(item) {
  state.origin = item;
  state.originQuery = item.label;
  originSuggestions.value = [];
  originFocused.value = false;
}

function chooseDestination(item) {
  state.destination = item;
  state.destinationQuery = item.label;
  destinationSuggestions.value = [];
  destinationFocused.value = false;
}

/* When blurred, small delay to allow click on suggestion */
function delayedHide(kind) {
  setTimeout(() => {
    if (kind === 'origin') originFocused.value = false;
    if (kind === 'destination') destinationFocused.value = false;
  }, 150);
}

/* Travellers controls */
function toggleTravellers() {
  travellersOpen.value = !travellersOpen.value;
}
function increment(key) {
  const part = travellerParts.find(p => p.key === key);
  if (!part) return;
  if (state.travellers[key] < part.max) {
    state.travellers[key]++;
  }
}
function decrement(key) {
  const part = travellerParts.find(p => p.key === key);
  if (!part) return;
  if (state.travellers[key] > part.min) {
    state.travellers[key]--;
  }
}
function resetTravellers() {
  state.travellers = { adults: 1, children: 0, infants: 0 };
  state.cabin = 'Economy';
}

/* Trip type change */
function onTripTypeChange() {
  if (state.tripType === 'oneway') {
    state.returnDate = '';
  }
}

/* -------------------------
   Validation & Search
   ------------------------- */
watch(
    () => state.departDate,
    (val) => {
      // if depart changed and return is before depart, clear return
      if (state.returnDate && state.returnDate < val) {
        state.returnDate = '';
      }
    }
);

function validate() {
  errors.value = [];
  if (!state.originQuery || !state.origin) {
    errors.value.push('Inserisci un aeroporto/città di partenza valido.');
  }
  if (!state.destinationQuery) {
    errors.value.push('Inserisci una destinazione.');
  }
  if (!state.departDate) {
    errors.value.push('Seleziona la data di partenza.');
  }
  if (state.tripType === 'roundtrip' && !state.returnDate) {
    errors.value.push('Seleziona la data di ritorno.');
  }
  if (state.tripType === 'roundtrip' && state.returnDate && state.departDate && state.returnDate < state.departDate) {
    errors.value.push('La data di ritorno non può essere precedente alla partenza.');
  }
  // traveller counts
  const totalTravellers = state.travellers.adults + state.travellers.children + state.travellers.infants;
  if (totalTravellers < 1) {
    errors.value.push('Deve esserci almeno 1 viaggiatore.');
  }
  // Example limit
  if (totalTravellers > 9) {
    errors.value.push('Numero massimo di viaggiatori è 9.');
  }
  return errors.value.length === 0;
}

function buildSearchPayload() {
  return {
    tripType: state.tripType,
    origin: state.origin || { label: state.originQuery },
    destination: state.destination || { label: state.destinationQuery },
    originIncludeNearby: state.originIncludeNearby,
    destinationIncludeNearby: state.destinationIncludeNearby,
    departDate: state.departDate,
    returnDate: state.tripType === 'roundtrip' ? state.returnDate : null,
    travellers: { ...state.travellers },
    cabin: state.cabin,
    directOnly: state.directOnly,
    addHotel: state.addHotel,
    timestamp: new Date().toISOString()
  };
}

async function onSearch() {
  if (!validate()) return;
  searching.value = true;
  errors.value = [];

  const payload = buildSearchPayload();

  // In real app: call API here (fetch/axios). For now we just log.
  // Simulate small delay
  await new Promise(res => setTimeout(res, 400));

  // Emulate navigation / result fetch
  console.log('Ricerca voli payload:', payload);

  // Replace with real navigation or event emit in app:
  // router.push({ name: 'results', query: { ... } })
  searching.value = false;
  // Provide user feedback (could be toast etc.)
  // For demo: show minimal success
  errors.value.push('Ricerca eseguita (demo). Controlla console per payload.');
}

/* -------------------------
   Small UX: if user types "Ovunque" select the ANY airport
   ------------------------- */
watch(
    () => state.destinationQuery,
    (val) => {
      if (val && val.toLowerCase().includes('ovunque')) {
        const any = AIRPORTS.find(a => a.code === 'ANY');
        if (any) {
          state.destination = any;
          destinationSuggestions.value = [];
        }
      }
    }
);
</script>

<style scoped>
/* Basic reset for the component */
.skyscanner-form {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  color: #0a2540;
  background: #0f2440;
  padding: 28px;
  border-radius: 12px;
  max-width: 1200px;
  margin: 12px auto;
  box-sizing: border-box;
  color: #e9f1fb;
}

/* Header */
.form-header h1 {
  font-size: 28px;
  margin: 0 0 18px;
  color: #ffffff;
}

/* Layout grid for controls */
.form-controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 14px;
  align-items: start;
}

/* Fieldsets and labels */
fieldset {
  border: none;
  padding: 0;
  margin: 0;
}
label {
  display: block;
  font-weight: 600;
  margin-bottom: 8px;
  color: #cfe6ff;
}

/* Inputs */
input[type="text"], input[type="date"], select {
  width: 100%;
  padding: 12px 10px;
  border-radius: 8px;
  border: 1px solid rgba(255,255,255,0.07);
  background: #fff;
  color: #0a2540;
  box-sizing: border-box;
  font-size: 14px;
}

/* Autocomplete suggestions */
.autocomplete {
  position: relative;
}
.suggestions {
  position: absolute;
  left: 0;
  right: 0;
  top: calc(100% + 6px);
  background: #fff;
  color: #0a2540;
  border-radius: 8px;
  box-shadow: 0 6px 18px rgba(2,10,20,0.5);
  list-style: none;
  padding: 6px 6px;
  margin: 0;
  z-index: 40;
  max-height: 220px;
  overflow:auto;
}
.suggestions li {
  padding: 8px;
  cursor: pointer;
  border-radius: 6px;
}
.suggestions li:hover {
  background: rgba(0,0,0,0.06);
}

/* Inline checkboxes */
.checkbox-inline {
  display: flex;
  gap: 8px;
  align-items: center;
  margin-top: 10px;
  color: #cfe6ff;
}
.checkbox-inline input[type="checkbox"] {
  width: 18px;
  height: 18px;
}

/* Travellers panel */
.travellers-summary {
  width: 100%;
  text-align: left;
  padding: 12px;
  border-radius: 8px;
  background: #fff;
  color: #0a2540;
  font-size: 14px;
  border: 1px solid rgba(255,255,255,0.07);
}

.travellers-panel {
  position: absolute;
  background: #ffffff;
  color: #0a2540;
  padding: 12px;
  border-radius: 8px;
  width: 320px;
  box-shadow: 0 8px 28px rgba(0,0,0,0.35);
  z-index: 50;
  margin-top: 8px;
}

/* Counters */
.counter-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 8px 0;
}
.counter-label {
  font-weight: 600;
}
.counter-controls button {
  background: transparent;
  border: 1px solid #ccc;
  padding: 6px 10px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 18px;
}
.counter-value {
  display: inline-block;
  min-width: 28px;
  text-align: center;
  margin: 0 8px;
  font-weight: 600;
}

/* Class select inside travellers panel */
.class-select {
  margin-top: 12px;
}
.traveller-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 12px;
}
.btn {
  padding: 8px 12px;
  border-radius: 8px;
  cursor: pointer;
  border: none;
}
.btn.close {
  background: #0f62fe;
  color: #fff;
}
.btn.reset {
  background: #e6eefc;
  color: #0a2540;
}

/* Extras */
.extras {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

/* Actions */
.actions {
  display: flex;
  align-items: center;
  justify-content: center;
  grid-column: span 1;
}
.search-button {
  background: #3563ff;
  color: white;
  padding: 14px 22px;
  border-radius: 12px;
  border: none;
  font-size: 16px;
  cursor: pointer;
}

/* Errors */
.form-errors {
  margin-top: 16px;
  background: rgba(255,255,255,0.05);
  padding: 12px;
  border-radius: 8px;
}
.error {
  color: #ffd2d2;
}

/* Accessibility helper */
.visually-hidden {
  position: absolute !important;
  height: 1px; width: 1px;
  overflow: hidden;
  clip: rect(1px, 1px, 1px, 1px);
  white-space: nowrap;
}

/* Responsive tweaks */
@media (max-width: 700px) {
  .travellers-panel {
    position: static;
    width: 100%;
  }
  .form-controls {
    grid-template-columns: 1fr;
  }
}
</style>
