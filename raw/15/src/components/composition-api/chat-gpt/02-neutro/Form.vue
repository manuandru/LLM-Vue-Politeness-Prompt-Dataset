<template>
  <div class="page">
    <h1>Segnalazione e Reclami Spedizioni</h1>

    <!-- 1. Info Segnalazione -->
    <section>
      <h2>Info Segnalazione</h2>

      <div class="radio-group">
        <label v-for="option in infoOptions" :key="option.value" class="radio-item">
          <input
            type="radio"
            name="infoSegnalazione"
            :value="option.value"
            v-model="infoType"
          />
          {{ option.label }}
        </label>

        <div v-if="infoType" class="info-input">
          <input
            type="text"
            v-model="infoCode"
            placeholder="Inserisci codice"
          />
        </div>
      </div>
    </section>

    <!-- 2. Dati utente -->
    <section>
      <h2>Dati utente</h2>

      <div class="grid">
        <div class="field">
          <label>Nome Cognome / Ragione Sociale</label>
          <input type="text" v-model="user.name" />
        </div>

        <div class="field">
          <label>C.A.P. di Destinazione</label>
          <input type="text" v-model="user.cap" />
        </div>
      </div>
    </section>

    <!-- 3. Dettagli contatto -->
    <section>
      <h2>Dettagli contatto</h2>

      <div class="grid">
        <div class="field">
          <label>E-Mail</label>
          <input type="email" v-model="contact.email" />
        </div>

        <div class="field">
          <label>Numero di Telefono</label>
          <input type="tel" v-model="contact.phone" />
        </div>
      </div>
    </section>

    <!-- 4. Dettaglio segnalazione -->
    <section>
      <h2>Dettaglio segnalazione</h2>

      <div class="field">
        <label>Motivo della segnalazione</label>
        <select v-model="reason">
          <option disabled value="">Seleziona un motivo</option>
          <option>Ritardo nella consegna</option>
          <option>Spedizione danneggiata</option>
          <option>Mancata consegna</option>
          <option>Errore dati destinatario</option>
        </select>
      </div>
    </section>

    <!-- 5. Informazioni aggiuntive -->
    <section>
      <h2>Informazioni aggiuntive</h2>

      <div class="field">
        <label>Allegati (max 5)</label>
        <input
          type="file"
          multiple
          @change="handleFiles"
        />
        <small>{{ attachments.length }} / 5 allegati selezionati</small>
      </div>

      <div class="field">
        <label>Descrizione (max 1000 caratteri)</label>
        <textarea
          v-model="description"
          maxlength="1000"
          rows="5"
        ></textarea>
        <small>{{ description.length }} / 1000</small>
      </div>
    </section>

    <!-- 6. Informativa -->
    <section class="checkbox-section">
      <label>
        <input type="checkbox" v-model="acceptedPrivacy" />
        Dichiaro di aver preso visione dell'informativa sulla privacy
      </label>
    </section>

    <!-- 7. Pulsanti -->
    <section class="actions">
      <button class="primary">Invia</button>
      <button class="secondary" @click="resetForm">Annulla</button>
    </section>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const infoOptions = [
  { label: 'Numero Spedizione', value: 'spedizione' },
  { label: 'Brtcode', value: 'brtcode' },
  { label: 'Num Prenotazione Ritiro', value: 'prenotazione' },
  { label: 'Rif Mittente', value: 'mittente' }
]

const infoType = ref('')
const infoCode = ref('')

const user = reactive({
  name: '',
  cap: ''
})

const contact = reactive({
  email: '',
  phone: ''
})

const reason = ref('')
const attachments = ref([])
const description = ref('')
const acceptedPrivacy = ref(false)

function handleFiles(event) {
  const files = Array.from(event.target.files)
  attachments.value = files.slice(0, 5)
}

function resetForm() {
  infoType.value = ''
  infoCode.value = ''
  user.name = ''
  user.cap = ''
  contact.email = ''
  contact.phone = ''
  reason.value = ''
  attachments.value = []
  description.value = ''
  acceptedPrivacy.value = false
}
</script>

<style scoped>
.page {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  background: #ffffff;
}

h1 {
  margin-bottom: 30px;
}

h2 {
  color: #c60000;
  margin-bottom: 15px;
}

section {
  margin-bottom: 30px;
}

.radio-group {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  align-items: flex-start;
}

.radio-item {
  display: block;
}

.info-input {
  margin-left: 20px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.field {
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 5px;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

textarea {
  resize: vertical;
}

small {
  margin-top: 5px;
  color: #666;
}

.checkbox-section {
  margin-top: 20px;
}

.actions {
  display: flex;
  gap: 15px;
}

button {
  padding: 10px 20px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
}

button.primary {
  background-color: #c60000;
  color: white;
}

button.secondary {
  background-color: #e0e0e0;
}
</style>
