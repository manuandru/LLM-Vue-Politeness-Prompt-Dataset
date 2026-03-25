<template>
  <form @submit.prevent="handleSubmit" novalidate class="form">
    <div class="row">
      <label>Nome *</label>
      <input v-model.trim="form.firstName" type="text" />
      <small class="error" v-if="errors.firstName">{{ errors.firstName }}</small>
    </div>

    <div class="row">
      <label>Cognome *</label>
      <input v-model.trim="form.lastName" type="text" />
      <small class="error" v-if="errors.lastName">{{ errors.lastName }}</small>
    </div>

    <div class="row">
      <label>Email *</label>
      <input v-model.trim="form.email" type="email" />
      <small class="error" v-if="errors.email">{{ errors.email }}</small>
    </div>

    <div class="row">
      <label>Nazionalità *</label>
      <select v-model="form.nationality">
        <option value="">-- Seleziona nazionalità --</option>
        <option v-for="n in nationalities" :key="n.code" :value="n.name">{{ n.name }}</option>
      </select>
      <small class="error" v-if="errors.nationality">{{ errors.nationality }}</small>
    </div>

    <div class="row">
      <label>Paese di residenza *</label>
      <select v-model="form.country">
        <option value="">-- Seleziona paese --</option>
        <option v-for="c in countries" :key="c.code" :value="c.name">{{ c.name }}</option>
      </select>
      <small class="error" v-if="errors.country">{{ errors.country }}</small>
    </div>

    <div class="row">
      <label>Lingua preferita *</label>
      <select v-model="form.preferredLanguage">
        <option value="">-- Seleziona lingua --</option>
        <option v-for="l in languages" :key="l.code" :value="l.name">{{ l.name }}</option>
      </select>
      <small class="error" v-if="errors.preferredLanguage">{{ errors.preferredLanguage }}</small>
    </div>

    <div class="row">
      <label>Lingua alternativa</label>
      <select v-model="form.alternativeLanguage">
        <option value="">-- Seleziona lingua alternativa (opzionale) --</option>
        <option v-for="l in languages" :key="l.code + '-alt'" :value="l.name">{{ l.name }}</option>
      </select>
    </div>

    <div class="row">
      <label>Descrivi la tua richiesta *</label>
      <textarea v-model.trim="form.message" rows="6" placeholder="Inserisci dettagli..."></textarea>
      <small class="error" v-if="errors.message">{{ errors.message }}</small>
    </div>

    <div class="row consent">
      <label>
        <input type="checkbox" v-model="form.consentOptional" />
        Acconsento al trattamento dei dati a fini informativi (facoltativo)
      </label>
    </div>

    <div class="row consent">
      <label>
        <input type="checkbox" v-model="form.consentRequired" />
        Acconsento al trattamento dei dati secondo la normativa vigente (obbligatorio) *
      </label>
      <small class="error" v-if="errors.consentRequired">{{ errors.consentRequired }}</small>
    </div>

    <div class="row">
      <button type="submit">Invia richiesta</button>
    </div>

    <div v-if="submittedData" class="submitted">
      <h4>Dati inviati (debug)</h4>
      <pre>{{ submittedData }}</pre>
    </div>
  </form>
</template>

<script setup>
import { reactive, ref } from 'vue';

/*
  Componente per richiesta di assistenza in contesto europeo.
  - Validazioni base
  - Nessun invio reale: stampa i dati su console e mostra un riepilogo sotto il form
*/

const countries = [
  { code: 'AL', name: 'Albania' },
  { code: 'AD', name: 'Andorra' },
  { code: 'AM', name: 'Armenia' },
  { code: 'AT', name: 'Austria' },
  { code: 'AZ', name: 'Azerbaigian' },
  { code: 'BY', name: 'Bielorussia' },
  { code: 'BE', name: 'Belgio' },
  { code: 'BA', name: 'Bosnia ed Erzegovina' },
  { code: 'BG', name: 'Bulgaria' },
  { code: 'HR', name: 'Croazia' },
  { code: 'CY', name: 'Cipro' },
  { code: 'CZ', name: 'Repubblica Ceca' },
  { code: 'DK', name: 'Danimarca' },
  { code: 'EE', name: 'Estonia' },
  { code: 'FI', name: 'Finlandia' },
  { code: 'FR', name: 'Francia' },
  { code: 'GE', name: 'Georgia' },
  { code: 'DE', name: 'Germania' },
  { code: 'GR', name: 'Grecia' },
  { code: 'HU', name: 'Ungheria' },
  { code: 'IS', name: 'Islanda' },
  { code: 'IE', name: 'Irlanda' },
  { code: 'IT', name: 'Italia' },
  { code: 'XK', name: 'Kosovo' },
  { code: 'LV', name: 'Lettonia' },
  { code: 'LI', name: 'Liechtenstein' },
  { code: 'LT', name: 'Lituania' },
  { code: 'LU', name: 'Lussemburgo' },
  { code: 'MT', name: 'Malta' },
  { code: 'MD', name: 'Moldova' },
  { code: 'MC', name: 'Monaco' },
  { code: 'ME', name: 'Montenegro' },
  { code: 'NL', name: 'Paesi Bassi' },
  { code: 'MK', name: 'Repubblica di Macedonia del Nord' },
  { code: 'NO', name: 'Norvegia' },
  { code: 'PL', name: 'Polonia' },
  { code: 'PT', name: 'Portogallo' },
  { code: 'RO', name: 'Romania' },
  { code: 'RU', name: 'Federazione Russa' },
  { code: 'SM', name: 'San Marino' },
  { code: 'RS', name: 'Serbia' },
  { code: 'SK', name: 'Slovacchia' },
  { code: 'SI', name: 'Slovenia' },
  { code: 'ES', name: 'Spagna' },
  { code: 'SE', name: 'Svezia' },
  { code: 'CH', name: 'Svizzera' },
  { code: 'TR', name: 'Turchia' },
  { code: 'UA', name: 'Ucraina' },
  { code: 'GB', name: 'Regno Unito' },
  { code: 'VA', name: 'Città del Vaticano' }
];

const nationalities = countries.map(c => {
  // semplificata: usa il nome del paese come nome della nazionalità (es. "Italiano/a")
  // Per maggiore precisione si potrebbe mantenere un campo dedicated
  return { code: c.code, name: nationalityNameFromCountry(c.name) };
});

function nationalityNameFromCountry(countryName) {
  // semplicissima mappatura di base per lingua italiana
  const map = {
    'Italia': 'Italiana / Italiano',
    'Francia': 'Francese',
    'Germania': 'Tedesca / Tedesco',
    'Spagna': 'Spagnola / Spagnolo',
    'Regno Unito': 'Britannica / Britannico',
    'Portogallo': 'Portoghese',
    'Paesi Bassi': 'Olandese',
    'Belgio': 'Belga',
    'Svezia': 'Svedese',
    'Norvegia': 'Norvegese',
    'Danimarca': 'Danese',
    'Finlandia': 'Finlandese',
    'Polonia': 'Polacca / Polacco',
    'Grecia': 'Greca / Greco',
    'Romania': 'Rumena / Rumeno'
    // fallback per gli altri:
  };
  return map[countryName] || `${countryName} (nazionalità)`;
}

const languages = [
  { code: 'en', name: 'Inglese' },
  { code: 'fr', name: 'Francese' },
  { code: 'de', name: 'Tedesco' },
  { code: 'es', name: 'Spagnolo' },
  { code: 'it', name: 'Italiano' },
  { code: 'pt', name: 'Portoghese' },
  { code: 'nl', name: 'Olandese' },
  { code: 'sv', name: 'Svedese' },
  { code: 'no', name: 'Norvegese' },
  { code: 'da', name: 'Danese' },
  { code: 'fi', name: 'Finlandese' },
  { code: 'pl', name: 'Polacco' },
  { code: 'cs', name: 'Ceco' },
  { code: 'sk', name: 'Slovacco' },
  { code: 'hu', name: 'Ungherese' },
  { code: 'ro', name: 'Rumeno' },
  { code: 'bg', name: 'Bulgaro' },
  { code: 'el', name: 'Greco' },
  { code: 'hr', name: 'Croato' },
  { code: 'sr', name: 'Serbo' },
  { code: 'bs', name: 'Bosniaco' },
  { code: 'sl', name: 'Sloveno' },
  { code: 'mk', name: 'Macedone' },
  { code: 'sq', name: 'Albanese' },
  { code: 'lt', name: 'Lituano' },
  { code: 'lv', name: 'Lettone' },
  { code: 'et', name: 'Estone' },
  { code: 'mt', name: 'Malti' },
  { code: 'is', name: 'Islandese' },
  { code: 'ga', name: 'Irlandese (Gaeilge)' },
  { code: 'cy', name: 'Gallese' },
  { code: 'gd', name: 'Gaelico scozzese' },
  { code: 'ca', name: 'Catalano' },
  { code: 'eu', name: 'Basco' },
  { code: 'gl', name: 'Galiziano' },
  { code: 'lb', name: 'Lussemburghese' },
  { code: 'ru', name: 'Russo' },
  { code: 'uk', name: 'Ucraino' },
  { code: 'tr', name: 'Turco' },
  { code: 'hy', name: 'Armeno' },
  { code: 'ka', name: 'Georgiano' }
];

const form = reactive({
  firstName: '',
  lastName: '',
  email: '',
  nationality: '',
  country: '',
  preferredLanguage: '',
  alternativeLanguage: '',
  message: '',
  consentOptional: false,
  consentRequired: false
});

const errors = reactive({
  firstName: '',
  lastName: '',
  email: '',
  nationality: '',
  country: '',
  preferredLanguage: '',
  message: '',
  consentRequired: ''
});

const submittedData = ref(null);

function resetErrors() {
  Object.keys(errors).forEach(k => (errors[k] = ''));
}

function validateEmail(email) {
  // semplice regexp per email
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

function validate() {
  resetErrors();
  let ok = true;

  if (!form.firstName) {
    errors.firstName = 'Nome obbligatorio';
    ok = false;
  }
  if (!form.lastName) {
    errors.lastName = 'Cognome obbligatorio';
    ok = false;
  }
  if (!form.email) {
    errors.email = 'Email obbligatoria';
    ok = false;
  } else if (!validateEmail(form.email)) {
    errors.email = 'Email non valida';
    ok = false;
  }
  if (!form.nationality) {
    errors.nationality = 'Seleziona la nazionalità';
    ok = false;
  }
  if (!form.country) {
    errors.country = 'Seleziona il paese di residenza';
    ok = false;
  }
  if (!form.preferredLanguage) {
    errors.preferredLanguage = 'Seleziona la lingua preferita';
    ok = false;
  }
  if (!form.message || form.message.length < 10) {
    errors.message = 'Inserisci una descrizione di almeno 10 caratteri';
    ok = false;
  }
  if (!form.consentRequired) {
    errors.consentRequired = 'Il consenso obbligatorio è richiesto';
    ok = false;
  }

  return ok;
}

function handleSubmit() {
  if (!validate()) {
    return;
  }

  const payload = {
    firstName: form.firstName,
    lastName: form.lastName,
    email: form.email,
    nationality: form.nationality,
    country: form.country,
    preferredLanguage: form.preferredLanguage,
    alternativeLanguage: form.alternativeLanguage || null,
    message: form.message,
    consentOptional: !!form.consentOptional,
    consentRequired: !!form.consentRequired,
    submittedAt: new Date().toISOString()
  };

  // Stampa a console (apri la console del browser/dev server)
  console.log('European support request payload:', payload);

  // Mostra un riepilogo sotto il form per debug / verifica
  submittedData.value = JSON.stringify(payload, null, 2);

  // Non esegue invio reale: si potrebbe qui chiamare fetch/axios in caso servisse.
}
</script>

<style scoped>
.form {
  max-width: 700px;
  margin: 0 auto;
  font-family: Arial, Helvetica, sans-serif;
}
.row {
  margin-bottom: 12px;
  display: flex;
  flex-direction: column;
}
label { font-weight: 600; margin-bottom: 6px; }
input[type="text"],
input[type="email"],
select,
textarea {
  padding: 8px;
  font-size: 14px;
  border: 1px solid #bbb;
  border-radius: 4px;
}
button {
  padding: 10px 16px;
  background: #2b7cff;
  border: none;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}
.error { color: #b00020; font-size: 12px; margin-top: 4px; }
.consent { margin-top: 6px; }
.submitted { margin-top: 20px; background: #f6f8fb; padding: 12px; border-radius: 6px; }
</style>