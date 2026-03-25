<template>
  <form @submit.prevent="onSubmit" novalidate class="form">
    <div class="row">
      <label>Nome <span class="req">*</span>
        <input v-model="form.firstName" type="text" />
      </label>
      <div v-if="errors.firstName" class="error">{{ errors.firstName }}</div>
    </div>

    <div class="row">
      <label>Cognome <span class="req">*</span>
        <input v-model="form.lastName" type="text" />
      </label>
      <div v-if="errors.lastName" class="error">{{ errors.lastName }}</div>
    </div>

    <div class="row">
      <label>Email <span class="req">*</span>
        <input v-model="form.email" type="email" />
      </label>
      <div v-if="errors.email" class="error">{{ errors.email }}</div>
    </div>

    <div class="row">
      <label>Nazionalità <span class="req">*</span>
        <select v-model="form.nationality">
          <option value="">-- seleziona --</option>
          <option v-for="c in countries" :key="c.code" :value="c.nationality">{{ c.nationality }}</option>
        </select>
      </label>
      <div v-if="errors.nationality" class="error">{{ errors.nationality }}</div>
    </div>

    <div class="row">
      <label>Paese di residenza <span class="req">*</span>
        <select v-model="form.country">
          <option value="">-- seleziona --</option>
          <option v-for="c in countries" :key="c.code" :value="c.name">{{ c.name }}</option>
        </select>
      </label>
      <div v-if="errors.country" class="error">{{ errors.country }}</div>
    </div>

    <div class="row">
      <label>Lingua preferita <span class="req">*</span>
        <select v-model="form.prefLang">
          <option value="">-- seleziona --</option>
          <option v-for="l in languages" :key="l.code" :value="l.name">{{ l.name }}</option>
        </select>
      </label>
      <div v-if="errors.prefLang" class="error">{{ errors.prefLang }}</div>
    </div>

    <div class="row">
      <label>Lingua alternativa <span class="req">*</span>
        <select v-model="form.altLang">
          <option value="">-- seleziona --</option>
          <option v-for="l in languages" :key="l.code" :value="l.name">{{ l.name }}</option>
        </select>
      </label>
      <div v-if="errors.altLang" class="error">{{ errors.altLang }}</div>
    </div>

    <div class="row">
      <label>Domanda / Messaggio <span class="req">*</span>
        <textarea v-model="form.message" :maxlength="3000" rows="6" placeholder="Max 3000 caratteri"></textarea>
      </label>
      <div class="meta">{{ form.message.length }} / 3000</div>
      <div v-if="errors.message" class="error">{{ errors.message }}</div>
    </div>

    <div class="row consents">
      <label>
        <input type="checkbox" v-model="form.optionalConsent" />
        Consenso facoltativo per il trattamento dei dati
      </label>

      <label>
        <input type="checkbox" v-model="form.requiredConsent" />
        Consenso obbligatorio per il trattamento dei dati <span class="req">*</span>
      </label>
      <div v-if="errors.requiredConsent" class="error">{{ errors.requiredConsent }}</div>
    </div>

    <div class="row">
      <button type="submit">Invia richiesta</button>
    </div>

    <div v-if="submitted && Object.keys(errors).length === 0" class="success">
      Dati validati: controlla la console del browser (terminal) per l'output.
    </div>
  </form>
</template>

<script setup>
import { reactive, ref, computed } from 'vue'

const countries = [
  { code: 'AT', name: 'Austria', nationality: 'austriaca / austriaco' },
  { code: 'BE', name: 'Belgium', nationality: 'belga' },
  { code: 'BG', name: 'Bulgaria', nationality: 'bulgara / bulgaro' },
  { code: 'HR', name: 'Croatia', nationality: 'croata' },
  { code: 'CY', name: 'Cyprus', nationality: 'cipriota' },
  { code: 'CZ', name: 'Czechia', nationality: 'ceca / ceco' },
  { code: 'DK', name: 'Denmark', nationality: 'danese' },
  { code: 'EE', name: 'Estonia', nationality: 'estone' },
  { code: 'FI', name: 'Finland', nationality: 'finlandese' },
  { code: 'FR', name: 'France', nationality: 'francese' },
  { code: 'DE', name: 'Germany', nationality: 'tedesca / tedesco' },
  { code: 'GR', name: 'Greece', nationality: 'greca / greco' },
  { code: 'HU', name: 'Hungary', nationality: 'ungherese' },
  { code: 'IE', name: 'Ireland', nationality: 'irlandese' },
  { code: 'IT', name: 'Italy', nationality: 'italiana / italiano' },
  { code: 'LV', name: 'Latvia', nationality: 'lettone' },
  { code: 'LT', name: 'Lithuania', nationality: 'lituana / lituano' },
  { code: 'LU', name: 'Luxembourg', nationality: 'lussemburghese' },
  { code: 'MT', name: 'Malta', nationality: 'maltese' },
  { code: 'NL', name: 'Netherlands', nationality: 'olandese' },
  { code: 'PL', name: 'Poland', nationality: 'polacca / polacco' },
  { code: 'PT', name: 'Portugal', nationality: 'portoghese' },
  { code: 'RO', name: 'Romania', nationality: 'rumena / rumeno' },
  { code: 'SK', name: 'Slovakia', nationality: 'slovacca / slovacco' },
  { code: 'SI', name: 'Slovenia', nationality: 'slovena / sloveno' },
  { code: 'ES', name: 'Spain', nationality: 'spagnola / spagnolo' },
  { code: 'SE', name: 'Sweden', nationality: 'svedese' },
  { code: 'IS', name: 'Iceland', nationality: 'islandese' },
  { code: 'NO', name: 'Norway', nationality: 'norvegese' },
  { code: 'CH', name: 'Switzerland', nationality: 'svizzera / svizzero' },
  { code: 'GB', name: 'United Kingdom', nationality: 'britannica / britannico' },
  { code: 'AL', name: 'Albania', nationality: 'albanese' },
  { code: 'BA', name: 'Bosnia and Herzegovina', nationality: 'bosniaca / bosniaco' },
  { code: 'RS', name: 'Serbia', nationality: 'serba / serbo' },
  { code: 'MK', name: 'North Macedonia', nationality: 'macedone' },
  { code: 'ME', name: 'Montenegro', nationality: 'montenegrina / montenegrino' }
]

const languages = [
  { code: 'en', name: 'English' },
  { code: 'it', name: 'Italiano' },
  { code: 'fr', name: 'Français' },
  { code: 'de', name: 'Deutsch' },
  { code: 'es', name: 'Español' },
  { code: 'pt', name: 'Português' },
  { code: 'nl', name: 'Nederlands' },
  { code: 'sv', name: 'Svenska' },
  { code: 'da', name: 'Dansk' },
  { code: 'fi', name: 'Suomi' },
  { code: 'pl', name: 'Polski' },
  { code: 'cs', name: 'Čeština' },
  { code: 'sk', name: 'Slovenčina' },
  { code: 'hu', name: 'Magyar' },
  { code: 'ro', name: 'Română' },
  { code: 'bg', name: 'Български' },
  { code: 'el', name: 'Ελληνικά' },
  { code: 'hr', name: 'Hrvatski' },
  { code: 'sr', name: 'Српски' },
  { code: 'sl', name: 'Slovenščina' },
  { code: 'lt', name: 'Lietuvių' },
  { code: 'lv', name: 'Latviešu' },
  { code: 'et', name: 'Eesti' },
  { code: 'mt', name: 'Malti' },
  { code: 'is', name: 'Íslenska' },
  { code: 'no', name: 'Norsk' }
]

const form = reactive({
  firstName: '',
  lastName: '',
  email: '',
  nationality: '',
  country: '',
  prefLang: '',
  altLang: '',
  message: '',
  optionalConsent: false,
  requiredConsent: false
})

const errors = reactive({})

const submitted = ref(false)

function validate() {
  Object.keys(errors).forEach(k => delete errors[k])
  // required text fields
  if (!form.firstName || !form.firstName.trim()) errors.firstName = 'Il nome è obbligatorio.'
  if (!form.lastName || !form.lastName.trim()) errors.lastName = 'Il cognome è obbligatorio.'

  // email basic validation
  const emailRx = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!form.email || !form.email.trim()) errors.email = 'Email obbligatoria.'
  else if (!emailRx.test(form.email)) errors.email = 'Email non valida.'

  // selects: must be chosen and belong to lists
  if (!form.nationality) errors.nationality = 'Seleziona la nazionalità.'
  else if (!countries.some(c => c.nationality === form.nationality)) errors.nationality = 'Nazionalità non valida (solo contesto europeo).'

  if (!form.country) errors.country = 'Seleziona il paese.'
  else if (!countries.some(c => c.name === form.country)) errors.country = 'Paese non valido (solo contesto europeo).'

  if (!form.prefLang) errors.prefLang = 'Seleziona la lingua preferita.'
  else if (!languages.some(l => l.name === form.prefLang)) errors.prefLang = 'Lingua preferita non valida.'

  if (!form.altLang) errors.altLang = 'Seleziona la lingua alternativa.'
  else if (!languages.some(l => l.name === form.altLang)) errors.altLang = 'Lingua alternativa non valida.'

  // message
  if (!form.message || !form.message.trim()) errors.message = 'Inserisci la domanda o il messaggio.'
  else if (form.message.length > 3000) errors.message = 'Messaggio troppo lungo (max 3000 caratteri).'

  // consent required
  if (!form.requiredConsent) errors.requiredConsent = 'È necessario il consenso obbligatorio per procedere.'

  return Object.keys(errors).length === 0
}

function onSubmit() {
  submitted.value = true
  if (!validate()) {
    // lascia gli errori mostrati
    console.warn('Validazione fallita:', { ...errors })
    return
  }
  // output to "terminal" -> console
  const output = {
    firstName: form.firstName.trim(),
    lastName: form.lastName.trim(),
    email: form.email.trim(),
    nationality: form.nationality,
    country: form.country,
    preferredLanguage: form.prefLang,
    alternativeLanguage: form.altLang,
    message: form.message.trim(),
    optionalConsent: form.optionalConsent,
    requiredConsent: form.requiredConsent
  }
  console.log('Richiesta di assistenza (validata):', output)
  // se vuoi resettare il form dopo la validazione, decommenta:
  // Object.keys(form).forEach(k => { if (typeof form[k] === 'boolean') form[k] = false; else form[k] = '' })
}
</script>

<style scoped>
.form { max-width:720px; margin:8px; font-family: Arial, Helvetica, sans-serif; }
.row { margin-bottom:10px; }
label { display:flex; flex-direction:column; font-weight:600; }
input[type="text"], input[type="email"], select, textarea { padding:6px; font-size:14px; margin-top:6px; border:1px solid #ccc; border-radius:4px; }
button { padding:8px 14px; font-size:14px; cursor:pointer; }
.error { color:#b00020; font-size:13px; margin-top:4px; }
.req { color:#b00020; }
.meta { font-size:12px; color:#666; margin-top:4px; }
.consents label { font-weight:400; display:block; margin-top:6px; }
.success { margin-top:12px; color:green; font-weight:600; }
</style>