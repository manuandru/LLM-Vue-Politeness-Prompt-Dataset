<template>
  <div class="container">
    <h2 class="section-title">Info Segnalazione</h2>

    <div class="info-row">
      <div class="radio-column">
        <label v-for="opt in infoOptions" :key="opt.value">
          <input
            type="radio"
            name="info"
            :value="opt.value"
            v-model="infoType"
          />
          {{ opt.label }}
        </label>
      </div>

      <div class="info-input" v-if="infoType">
        <input
          type="text"
          v-model="infoCode"
          placeholder="Inserisci codice"
        />
      </div>
    </div>

    <h2 class="section-title">Dati utente</h2>
    <div class="form-row">
      <input
        type="text"
        v-model="user.name"
        placeholder="Nome Cognome / Ragione Sociale"
      />
      <input
        type="text"
        v-model="user.cap"
        placeholder="C.A.P. di Destinazione"
        maxlength="5"
      />
    </div>

    <h2 class="section-title">Contatti</h2>
    <div class="form-row">
      <input type="email" v-model="contacts.email" placeholder="E-Mail" />
      <input
        type="tel"
        v-model="contacts.phone"
        placeholder="Numero di Telefono"
      />
    </div>

    <h2 class="section-title">Motivo</h2>
    <select v-model="reason">
      <option value="" disabled>Seleziona motivo reclamo</option>
      <option value="ritardo">Ritardo consegna</option>
      <option value="danneggiamento">Merce danneggiata</option>
      <option value="smarrimento">Smarrimento spedizione</option>
      <option value="errata_consegna">Errata consegna</option>
    </select>

    <h2 class="section-title">Extra</h2>
    <textarea
      v-model="description"
      placeholder="Descrizione (max 1000 caratteri)"
      maxlength="1000"
    ></textarea>
    <div class="char-count">{{ description.length }}/1000</div>

    <input
      type="file"
      multiple
      @change="handleFiles"
      :disabled="attachments.length >= 5"
    />
    <div class="files">
      <div v-for="(file, index) in attachments" :key="index">
        {{ file.name }}
        <button type="button" @click="removeFile(index)">X</button>
      </div>
    </div>

    <h2 class="section-title">Privacy</h2>
    <label class="privacy">
      <input type="checkbox" v-model="privacyAccepted" />
      Dichiaro di aver letto l'informativa privacy
    </label>

    <div class="buttons">
      <button type="button" @click="submit">Invia</button>
      <button type="button" class="cancel" @click="reset">Annulla</button>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from "vue";

const infoOptions = [
  { label: "Numero Spedizione", value: "spedizione" },
  { label: "Brtcode", value: "brtcode" },
  { label: "Num Prenotazione Ritiro", value: "prenotazione" },
  { label: "Rif Mittente", value: "mittente" },
];

const infoType = ref("");
const infoCode = ref("");

const user = reactive({
  name: "",
  cap: "",
});

const contacts = reactive({
  email: "",
  phone: "",
});

const reason = ref("");
const description = ref("");

const attachments = ref([]);
const privacyAccepted = ref(false);

function handleFiles(event) {
  const files = Array.from(event.target.files);
  const availableSlots = 5 - attachments.value.length;
  attachments.value.push(...files.slice(0, availableSlots));
  event.target.value = "";
}

function removeFile(index) {
  attachments.value.splice(index, 1);
}

function submit() {
  // Solo UI: nessun invio reale
  alert("Form compilato (mock).");
}

function reset() {
  infoType.value = "";
  infoCode.value = "";
  user.name = "";
  user.cap = "";
  contacts.email = "";
  contacts.phone = "";
  reason.value = "";
  description.value = "";
  attachments.value = [];
  privacyAccepted.value = false;
}
</script>

<style scoped>
.container {
  background: white;
  padding: 20px;
  max-width: 800px;
  margin: auto;
  font-family: Arial, sans-serif;
}

.section-title {
  color: red;
  margin-top: 25px;
  margin-bottom: 10px;
}

.info-row {
  display: flex;
  gap: 20px;
  align-items: flex-start;
}

.radio-column {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.info-input input {
  padding: 6px;
  width: 250px;
}

.form-row {
  display: flex;
  gap: 10px;
}

input,
select,
textarea {
  padding: 6px;
  width: 100%;
  box-sizing: border-box;
}

textarea {
  min-height: 120px;
}

.char-count {
  font-size: 12px;
  text-align: right;
  margin-bottom: 10px;
}

.files div {
  display: flex;
  justify-content: space-between;
  margin-top: 5px;
}

.files button {
  background: none;
  border: none;
  color: red;
  cursor: pointer;
}

.privacy {
  display: flex;
  gap: 8px;
  align-items: center;
}

.buttons {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}

button {
  padding: 8px 16px;
  cursor: pointer;
}

.cancel {
  background: #eee;
}
</style>
