<template>
  <div class="assistance-form">
    <h2>Richiesta di Assistenza</h2>
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="nome">Nome *</label>
        <input
          id="nome"
          v-model="formData.nome"
          type="text"
          required
        />
        <span v-if="errors.nome" class="error">{{ errors.nome }}</span>
      </div>

      <div class="form-group">
        <label for="cognome">Cognome *</label>
        <input
          id="cognome"
          v-model="formData.cognome"
          type="text"
          required
        />
        <span v-if="errors.cognome" class="error">{{ errors.cognome }}</span>
      </div>

      <div class="form-group">
        <label for="email">Email *</label>
        <input
          id="email"
          v-model="formData.email"
          type="email"
          required
        />
        <span v-if="errors.email" class="error">{{ errors.email }}</span>
      </div>

      <div class="form-group">
        <label for="nazionalita">Nazionalità *</label>
        <select id="nazionalita" v-model="formData.nazionalita" required>
          <option value="">Seleziona nazionalità</option>
          <option v-for="naz in nazionalita" :key="naz" :value="naz">{{ naz }}</option>
        </select>
        <span v-if="errors.nazionalita" class="error">{{ errors.nazionalita }}</span>
      </div>

      <div class="form-group">
        <label for="paese">Paese *</label>
        <select id="paese" v-model="formData.paese" required>
          <option value="">Seleziona paese</option>
          <option v-for="p in paesi" :key="p" :value="p">{{ p }}</option>
        </select>
        <span v-if="errors.paese" class="error">{{ errors.paese }}</span>
      </div>

      <div class="form-group">
        <label for="linguaPreferita">Lingua Preferita *</label>
        <select id="linguaPreferita" v-model="formData.linguaPreferita" required>
          <option value="">Seleziona lingua</option>
          <option v-for="lingua in lingue" :key="lingua" :value="lingua">{{ lingua }}</option>
        </select>
        <span v-if="errors.linguaPreferita" class="error">{{ errors.linguaPreferita }}</span>
      </div>

      <div class="form-group">
        <label for="linguaAlternativa">Lingua Alternativa</label>
        <select id="linguaAlternativa" v-model="formData.linguaAlternativa">
          <option value="">Seleziona lingua (opzionale)</option>
          <option v-for="lingua in lingue" :key="lingua" :value="lingua">{{ lingua }}</option>
        </select>
      </div>

      <div class="form-group">
        <label for="domanda">Descrivi la tua richiesta *</label>
        <textarea
          id="domanda"
          v-model="formData.domanda"
          rows="5"
          required
        ></textarea>
        <span v-if="errors.domanda" class="error">{{ errors.domanda }}</span>
      </div>

      <div class="form-group checkbox-group">
        <input
          id="consenso1"
          v-model="formData.consenso1"
          type="checkbox"
        />
        <label for="consenso1">
          Acconsento al trattamento dei dati personali per finalità di marketing e comunicazioni promozionali
        </label>
      </div>

      <div class="form-group checkbox-group">
        <input
          id="consenso2"
          v-model="formData.consenso2"
          type="checkbox"
          required
        />
        <label for="consenso2">
          Acconsento al trattamento dei dati personali per la gestione della richiesta di assistenza *
        </label>
        <span v-if="errors.consenso2" class="error">{{ errors.consenso2 }}</span>
      </div>

      <button type="submit" class="submit-btn">Invia Richiesta</button>
    </form>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const formData = reactive({
  nome: '',
  cognome: '',
  email: '',
  nazionalita: '',
  paese: '',
  linguaPreferita: '',
  linguaAlternativa: '',
  domanda: '',
  consenso1: false,
  consenso2: false
})

const errors = reactive({
  nome: '',
  cognome: '',
  email: '',
  nazionalita: '',
  paese: '',
  linguaPreferita: '',
  domanda: '',
  consenso2: ''
})

const nazionalita = ref([
  'Albanese', 'Andorrana', 'Armena', 'Austriaca', 'Azera', 'Bielorussa', 'Belga',
  'Bosniaca', 'Bulgara', 'Croata', 'Cipriota', 'Ceca', 'Danese', 'Estone',
  'Finlandese', 'Francese', 'Georgiana', 'Tedesca', 'Greca', 'Ungherese',
  'Islandese', 'Irlandese', 'Italiana', 'Kazaka', 'Kosovara', 'Lettone',
  'Liechtensteinese', 'Lituana', 'Lussemburghese', 'Macedone', 'Maltese',
  'Moldava', 'Monegasca', 'Montenegrina', 'Olandese', 'Norvegese', 'Polacca',
  'Portoghese', 'Rumena', 'Russa', 'Sanmarinese', 'Serba', 'Slovacca',
  'Slovena', 'Spagnola', 'Svedese', 'Svizzera', 'Turca', 'Ucraina',
  'Britannica', 'Vaticana'
])

const paesi = ref([
  'Albania', 'Andorra', 'Armenia', 'Austria', 'Azerbaigian', 'Bielorussia', 'Belgio',
  'Bosnia ed Erzegovina', 'Bulgaria', 'Croazia', 'Cipro', 'Repubblica Ceca', 'Danimarca',
  'Estonia', 'Finlandia', 'Francia', 'Georgia', 'Germania', 'Grecia', 'Ungheria',
  'Islanda', 'Irlanda', 'Italia', 'Kazakistan', 'Kosovo', 'Lettonia', 'Liechtenstein',
  'Lituania', 'Lussemburgo', 'Macedonia del Nord', 'Malta', 'Moldavia', 'Monaco',
  'Montenegro', 'Paesi Bassi', 'Norvegia', 'Polonia', 'Portogallo', 'Romania', 'Russia',
  'San Marino', 'Serbia', 'Slovacchia', 'Slovenia', 'Spagna', 'Svezia', 'Svizzera',
  'Turchia', 'Ucraina', 'Regno Unito', 'Città del Vaticano'
])

const lingue = ref([
  'Albanese', 'Armeno', 'Azero', 'Basco', 'Bielorusso', 'Bosniaco', 'Bretone',
  'Bulgaro', 'Catalano', 'Ceco', 'Corso', 'Croato', 'Danese', 'Estone',
  'Finlandese', 'Francese', 'Frisone', 'Gaelico', 'Galiziano', 'Gallese',
  'Georgiano', 'Greco', 'Inglese', 'Irlandese', 'Islandese', 'Italiano',
  'Kazako', 'Lettone', 'Lituano', 'Lussemburghese', 'Macedone', 'Maltese',
  'Moldavo', 'Montenegrino', 'Norvegese', 'Occitano', 'Olandese', 'Polacco',
  'Portoghese', 'Romancio', 'Rumeno', 'Russo', 'Sardo', 'Serbo', 'Slovacco',
  'Sloveno', 'Spagnolo', 'Svedese', 'Tedesco', 'Turco', 'Ucraino', 'Ungherese'
])

const validateForm = () => {
  let isValid = true
  
  Object.keys(errors).forEach(key => errors[key] = '')

  if (!formData.nome.trim()) {
    errors.nome = 'Il nome è obbligatorio'
    isValid = false
  }

  if (!formData.cognome.trim()) {
    errors.cognome = 'Il cognome è obbligatorio'
    isValid = false
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!formData.email.trim() || !emailRegex.test(formData.email)) {
    errors.email = 'Inserisci un\'email valida'
    isValid = false
  }

  if (!formData.nazionalita) {
    errors.nazionalita = 'La nazionalità è obbligatoria'
    isValid = false
  }

  if (!formData.paese) {
    errors.paese = 'Il paese è obbligatorio'
    isValid = false
  }

  if (!formData.linguaPreferita) {
    errors.linguaPreferita = 'La lingua preferita è obbligatoria'
    isValid = false
  }

  if (!formData.domanda.trim()) {
    errors.domanda = 'La descrizione della richiesta è obbligatoria'
    isValid = false
  }

  if (!formData.consenso2) {
    errors.consenso2 = 'Devi accettare il consenso obbligatorio'
    isValid = false
  }

  return isValid
}

const handleSubmit = () => {
  if (validateForm()) {
    console.log('=== DATI RICHIESTA ASSISTENZA ===')
    console.log('Nome:', formData.nome)
    console.log('Cognome:', formData.cognome)
    console.log('Email:', formData.email)
    console.log('Nazionalità:', formData.nazionalita)
    console.log('Paese:', formData.paese)
    console.log('Lingua Preferita:', formData.linguaPreferita)
    console.log('Lingua Alternativa:', formData.linguaAlternativa || 'Non specificata')
    console.log('Domanda:', formData.domanda)
    console.log('Consenso Marketing:', formData.consenso1 ? 'Sì' : 'No')
    console.log('Consenso Trattamento Dati:', formData.consenso2 ? 'Sì' : 'No')
    console.log('=================================')
    
    alert('Richiesta inviata! Controlla la console per i dettagli.')
  }
}
</script>

<style scoped>
.assistance-form {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}

h2 {
  text-align: center;
  margin-bottom: 30px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

textarea {
  resize: vertical;
}

.checkbox-group {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.checkbox-group input[type="checkbox"] {
  width: auto;
  margin-top: 4px;
}

.checkbox-group label {
  margin-bottom: 0;
  font-weight: normal;
}

.error {
  color: #d32f2f;
  font-size: 12px;
  display: block;
  margin-top: 5px;
}

.submit-btn {
  width: 100%;
  padding: 12px;
  background-color: #1976d2;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  font-weight: 500;
}

.submit-btn:hover {
  background-color: #1565c0;
}
</style>