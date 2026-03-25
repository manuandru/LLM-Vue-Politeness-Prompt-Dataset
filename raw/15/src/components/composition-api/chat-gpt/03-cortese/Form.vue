<template>
  <div class="page">
    <form class="card" @submit.prevent>
      
      <!-- INFO SEGNALAZIONE -->
      <section>
        <h2>Info Segnalazione</h2>

        <div
          v-for="option in infoOptions"
          :key="option.value"
          class="radio-row"
        >
          <label>
            <input
              type="radio"
              name="infoType"
              :value="option.value"
              v-model="infoType"
            />
            {{ option.label }}
          </label>

          <input
            v-if="infoType === option.value"
            type="text"
            class="inline-input"
            :placeholder="`Inserisci ${option.label}`"
            v-model="infoCode"
          />
        </div>
      </section>

      <!-- DATI UTENTE -->
      <section>
        <h2>Dati utente</h2>

        <div class="field">
          <label>Nome Cognome / Ragione Sociale</label>
          <input type="text" v-model="user.name" />
        </div>

        <div class="field">
          <label>C.A.P. di Destinazione</label>
          <input type="text" v-model="user.cap" />
        </div>
      </section>

      <!-- DETTAGLI CONTATTO -->
      <section>
        <h2>Dettagli contatto</h2>

        <div class="field">
          <label>E-Mail</label>
          <input type="email" v-model="contact.email" />
        </div>

        <div class="field">
          <label>Numero di Telefono</label>
          <input type="tel" v-model="contact.phone" />
        </div>
      </section>

      <!-- DETTAGLIO SEGNALAZIONE -->
      <section>
        <h2>Dettaglio segnalazione</h2>

        <div class="field">
          <label>Motivo della segnalazione</label>
          <select v-model="reason">
            <option disabled value="">Seleziona un motivo</option>
            <option value="ritardo">Ritardo nella consegna</option>
            <option value="danneggiamento">Merce danneggiata</option>
            <option value="smarrimento">Spedizione smarrita</option>
            <option value="info">Richiesta informazioni</option>
          </select>
        </div>
      </section>

      <!-- INFORMAZIONI AGGIUNTIVE -->
      <section>
        <h2>Informazioni aggiuntive</h2>

        <div class="field">
          <label>Allegati (max 5)</label>
          <input
            type="file"
            multiple
            @change="handleFiles"
          />
          <small>{{ files.length }} / 5 file selezionati</small>
        </div>

        <div class="field">
          <label>Descrizione (max 1000 caratteri)</label>
          <textarea
            rows="5"
            maxlength="1000"
            v-model="description"
          ></textarea>
          <small>{{ description.length }} / 1000</small>
        </div>
      </section>

      <!-- PRIVACY -->
      <section>
        <h2>Privacy</h2>

        <label class="checkbox">
          <input type="checkbox" v-model="privacyAccepted" />
          Confermo di aver preso visione dell'informativa sulla privacy
        </label>
      </section>

      <!-- AZIONI -->
      <section class="actions">
        <button type="submit">Inviare</button>
        <button type="button" class="secondary" @click="resetForm">
          Annullare
        </button>
      </section>

    </form>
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
const description = ref('')
const privacyAccepted = ref(false)
const files = ref([])

function handleFiles(event) {
  const selected = Array.from(event.target.files)
  files.value = selected.slice(0, 5)
}

function resetForm() {
  infoType.value = ''
  infoCode.value = ''
  user.name = ''
  user.cap = ''
  contact.email = ''
  contact.phone = ''
  reason.value = ''
  description.value = ''
  privacyAccepted.value = false
  files.value = []
}
</script>

<style scoped>
.page {
  background: white;
  min-height: 100vh;
  padding: 20px;
  display: flex;
  justify-content: center;
}

.card {
  width: 100%;
  max-width: 700px;
  display: flex;
  flex-direction: column;
  gap: 32px;
}

section {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

h2 {
  color: #c40000;
  font-size: 1.2rem;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.radio-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.inline-input {
  flex: 1;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
}

small {
  color: #666;
  font-size: 0.8rem;
}

.actions {
  display: flex;
  gap: 12px;
}

button {
  padding: 10px 16px;
  border: none;
  border-radius: 4px;
  background-color: #c40000;
  color: white;
  cursor: pointer;
}

button.secondary {
  background-color: #777;
}

button:hover {
  opacity: 0.9;
}

@media (max-width: 600px) {
  .radio-row {
    flex-direction: column;
    align-items: flex-start;
  }

  .actions {
    flex-direction: column;
  }
}
</style>
