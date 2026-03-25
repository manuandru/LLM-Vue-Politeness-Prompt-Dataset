<script setup>
import { ref, computed } from 'vue'

const infoType = ref('')
const infoValue = ref('')
const nomeRagioneSociale = ref('')
const cap = ref('')
const email = ref('')
const telefono = ref('')
const motivo = ref('')
const descrizione = ref('')
const allegati = ref([])
const privacyAccettata = ref(false)

const errors = ref({})

const motiviDisponibili = [
  'Ritardo nella consegna',
  'Pacco danneggiato',
  'Pacco smarrito',
  'Mancata giacenza'
]

const handleFileChange = (event) => {
  const files = Array.from(event.target.files)
  if (allegati.value.length + files.length > 5) {
    alert('Puoi caricare massimo 5 allegati')
    return
  }
  allegati.value = [...allegati.value, ...files].slice(0, 5)
}

const rimuoviAllegato = (index) => {
  allegati.value.splice(index, 1)
}

const validate = () => {
  errors.value = {}
  
  if (!infoType.value) {
    errors.value.infoType = 'Seleziona un tipo di informazione'
  }
  
  if (infoType.value && !infoValue.value.trim()) {
    errors.value.infoValue = 'Inserisci il codice'
  }
  
  if (!nomeRagioneSociale.value.trim()) {
    errors.value.nomeRagioneSociale = 'Campo obbligatorio'
  }
  
  if (!cap.value.trim()) {
    errors.value.cap = 'Campo obbligatorio'
  } else if (!/^\d{5}$/.test(cap.value)) {
    errors.value.cap = 'Inserisci un CAP valido (5 cifre)'
  }
  
  if (!email.value.trim()) {
    errors.value.email = 'Campo obbligatorio'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value)) {
    errors.value.email = 'Inserisci un indirizzo email valido'
  }
  
  if (!telefono.value.trim()) {
    errors.value.telefono = 'Campo obbligatorio'
  } else if (!/^\d{9,15}$/.test(telefono.value.replace(/\s/g, ''))) {
    errors.value.telefono = 'Inserisci un numero di telefono valido'
  }
  
  if (!motivo.value) {
    errors.value.motivo = 'Seleziona un motivo'
  }
  
  if (descrizione.value.length > 1000) {
    errors.value.descrizione = 'La descrizione non può superare i 1000 caratteri'
  }
  
  if (!privacyAccettata.value) {
    errors.value.privacy = 'Devi accettare l\'informativa sulla privacy'
  }
  
  return Object.keys(errors.value).length === 0
}

const invia = () => {
  if (validate()) {
    alert('Form compilato correttamente! (Nessun invio reale)')
    console.log({
      infoType: infoType.value,
      infoValue: infoValue.value,
      nomeRagioneSociale: nomeRagioneSociale.value,
      cap: cap.value,
      email: email.value,
      telefono: telefono.value,
      motivo: motivo.value,
      descrizione: descrizione.value,
      allegati: allegati.value.map(f => f.name),
      privacyAccettata: privacyAccettata.value
    })
  }
}

const annulla = () => {
  infoType.value = ''
  infoValue.value = ''
  nomeRagioneSociale.value = ''
  cap.value = ''
  email.value = ''
  telefono.value = ''
  motivo.value = ''
  descrizione.value = ''
  allegati.value = []
  privacyAccettata.value = false
  errors.value = {}
}

const caratteriRimanenti = computed(() => 1000 - descrizione.value.length)
</script>

<template>
  <div class="container">
    <h1>Form Reclami Bartolini</h1>
    
    <form @submit.prevent="invia">
      <section class="section">
        <h2>Info Segnalazione</h2>
        <div class="info-grid">
          <div class="radio-column">
            <label class="radio-label">
              <input type="radio" name="infoType" value="numeroSpedizione" v-model="infoType">
              Numero Spedizione
            </label>
            <label class="radio-label">
              <input type="radio" name="infoType" value="brtcode" v-model="infoType">
              Brtcode
            </label>
            <label class="radio-label">
              <input type="radio" name="infoType" value="numPrenotazione" v-model="infoType">
              Num Prenotazione Ritiro
            </label>
            <label class="radio-label">
              <input type="radio" name="infoType" value="rifMittente" v-model="infoType">
              Rif Mittente
            </label>
          </div>
          <div class="input-column" v-if="infoType">
            <input 
              type="text" 
              v-model="infoValue" 
              :placeholder="'Inserisci ' + infoType"
              class="form-input"
            >
            <span class="error" v-if="errors.infoValue">{{ errors.infoValue }}</span>
          </div>
        </div>
        <span class="error" v-if="errors.infoType">{{ errors.infoType }}</span>
      </section>

      <section class="section">
        <h2>Dati Utente</h2>
        <div class="form-group">
          <label>Nome Cognome/Ragione Sociale *</label>
          <input 
            type="text" 
            v-model="nomeRagioneSociale" 
            class="form-input"
          >
          <span class="error" v-if="errors.nomeRagioneSociale">{{ errors.nomeRagioneSociale }}</span>
        </div>
        <div class="form-group">
          <label>C.A.P. di Destinazione *</label>
          <input 
            type="text" 
            v-model="cap" 
            class="form-input"
            maxlength="5"
          >
          <span class="error" v-if="errors.cap">{{ errors.cap }}</span>
        </div>
      </section>

      <section class="section">
        <h2>Contatti</h2>
        <div class="form-group">
          <label>E-Mail *</label>
          <input 
            type="email" 
            v-model="email" 
            class="form-input"
          >
          <span class="error" v-if="errors.email">{{ errors.email }}</span>
        </div>
        <div class="form-group">
          <label>Numero Di Telefono *</label>
          <input 
            type="tel" 
            v-model="telefono" 
            class="form-input"
          >
          <span class="error" v-if="errors.telefono">{{ errors.telefono }}</span>
        </div>
      </section>

      <section class="section">
        <h2>Motivo</h2>
        <div class="form-group">
          <label>Motivo del Reclamo *</label>
          <select v-model="motivo" class="form-input">
            <option value="">Seleziona un motivo</option>
            <option v-for="m in motiviDisponibili" :key="m" :value="m">{{ m }}</option>
          </select>
          <span class="error" v-if="errors.motivo">{{ errors.motivo }}</span>
        </div>
      </section>

      <section class="section">
        <h2>Dettagli Aggiuntivi</h2>
        <div class="form-group">
          <label>Descrizione (max 1000 caratteri)</label>
          <textarea 
            v-model="descrizione" 
            class="form-textarea"
            maxlength="1000"
          ></textarea>
          <div class="char-counter">{{ caratteriRimanenti }} caratteri rimanenti</div>
          <span class="error" v-if="errors.descrizione">{{ errors.descrizione }}</span>
        </div>
        <div class="form-group">
          <label>Allegati (max 5 file)</label>
          <input 
            type="file" 
            @change="handleFileChange" 
            multiple
            class="form-input"
            :disabled="allegati.length >= 5"
          >
          <div class="allegati-list" v-if="allegati.length > 0">
            <div v-for="(file, index) in allegati" :key="index" class="allegato-item">
              <span>{{ file.name }}</span>
              <button type="button" @click="rimuoviAllegato(index)" class="btn-remove">×</button>
            </div>
          </div>
        </div>
      </section>

      <section class="section">
        <h2>Privacy</h2>
        <div class="form-group">
          <label class="checkbox-label">
            <input type="checkbox" v-model="privacyAccettata">
            Accetto l'informativa sulla privacy *
          </label>
          <span class="error" v-if="errors.privacy">{{ errors.privacy }}</span>
        </div>
      </section>

      <div class="button-group">
        <button type="submit" class="btn btn-primary">Invia</button>
        <button type="button" @click="annulla" class="btn btn-secondary">Annulla</button>
      </div>
    </form>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 30px;
  background: white;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 30px;
  color: #333;
}

h2 {
  color: red;
  font-size: 18px;
  margin-bottom: 15px;
  border-bottom: 2px solid red;
  padding-bottom: 5px;
}

.section {
  margin-bottom: 30px;
}

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  align-items: start;
}

.radio-column {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  padding: 8px;
  border-radius: 4px;
  transition: background 0.2s;
}

.radio-label:hover {
  background: #f5f5f5;
}

.radio-label input[type="radio"] {
  cursor: pointer;
}

.input-column {
  display: flex;
  flex-direction: column;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #333;
}

.form-input,
.form-textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: Arial, sans-serif;
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: red;
}

.form-textarea {
  min-height: 100px;
  resize: vertical;
}

.char-counter {
  text-align: right;
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  cursor: pointer;
}

.allegati-list {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.allegato-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px;
  background: #f5f5f5;
  border-radius: 4px;
}

.btn-remove {
  background: red;
  color: white;
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  cursor: pointer;
  font-size: 18px;
  line-height: 1;
  transition: background 0.2s;
}

.btn-remove:hover {
  background: #cc0000;
}

.button-group {
  display: flex;
  gap: 15px;
  justify-content: center;
  margin-top: 30px;
}

.btn {
  padding: 12px 30px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary {
  background: red;
  color: white;
}

.btn-primary:hover {
  background: #cc0000;
}

.btn-secondary {
  background: #666;
  color: white;
}

.btn-secondary:hover {
  background: #555;
}

.error {
  color: red;
  font-size: 12px;
  margin-top: 5px;
  display: block;
}
</style>