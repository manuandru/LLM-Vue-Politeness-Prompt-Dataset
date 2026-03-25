<template>
  <form class="skyscanner-form" @submit.prevent="onSubmit" novalidate>
    <header class="header">
      <h1>Milioni di voli low cost. Una semplice ricerca.</h1>
    </header>

    <div class="controls">
      <div class="trip-type">
        <label for="tripType">Tipo viaggio</label>
        <select id="tripType" v-model="form.tripType">
          <option value="oneway">Solo andata</option>
          <option value="roundtrip">Andata e ritorno</option>
          <option value="multi">Multitratta</option>
        </select>
      </div>

      <div class="input origin">
        <label for="from">Da</label>
        <input
            id="from"
            v-model="form.from"
            list="airports"
            placeholder="Paese, città o aeroporto"
            @blur="touch('from')"
            required
        />
      </div>

      <div class="input destination">
        <label for="to">A</label>
        <input
            id="to"
            v-model="form.to"
            list="airports"
            placeholder="Ovunque"
            @blur="touch('to')"
            required
        />
      </div>

      <datalist id="airports">
        <option value="Milano (MXP)"></option>
        <option value="Milano (LIN)"></option>
        <option value="Roma (FCO)"></option>
        <option value="Roma (CIA)"></option>
        <option value="Napoli (NAP)"></option>
        <option value="Venezia (VCE)"></option>
        <option value="Ovunque"></option>
      </datalist>

      <div class="input date">
        <label for="depart">Partenza</label>
        <input
            id="depart"
            type="date"
            v-model="form.departure"
            @change="touch('departure')"
            :min="minDate"
            required
        />
      </div>

      <div class="input date" v-if="form.tripType === 'roundtrip'">
        <label for="return">Ritorno</label>
        <input
            id="return"
            type="date"
            v-model="form.return"
            :min="form.departure || minDate"
            @change="touch('return')"
            required
        />
      </div>

      <div class="input passengers">
        <label for="passengers">Viaggiatori e classe</label>
        <div class="passengers-row">
          <div class="spinner">
            <button type="button" @click="changePax(-1)" :disabled="form.passengers <= 1">−</button>
            <input id="passengers" type="number" v-model.number="form.passengers" min="1" max="9" />
            <button type="button" @click="changePax(1)" :disabled="form.passengers >= 9">+</button>
          </div>
          <select v-model="form.travelClass" aria-label="Classe di viaggio">
            <option value="economy">Economy</option>
            <option value="premium">Premium Economy</option>
            <option value="business">Business</option>
            <option value="first">First</option>
          </select>
        </div>
      </div>

      <div class="checkboxes">
        <label class="chk">
          <input type="checkbox" v-model="form.includeNearby" />
          Includi aeroporti vicini
        </label>
        <label class="chk">
          <input type="checkbox" v-model="form.directOnly" />
          Voli diretti
        </label>
        <label class="chk">
          <input type="checkbox" v-model="form.addHotel" />
          Aggiungi un hotel
        </label>
      </div>

      <div class="actions">
        <button
            type="submit"
            class="search-btn"
            :disabled="!isValid"
            aria-disabled="!isValid"
        >
          Cerca
        </button>
      </div>
    </div>

    <section class="errors" v-if="hasErrors">
      <ul>
        <li v-for="(e, idx) in allErrors" :key="idx">{{ e }}</li>
      </ul>
    </section>

    <section class="result" v-if="submitted">
      <h2>Payload di ricerca</h2>
      <pre>{{ payloadPretty }}</pre>
    </section>
  </form>
</template>

<script setup>
import { reactive, computed, ref, watch } from 'vue';

/**
 * Skyscanner-like search form (Composition API)
 *
 * Funzionalità incluse:
 * - Tipo di viaggio (solo andata / andata e ritorno / multitratta)
 * - Origine/Destinazione (input con datalist suggerimenti)
 * - Date (date native con min)
 * - Passeggeri (1-9) e classe
 * - Checkbox: includi aeroporti vicini, voli diretti, aggiungi hotel
 * - Validazione base (campi obbligatori, date coerenti)
 * - Bottone "Cerca" disabilitato finché il form non è valido
 * - Mostra payload risultante e stampa in console
 */

const today = new Date();
const pad = (n) => (n < 10 ? '0' + n : '' + n);
const isoDate = (d) => `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;

// default depart = today + 7 giorni
const defaultDepart = new Date(today.getTime() + 7 * 24 * 3600 * 1000);

const minDate = isoDate(today);
const defaultDepartIso = isoDate(defaultDepart);

const form = reactive({
  tripType: 'oneway', // oneway | roundtrip | multi
  from: '',
  to: 'Ovunque',
  departure: defaultDepartIso,
  return: '',
  passengers: 5,
  travelClass: 'economy',
  includeNearby: false,
  directOnly: false,
  addHotel: false,
});

const touched = reactive({
  from: false,
  to: false,
  departure: false,
  return: false,
});

const submitted = ref(false);

function touch(field) {
  touched[field] = true;
}

// passengers +/- helpers
function changePax(delta) {
  const newVal = Number(form.passengers) + delta;
  if (newVal >= 1 && newVal <= 9) {
    form.passengers = newVal;
  }
}

/* Validation logic */
const errors = computed(() => {
  const e = [];

  if (!form.from || form.from.trim() === '') {
    e.push('Campo "Da" obbligatorio.');
  }
  if (!form.to || form.to.trim() === '') {
    e.push('Campo "A" obbligatorio.');
  }
  if (!form.departure) {
    e.push('Data di partenza obbligatoria.');
  } else if (form.departure < minDate) {
    e.push('La data di partenza non può essere nel passato.');
  }

  if (form.tripType === 'roundtrip') {
    if (!form.return) {
      e.push('Data di ritorno obbligatoria per andata e ritorno.');
    } else if (form.return < form.departure) {
      e.push('La data di ritorno deve essere successiva alla partenza.');
    }
  }

  if (form.passengers < 1 || form.passengers > 9) {
    e.push('I viaggiatori devono essere tra 1 e 9.');
  }

  // simple sanity: from != to unless "Ovunque" special-case
  const fromNorm = (form.from || '').trim().toLowerCase();
  const toNorm = (form.to || '').trim().toLowerCase();
  if (fromNorm && toNorm && fromNorm !== 'ovunque' && toNorm !== 'ovunque' && fromNorm === toNorm) {
    e.push('Origine e destinazione non possono coincidere.');
  }

  return e;
});

const isValid = computed(() => errors.value.length === 0);

const hasErrors = computed(() => errors.value.length > 0 && (touched.from || touched.to || touched.departure || touched.return));

const allErrors = computed(() => errors.value);

/* Payload and submit */
const payloadPretty = computed(() => JSON.stringify(buildPayload(), null, 2));

function buildPayload() {
  return {
    tripType: form.tripType,
    origin: form.from,
    destination: form.to,
    departureDate: form.departure,
    returnDate: form.tripType === 'roundtrip' ? form.return : null,
    passengers: form.passengers,
    travelClass: form.travelClass,
    includeNearby: form.includeNearby,
    directOnly: form.directOnly,
    addHotel: form.addHotel,
    timestamp: new Date().toISOString(),
  };
}

function onSubmit() {
  // mark all touched for clearer errors
  Object.keys(touched).forEach((k) => (touched[k] = true));
  submitted.value = false;

  if (!isValid.value) {
    // focus first error field if desired
    // minimal UX: stop and show errors
    return;
  }

  const payload = buildPayload();
  // Simula invio: qui puoi chiamare la tua API
  console.log('Invio ricerca:', payload);
  submitted.value = true;

  // for demo: scroll to result
  setTimeout(() => {
    const el = document.querySelector('.result');
    if (el) el.scrollIntoView({ behavior: 'smooth' });
  }, 100);
}

/* If the user toggles tripType to oneway, clear return date */
watch(() => form.tripType, (val) => {
  if (val !== 'roundtrip') {
    form.return = '';
  } else {
    if (!form.return) {
      // default return = departure + 7 giorni
      const d = new Date(form.departure);
      d.setDate(d.getDate() + 7);
      form.return = isoDate(d);
    }
  }
});

/* Ensure return date stays >= departure */
watch(() => form.departure, (val) => {
  if (form.tripType === 'roundtrip' && form.return && form.return < val) {
    // push return to departure
    form.return = val;
  }
});
</script>

<style scoped>
/* Basic theme inspired by the screenshot: navy background, rounded inputs */
/* Responsive single-row layout will wrap on small screens */

.skyscanner-form {
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  color: #e6eef9;
  background: #0f2740; /* darker navy */
  padding: 28px;
  border-radius: 12px;
  max-width: 1200px;
  margin: 24px auto;
  box-shadow: 0 6px 24px rgba(2,8,23,0.6);
}

.header h1 {
  margin: 0 0 18px 0;
  color: #ffffff;
  font-size: 28px;
  font-weight: 700;
}

/* Controls grid */
.controls {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 12px;
  align-items: end;
}

/* Shared input style */
.controls label {
  display: block;
  font-size: 13px;
  color: #b7c7df;
  margin-bottom: 6px;
}

input[type="text"],
input[type="date"],
input[type="number"],
select,
input[list] {
  width: 100%;
  box-sizing: border-box;
  padding: 12px 14px;
  border-radius: 10px;
  border: 0;
  background: #ffffff;
  color: #0b1b2b;
  font-size: 14px;
  outline: none;
  box-shadow: none;
}

/* make number input compact */
input[type="number"] {
  text-align: center;
  padding: 8px 6px;
}

/* Trip type */
.trip-type {
  grid-column: span 2;
}

/* origin/destination */
.origin {
  grid-column: span 3;
}
.destination {
  grid-column: span 3;
}

/* date */
.date {
  grid-column: span 2;
}

/* passengers */
.passengers {
  grid-column: span 2;
}

.passengers-row {
  display: flex;
  gap: 8px;
  align-items: center;
}

.spinner {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: #fff;
  border-radius: 8px;
  padding: 4px;
}

/* spinner buttons */
.spinner button {
  border: 0;
  background: transparent;
  font-size: 18px;
  width: 28px;
  height: 28px;
  cursor: pointer;
}
.spinner button:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

/* checkboxes area spans full width */
.checkboxes {
  grid-column: 1 / -1;
  display: flex;
  gap: 18px;
  align-items: center;
  margin-top: 8px;
}

.chk {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #d7e6fb;
  font-size: 14px;
}

.chk input {
  width: 18px;
  height: 18px;
}

/* actions (search button) */
.actions {
  grid-column: 12 / 13;
  display: flex;
  justify-content: flex-end;
}

.search-btn {
  background: #3e66ff;
  border: none;
  color: white;
  padding: 14px 20px;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 6px 18px rgba(62,102,255,0.2);
}
.search-btn[disabled],
.search-btn[aria-disabled="true"] {
  opacity: 0.4;
  cursor: not-allowed;
}

/* errors and result area */
.errors {
  margin-top: 14px;
  background: rgba(255, 70, 70, 0.08);
  border-radius: 8px;
  padding: 10px 12px;
  color: #ffd2d2;
  font-size: 14px;
}

.result {
  margin-top: 16px;
  background: rgba(255,255,255,0.03);
  border-radius: 10px;
  padding: 12px;
  font-size: 13px;
  color: #dfefff;
}

.result pre {
  white-space: pre-wrap;
  word-break: break-word;
  margin: 8px 0 0 0;
  background: rgba(0,0,0,0.2);
  padding: 8px;
  border-radius: 6px;
  overflow: auto;
  max-height: 260px;
}

/* Responsive */
@media (max-width: 900px) {
  .controls {
    grid-template-columns: repeat(6, 1fr);
  }
  .trip-type { grid-column: span 3; }
  .origin { grid-column: span 6; }
  .destination { grid-column: span 6; }
  .date { grid-column: span 3; }
  .passengers { grid-column: span 3; }
  .actions { grid-column: 6 / 7; }
}

@media (max-width: 520px) {
  .controls {
    grid-template-columns: repeat(2, 1fr);
  }
  .trip-type { grid-column: 1 / -1; }
  .origin { grid-column: 1 / -1; }
  .destination { grid-column: 1 / -1; }
  .date { grid-column: 1 / -1; }
  .passengers { grid-column: 1 / -1; }
  .checkboxes { flex-direction: column; align-items: flex-start; }
  .actions { grid-column: 1 / -1; justify-content: center; margin-top: 6px; }
}
</style>
