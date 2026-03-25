<script setup>
import { ref, computed } from 'vue'

// Info Segnalazione
const tipoInfo = ref('')
const codiceInfo = ref('')

// Dati utente
const nomeRagioneSociale = ref('')
const capDestinazione = ref('')

// Contatti
const email = ref('')
const telefono = ref('')

// Motivo
const motivo = ref('')
const motiviDisponibili = [
  'Ritardo nella consegna',
  'Pacco danneggiato',
  'Mancata consegna',
  'Documentazione errata'
]

// Extra
const allegati = ref([])
const descrizione = ref('')

// Privacy
const privacyAccettata = ref(false)

// Validazione
const errori = ref({})

const validaForm = () => {
  errori.value = {}
  
  if (!tipoInfo.value) {
    errori.value.tipoInfo = 'Seleziona un tipo di informazione'
  }
  
  if (!codiceInfo.value.trim()) {
    errori.value.codiceInfo = 'Inserisci il codice'
  }
  
  if (!nomeRagioneSociale.value.trim()) {
    errori.value.nomeRagioneSociale = 'Campo obbligatorio'
  }
  
  if (!capDestinazione.value.trim()) {
    errori.value.capDestinazione = 'Campo obbligatorio'
  } else if (!/^\d{5}$/.test(capDestinazione.value)) {
    errori.value.capDestinazione = 'CAP non valido (5 cifre)'
  }
  
  if (!email.value.trim()) {
    errori.value.email = 'Campo obbligatorio'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value)) {
    errori.value.email = 'Email non valida'
  }
  
  if (!telefono.value.trim()) {
    errori.value.telefono = 'Campo obbligatorio'
  } else if (!/^\d{9,15}$/.test(telefono.value.replace(/\s/g, ''))) {
    errori.value.telefono = 'Numero non valido'
  }
  
  if (!motivo.value) {
    errori.value.motivo = 'Seleziona un motivo'
  }
  
  if (descrizione.value.length > 1000) {
    errori.value.descrizione = 'Massimo 1000 caratteri'
  }
  
  if (!privacyAccettata.value) {
    errori.value.privacy = 'Devi accettare l\'informativa sulla privacy'
  }
  
  return Object.keys(errori.value).length === 0
}

const handleFileChange = (event) => {
  const files = Array.from(event.target.files)
  if (allegati.value.length + files.length > 5) {
    alert('Puoi allegare massimo 5 file')
    return
  }
  allegati.value = [...allegati.value, ...files].slice(0, 5)
}

const rimuoviAllegato = (index) => {
  allegati.value.splice(index, 1)
}

const invia = () => {
  if (validaForm()) {
    alert('Form valido! (Nessun invio reale)')
    console.log({
      tipoInfo: tipoInfo.value,
      codiceInfo: codiceInfo.value,
      nomeRagioneSociale: nomeRagioneSociale.value,
      capDestinazione: capDestinazione.value,
      email: email.value,
      telefono: telefono.value,
      motivo: motivo.value,
      allegati: allegati.value.map(f => f.name),
      descrizione: descrizione.value,
      privacyAccettata: privacyAccettata.value
    })
  }
}

const annulla = () => {
  tipoInfo.value = ''
  codiceInfo.value = ''
  nomeRagioneSociale.value = ''
  capDestinazione.value = ''
  email.value = ''
  telefono.value = ''
  motivo.value = ''
  allegati.value = []
  descrizione.value = ''
  privacyAccettata.value = false
  errori.value = {}
}

const caratteriRimanenti = computed(() => 1000 - descrizione.value.length)
</script>

<template>
  <div class="container">
    <h1>Form Reclami</h1>
    
    <form @submit.prevent="invia">
      <section class="sezione">
        <h2>Info Segnalazione</h2>
        <div class="info-grid">
          <div class="radio-group">
            <label class="radio-label">
              <input type="radio" value="Numero Spedizione" v-model="tipoInfo">
              <span>Numero Spedizione</span>
            </label>
            <label class="radio-label">
              <input type="radio" value="Brtcode" v-model="tipoInfo">
              <span>Brtcode</span>
            </label>
            <label class="radio-label">
              <input type="radio" value="Num Prenotazione Ritiro" v-model="tipoInfo">
              <span>Num Prenotazione Ritiro</span>
            </label>
            <label class="radio-label">
              <input type="radio" value="Rif Mittente" v-model="tipoInfo">
              <span>Rif Mittente</span>
            </label>
          </div>
          <div class="input-codice" v-if="tipoInfo">
            <input 
              type="text" 
              v-model="codiceInfo" 
              :placeholder="'Inserisci ' + tipoInfo"
              :class="{ errore: errori.codiceInfo }"
            >
            <span class="messaggio-errore" v-if="errori.codiceInfo">{{ errori.codiceInfo }}</span>
          </div>
        </div>
        <span class="messaggio-errore" v-if="errori.tipoInfo">{{ errori.tipoInfo }}</span>
      </section>

      <section class="sezione">
        <h2>Dati utente</h2>
        <div class="form-group">
          <label>Nome Cognome/Ragione Sociale *</label>
          <input 
            type="text" 
            v-model="nomeRagioneSociale"
            :class="{ errore: errori.nomeRagioneSociale }"
          >
          <span class="messaggio-errore" v-if="errori.nomeRagioneSociale">{{ errori.nomeRagioneSociale }}</span>
        </div>
        <div class="form-group">
          <label>C.A.P. di Destinazione *</label>
          <input 
            type="text" 
            v-model="capDestinazione"
            maxlength="5"
            :class="{ errore: errori.capDestinazione }"
          >
          <span class="messaggio-errore" v-if="errori.capDestinazione">{{ errori.capDestinazione }}</span>
        </div>
      </section>

      <section class="sezione">
        <h2>Contatti</h2>
        <div class="form-group">
          <label>E-Mail *</label>
          <input 
            type="email" 
            v-model="email"
            :class="{ errore: errori.email }"
          >
          <span class="messaggio-errore" v-if="errori.email">{{ errori.email }}</span>
        </div>
        <div class="form-group">
          <label>Numero Di Telefono *</label>
          <input 
            type="tel" 
            v-model="telefono"
            :class="{ errore: errori.telefono }"
          >
          <span class="messaggio-errore" v-if="errori.telefono">{{ errori.telefono }}</span>
        </div>
      </section>

      <section class="sezione">
        <h2>Motivo</h2>
        <div class="form-group">
          <label>Motivo del reclamo *</label>
          <select v-model="motivo" :class="{ errore: errori.motivo }">
            <option value="">Seleziona un motivo</option>
            <option v-for="m in motiviDisponibili" :key="m" :value="m">{{ m }}</option>
          </select>
          <span class="messaggio-errore" v-if="errori.motivo">{{ errori.motivo }}</span>
        </div>
      </section>

      <section class="sezione">
        <h2>Extra</h2>
        <div class="form-group">
          <label>Allegati (max 5)</label>
          <input 
            type="file" 
            @change="handleFileChange"
            multiple
            :disabled="allegati.length >= 5"
          >
          <div class="allegati-list" v-if="allegati.length > 0">
            <div v-for="(file, index) in allegati" :key="index" class="allegato-item">
              <span>{{ file.name }}</span>
              <button type="button" @click="rimuoviAllegato(index)" class="btn-rimuovi">×</button>
            </div>
          </div>
        </div>
        <div class="form-group">
          <label>Descrizione (max 1000 caratteri)</label>
          <textarea 
            v-model="descrizione" 
            rows="5"
            :class="{ errore: errori.descrizione }"
          ></textarea>
          <span class="caratteri-info">Caratteri rimanenti: {{ caratteriRimanenti }}</span>
          <span class="messaggio-errore" v-if="errori.descrizione">{{ errori.descrizione }}</span>
        </div>
      </section>

      <section class="sezione">
        <h2>Privacy</h2>
        <div class="form-group">
          <label class="checkbox-label">
            <input type="checkbox" v-model="privacyAccettata">
            <span>Accetto l'informativa sulla privacy *</span>
          </label>
          <span class="messaggio-errore" v-if="errori.privacy">{{ errori.privacy }}</span>
        </div>
      </section>

      <div class="bottoni">
        <button type="submit" class="btn btn-invia">Invia</button>
        <button type="button" @click="annulla" class="btn btn-annulla">Annulla</button>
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
  padding: 40px 20px;
  background-color: #ffffff;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 30px;
  color: #333;
}

h2 {
  color: #ff0000;
  font-size: 18px;
  margin-bottom: 15px;
  font-weight: bold;
}

.sezione {
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 1px solid #e0e0e0;
}

.sezione:last-of-type {
  border-bottom: none;
}

.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.radio-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.radio-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  padding: 8px;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.radio-label:hover {
  background-color: #f5f5f5;
}

.radio-label input[type="radio"] {
  margin-right: 10px;
  cursor: pointer;
}

.radio-label span {
  user-select: none;
}

.input-codice {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
  color: #333;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  transition: border-color 0.2s;
}

input[type="text"]:focus,
input[type="email"]:focus,
input[type="tel"]:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #666;
}

.errore {
  border-color: #ff0000 !important;
}

.messaggio-errore {
  color: #ff0000;
  font-size: 12px;
  margin-top: 5px;
  display: block;
}

select {
  cursor: pointer;
  background-color: white;
}

textarea {
  resize: vertical;
  font-family: inherit;
}

.caratteri-info {
  display: block;
  text-align: right;
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}

input[type="file"] {
  padding: 5px;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
}

.allegati-list {
  margin-top: 10px;
}

.allegato-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px;
  background-color: #f5f5f5;
  border-radius: 4px;
  margin-bottom: 5px;
}

.allegato-item span {
  font-size: 14px;
  color: #333;
}

.btn-rimuovi {
  background: none;
  border: none;
  color: #ff0000;
  font-size: 24px;
  cursor: pointer;
  padding: 0 5px;
  line-height: 1;
}

.btn-rimuovi:hover {
  opacity: 0.7;
}

.checkbox-label {
  display: flex;
  align-items: center;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  margin-right: 10px;
  cursor: pointer;
  width: auto;
}

.bottoni {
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
  font-weight: bold;
  cursor: pointer;
  transition: opacity 0.2s;
}

.btn:hover {
  opacity: 0.8;
}

.btn-invia {
  background-color: #ff0000;
  color: white;
}

.btn-annulla {
  background-color: #666;
  color: white;
}

@media (max-width: 600px) {
  .info-grid {
    grid-template-columns: 1fr;
  }
  
  .bottoni {
    flex-direction: column;
  }
  
  .btn {
    width: 100%;
  }
}
</style>