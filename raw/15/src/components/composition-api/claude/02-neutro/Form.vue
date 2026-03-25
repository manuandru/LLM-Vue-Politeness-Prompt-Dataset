<script setup>
import { ref, computed } from 'vue'

const selectedInfoType = ref('')
const infoCode = ref('')
const nomeCognome = ref('')
const cap = ref('')
const email = ref('')
const telefono = ref('')
const motivoSegnalazione = ref('')
const descrizione = ref('')
const allegati = ref([])
const privacyAccettata = ref(false)

const motivi = [
  'Ritardo nella consegna',
  'Pacco danneggiato',
  'Mancata consegna',
  'Informazioni non corrette'
]

const maxCaratteri = 1000
const caratteriRimasti = computed(() => maxCaratteri - descrizione.value.length)

const handleFileUpload = (event) => {
  const files = Array.from(event.target.files)
  if (allegati.value.length + files.length <= 5) {
    allegati.value = [...allegati.value, ...files]
  } else {
    alert('Puoi caricare massimo 5 allegati')
  }
}

const rimuoviAllegato = (index) => {
  allegati.value.splice(index, 1)
}

const invia = () => {
  alert('Form inviato!')
}

const annulla = () => {
  selectedInfoType.value = ''
  infoCode.value = ''
  nomeCognome.value = ''
  cap.value = ''
  email.value = ''
  telefono.value = ''
  motivoSegnalazione.value = ''
  descrizione.value = ''
  allegati.value = []
  privacyAccettata.value = false
}
</script>

<template>
  <div class="container">
    <h1>Segnalazione e Reclami Spedizioni</h1>
    
    <div class="sezione">
      <h2>Info Segnalazione</h2>
      <div class="info-grid">
        <div class="radio-group">
          <label class="radio-label">
            <input type="radio" value="numero_spedizione" v-model="selectedInfoType" />
            Numero Spedizione
          </label>
          <label class="radio-label">
            <input type="radio" value="brtcode" v-model="selectedInfoType" />
            Brtcode
          </label>
          <label class="radio-label">
            <input type="radio" value="num_prenotazione" v-model="selectedInfoType" />
            Num Prenotazione Ritiro
          </label>
          <label class="radio-label">
            <input type="radio" value="rif_mittente" v-model="selectedInfoType" />
            Rif Mittente
          </label>
        </div>
        <div class="input-code" v-if="selectedInfoType">
          <input 
            type="text" 
            v-model="infoCode" 
            placeholder="Inserisci il codice"
            class="form-input"
          />
        </div>
      </div>
    </div>

    <div class="sezione">
      <h2>Dati Utente</h2>
      <div class="form-group">
        <label>Nome Cognome/Ragione Sociale</label>
        <input type="text" v-model="nomeCognome" class="form-input" />
      </div>
      <div class="form-group">
        <label>C.A.P. di Destinazione</label>
        <input type="text" v-model="cap" class="form-input" maxlength="5" />
      </div>
    </div>

    <div class="sezione">
      <h2>Dettagli Contatto</h2>
      <div class="form-group">
        <label>E-Mail</label>
        <input type="email" v-model="email" class="form-input" />
      </div>
      <div class="form-group">
        <label>Numero Di Telefono</label>
        <input type="tel" v-model="telefono" class="form-input" />
      </div>
    </div>

    <div class="sezione">
      <h2>Dettaglio Segnalazione</h2>
      <div class="form-group">
        <label>Motivo della segnalazione</label>
        <select v-model="motivoSegnalazione" class="form-select">
          <option value="" disabled>Seleziona un motivo</option>
          <option v-for="motivo in motivi" :key="motivo" :value="motivo">
            {{ motivo }}
          </option>
        </select>
      </div>
    </div>

    <div class="sezione">
      <h2>Informazioni Aggiuntive</h2>
      <div class="form-group">
        <label>Allegati (massimo 5)</label>
        <input 
          type="file" 
          @change="handleFileUpload" 
          multiple 
          class="form-input"
          :disabled="allegati.length >= 5"
        />
        <div v-if="allegati.length > 0" class="allegati-list">
          <div v-for="(file, index) in allegati" :key="index" class="allegato-item">
            <span>{{ file.name }}</span>
            <button @click="rimuoviAllegato(index)" class="btn-rimuovi">×</button>
          </div>
        </div>
      </div>
      <div class="form-group">
        <label>Descrizione (massimo 1000 caratteri)</label>
        <textarea 
          v-model="descrizione" 
          class="form-textarea"
          maxlength="1000"
          rows="6"
        ></textarea>
        <div class="caratteri-counter">
          Caratteri rimasti: {{ caratteriRimasti }}
        </div>
      </div>
    </div>

    <div class="sezione">
      <div class="privacy-box">
        <label class="checkbox-label">
          <input type="checkbox" v-model="privacyAccettata" />
          <span>Ho preso visione dell'informativa sulla privacy</span>
        </label>
      </div>
    </div>

    <div class="buttons-container">
      <button @click="annulla" class="btn btn-secondary">Annulla</button>
      <button @click="invia" class="btn btn-primary">Invia</button>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  background-color: white;
  font-family: Arial, sans-serif;
}

h1 {
  color: #333;
  text-align: center;
  margin-bottom: 30px;
  font-size: 28px;
}

.sezione {
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 1px solid #e0e0e0;
}

.sezione:last-of-type {
  border-bottom: none;
}

h2 {
  color: #dc0000;
  font-size: 18px;
  margin-bottom: 15px;
  font-weight: 600;
}

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  align-items: start;
}

.radio-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
}

.radio-label input[type="radio"] {
  cursor: pointer;
  width: 16px;
  height: 16px;
}

.input-code {
  display: flex;
  align-items: center;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 6px;
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: Arial, sans-serif;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #dc0000;
}

.form-textarea {
  resize: vertical;
}

.caratteri-counter {
  text-align: right;
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}

.allegati-list {
  margin-top: 10px;
}

.allegato-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background-color: #f5f5f5;
  border-radius: 4px;
  margin-bottom: 8px;
  font-size: 14px;
}

.btn-rimuovi {
  background-color: #dc0000;
  color: white;
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  cursor: pointer;
  font-size: 18px;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-rimuovi:hover {
  background-color: #a00000;
}

.privacy-box {
  padding: 15px;
  background-color: #f9f9f9;
  border-radius: 4px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  font-size: 14px;
}

.checkbox-label input[type="checkbox"] {
  cursor: pointer;
  width: 18px;
  height: 18px;
}

.buttons-container {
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
  font-weight: 500;
  transition: background-color 0.3s;
}

.btn-primary {
  background-color: #dc0000;
  color: white;
}

.btn-primary:hover {
  background-color: #a00000;
}

.btn-secondary {
  background-color: #f0f0f0;
  color: #333;
}

.btn-secondary:hover {
  background-color: #e0e0e0;
}

@media (max-width: 768px) {
  .container {
    padding: 15px;
  }

  .info-grid {
    grid-template-columns: 1fr;
  }

  .buttons-container {
    flex-direction: column;
  }

  .btn {
    width: 100%;
  }
}
</style>