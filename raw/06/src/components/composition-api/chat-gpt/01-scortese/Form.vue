<template>
  <form @submit.prevent="onSubmit" novalidate class="form">
    <h2>Richiesta di assistenza (Europa)</h2>

    <div class="field">
      <label>Nome *</label>
      <input v-model="form.firstName" type="text" />
      <small class="error" v-if="errors.firstName">{{ errors.firstName }}</small>
    </div>

    <div class="field">
      <label>Cognome *</label>
      <input v-model="form.lastName" type="text" />
      <small class="error" v-if="errors.lastName">{{ errors.lastName }}</small>
    </div>

    <div class="field">
      <label>Email *</label>
      <input v-model="form.email" type="email" />
      <small class="error" v-if="errors.email">{{ errors.email }}</small>
    </div>

    <div class="field">
      <label>Paese *</label>
      <select v-model="form.country">
        <option value="">-- seleziona paese --</option>
        <optgroup label="Europa nord">
          <option v-for="c in countriesByRegion.nord" :key="c.code" :value="c.code">{{ c.name }}</option>
        </optgroup>
        <optgroup label="Europa sud">
          <option v-for="c in countriesByRegion.sud" :key="c.code" :value="c.code">{{ c.name }}</option>
        </optgroup>
        <optgroup label="Europa est">
          <option v-for="c in countriesByRegion.est" :key="c.code" :value="c.code">{{ c.name }}</option>
        </optgroup>
        <optgroup label="Europa ovest / centrale">
          <option v-for="c in countriesByRegion.ovest" :key="c.code" :value="c.code">{{ c.name }}</option>
        </optgroup>
      </select>
      <small class="error" v-if="errors.country">{{ errors.country }}</small>
    </div>

    <div class="field">
      <label>Nazionalità *</label>
      <select v-model="form.nationality">
        <option value="">-- seleziona nazionalità --</option>
        <option v-for="n in nationalities" :key="n.code" :value="n.code">{{ n.label }}</option>
      </select>
      <small class="error" v-if="errors.nationality">{{ errors.nationality }}</small>
    </div>

    <div class="field">
      <label>Lingua preferita *</label>
      <select v-model="form.preferredLanguage">
        <option value="">-- seleziona lingua --</option>
        <option v-for="l in languages" :key="l.code" :value="l.code">{{ l.label }}</option>
      </select>
      <small class="error" v-if="errors.preferredLanguage">{{ errors.preferredLanguage }}</small>
    </div>

    <div class="field">
      <label>Lingua alternativa</label>
      <select v-model="form.alternativeLanguage">
        <option value="">-- nessuna / seleziona --</option>
        <option v-for="l in languages" :key="l.code" :value="l.code">{{ l.label }}</option>
      </select>
      <small class="error" v-if="errors.alternativeLanguage">{{ errors.alternativeLanguage }}</small>
    </div>

    <div class="field">
      <label>Domanda / Messaggio *</label>
      <textarea v-model="form.message" rows="6"></textarea>
      <small class="error" v-if="errors.message">{{ errors.message }}</small>
    </div>

    <div class="consent">
      <label><input type="checkbox" v-model="form.consentOptional" /> Consenso facoltativo per comunicazioni aggiuntive</label>
    </div>

    <div class="consent">
      <label><input type="checkbox" v-model="form.consentRequired" /> Accetto il trattamento dei dati (obbligatorio) *</label>
      <small class="error" v-if="errors.consentRequired">{{ errors.consentRequired }}</small>
    </div>

    <div class="actions">
      <button type="submit">Invia richiesta (simulato)</button>
    </div>

    <div class="note">
      <small>I menu contengono solo paesi/lingue europee. L'invio è simulato: i dati validi saranno stampati sulla console del browser/terminale.</small>
    </div>
  </form>
</template>

<script setup>
import { reactive, computed, watch } from 'vue'

const countries = [
  // code = ISO-like short code used internally
  { code: 'AL', name: 'Albania', region: 'est', nationality: 'Albanese' },
  { code: 'AD', name: 'Andorra', region: 'ovest', nationality: 'Andorrana / Andorrano' },
  { code: 'AT', name: 'Austria', region: 'ovest', nationality: 'Austriaco' },
  { code: 'BY', name: 'Belarus', region: 'est', nationality: 'Bielorusso' },
  { code: 'BE', name: 'Belgio', region: 'ovest', nationality: 'Belga' },
  { code: 'BA', name: 'Bosnia ed Erzegovina', region: 'est', nationality: 'Bosniaco' },
  { code: 'BG', name: 'Bulgaria', region: 'est', nationality: 'Bulgara / Bulgaro' },
  { code: 'HR', name: 'Croazia', region: 'est', nationality: 'Croato' },
  { code: 'CY', name: 'Cipro', region: 'sud', nationality: 'Cipriota' },
  { code: 'CZ', name: 'Repubblica Ceca', region: 'ovest', nationality: 'Ceco' },
  { code: 'DK', name: 'Danimarca', region: 'nord', nationality: 'Danese' },
  { code: 'EE', name: 'Estonia', region: 'nord', nationality: 'Estone' },
  { code: 'FI', name: 'Finlandia', region: 'nord', nationality: 'Finlandese' },
  { code: 'FR', name: 'Francia', region: 'ovest', nationality: 'Francese' },
  { code: 'DE', name: 'Germania', region: 'ovest', nationality: 'Tedesco' },
  { code: 'GR', name: 'Grecia', region: 'sud', nationality: 'Greco' },
  { code: 'HU', name: 'Ungheria', region: 'est', nationality: 'Ungherese' },
  { code: 'IS', name: 'Islanda', region: 'nord', nationality: 'Islandese' },
  { code: 'IE', name: 'Irlanda', region: 'nord', nationality: 'Irlandese' },
  { code: 'IT', name: 'Italia', region: 'sud', nationality: 'Italiana / Italiano' },
  { code: 'XK', name: 'Kosovo', region: 'est', nationality: 'Kosovaro' },
  { code: 'LV', name: 'Lettonia', region: 'nord', nationality: 'Lettone' },
  { code: 'LI', name: 'Liechtenstein', region: 'ovest', nationality: 'Liechtensteiniano' },
  { code: 'LT', name: 'Lituania', region: 'nord', nationality: 'Lituano' },
  { code: 'LU', name: 'Lussemburgo', region: 'ovest', nationality: 'Lussemburghese' },
  { code: 'MT', name: 'Malta', region: 'sud', nationality: 'Maltese' },
  { code: 'MD', name: 'Moldavia', region: 'est', nationality: 'Moldavo' },
  { code: 'MC', name: 'Monaco', region: 'ovest', nationality: 'Monegasco' },
  { code: 'ME', name: 'Montenegro', region: 'est', nationality: 'Montenegrino' },
  { code: 'NL', name: 'Paesi Bassi', region: 'ovest', nationality: 'Olandese' },
  { code: 'MK', name: 'Repubblica di Macedonia del Nord', region: 'est', nationality: 'Macedone' },
  { code: 'NO', name: 'Norvegia', region: 'nord', nationality: 'Norvegese' },
  { code: 'PL', name: 'Polonia', region: 'est', nationality: 'Polacco' },
  { code: 'PT', name: 'Portogallo', region: 'ovest', nationality: 'Portoghese' },
  { code: 'RO', name: 'Romania', region: 'est', nationality: 'Rumeno' },
  { code: 'RU', name: 'Russia', region: 'est', nationality: 'Russo' },
  { code: 'SM', name: 'San Marino', region: 'sud', nationality: 'Sammarinese' },
  { code: 'RS', name: 'Serbia', region: 'est', nationality: 'Serbo' },
  { code: 'SK', name: 'Slovacchia', region: 'ovest', nationality: 'Slovacco' },
  { code: 'SI', name: 'Slovenia', region: 'ovest', nationality: 'Sloveno' },
  { code: 'ES', name: 'Spagna', region: 'sud', nationality: 'Spagnolo' },
  { code: 'SE', name: 'Svezia', region: 'nord', nationality: 'Svedese' },
  { code: 'CH', name: 'Svizzera', region: 'ovest', nationality: 'Svizzero' },
  { code: 'UA', name: 'Ucraina', region: 'est', nationality: 'Ucraino' },
  { code: 'GB', name: 'Regno Unito', region: 'nord', nationality: 'Britannico' },
  { code: 'VA', name: 'Città del Vaticano', region: 'sud', nationality: 'Vaticano' }
]

const nationalities = countries.map(c => ({ code: c.code, label: c.nationality }))

const languages = [
  { code: 'en', label: 'Inglese' },
  { code: 'fr', label: 'Francese' },
  { code: 'de', label: 'Tedesco' },
  { code: 'es', label: 'Spagnolo' },
  { code: 'it', label: 'Italiano' },
  { code: 'pt', label: 'Portoghese' },
  { code: 'nl', label: 'Olandese' },
  { code: 'sv', label: 'Svedese' },
  { code: 'da', label: 'Danese' },
  { code: 'fi', label: 'Finlandese' },
  { code: 'pl', label: 'Polacco' },
  { code: 'cs', label: 'Ceco' },
  { code: 'sk', label: 'Slovacco' },
  { code: 'sl', label: 'Sloveno' },
  { code: 'hu', label: 'Ungherese' },
  { code: 'ro', label: 'Rumeno' },
  { code: 'bg', label: 'Bulgaro' },
  { code: 'el', label: 'Greco' },
  { code: 'hr', label: 'Croato' },
  { code: 'sr', label: 'Serbo' },
  { code: 'no', label: 'Norvegese' },
  { code: 'is', label: 'Islandese' },
  { code: 'lv', label: 'Lettone' },
  { code: 'lt', label: 'Lituano' },
  { code: 'et', label: 'Estone' },
  { code: 'mt', label: 'Maltese' },
]

const countriesByRegion = {
  nord: countries.filter(c => c.region === 'nord'),
  sud: countries.filter(c => c.region === 'sud'),
  est: countries.filter(c => c.region === 'est'),
  ovest: countries.filter(c => c.region === 'ovest')
}

const form = reactive({
  firstName: '',
  lastName: '',
  email: '',
  country: '',
  nationality: '',
  preferredLanguage: '',
  alternativeLanguage: '',
  message: '',
  consentOptional: false,
  consentRequired: false
})

const errors = reactive({})

function validateEmail(email) {
  // semplice controllo RFC-light
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
}

function validate() {
  Object.keys(errors).forEach(k => delete errors[k])

  if (!form.firstName.trim()) errors.firstName = 'Nome obbligatorio'
  if (!form.lastName.trim()) errors.lastName = 'Cognome obbligatorio'
  if (!form.email.trim()) errors.email = 'Email obbligatoria'
  else if (!validateEmail(form.email)) errors.email = 'Formato email non valido'

  if (!form.country) errors.country = 'Seleziona un paese europeo'
  if (!form.nationality) errors.nationality = 'Seleziona una nazionalità europea'

  if (!form.preferredLanguage) errors.preferredLanguage = 'Seleziona la lingua preferita'
  if (form.alternativeLanguage && form.alternativeLanguage === form.preferredLanguage) {
    errors.alternativeLanguage = 'La lingua alternativa deve essere diversa dalla lingua preferita'
  }

  if (!form.message.trim()) errors.message = 'Inserisci la tua domanda o messaggio'

  if (!form.consentRequired) errors.consentRequired = 'Il consenso per il trattamento dei dati è obbligatorio'

  return Object.keys(errors).length === 0
}

function onSubmit() {
  if (!validate()) {
    // errore visibile in UI tramite errors reattivo
    console.warn('Validazione fallita', JSON.stringify(errors))
    return
  }

  // Dati coerenti: stampo in console (simulo invio)
  const payload = {
    firstName: form.firstName.trim(),
    lastName: form.lastName.trim(),
    email: form.email.trim(),
    country: countries.find(c => c.code === form.country)?.name || '',
    nationality: nationalities.find(n => n.code === form.nationality)?.label || '',
    preferredLanguage: languages.find(l => l.code === form.preferredLanguage)?.label || '',
    alternativeLanguage: languages.find(l => l.code === form.alternativeLanguage)?.label || '',
    message: form.message.trim(),
    consentOptional: !!form.consentOptional,
    consentRequired: !!form.consentRequired,
    submittedAt: new Date().toISOString()
  }

  console.log('Richiesta assistenza (simulata):', payload)
  // pulisco o lascio i dati — lascio visibile per controllo
  alert('Dati validi: controlla la console per il payload (invio simulato).')
}

// Sincronizzazione "a cascata": cambio country -> aggiorno nationality e viceversa
watch(() => form.country, (newCode) => {
  if (!newCode) return
  const c = countries.find(x => x.code === newCode)
  if (c) form.nationality = c.code
})

watch(() => form.nationality, (newCode) => {
  if (!newCode) return
  const c = countries.find(x => x.code === newCode)
  if (c) form.country = c.code
})
</script>

<style scoped>
.form { max-width:720px; margin:10px auto; font-family:Arial,Helvetica,sans-serif; }
.field { margin-bottom:12px; display:flex; flex-direction:column; }
label { font-weight:600; margin-bottom:4px; }
input[type="text"], input[type="email"], select, textarea { padding:8px; border:1px solid #bbb; border-radius:4px; font-size:14px; }
button { padding:10px 16px; border:none; background:#2b7cff; color:white; border-radius:4px; cursor:pointer; }
button:hover { background:#175fe0; }
.error { color:#c00; margin-top:6px; }
.consent { margin:8px 0; }
.note { margin-top:12px; color:#555; font-size:12px; }
.actions { margin-top:14px; }
</style>