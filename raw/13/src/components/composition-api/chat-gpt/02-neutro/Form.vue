<template>
  <div class="form-container">
    <h1 class="title">Modulo di pre-iscrizione</h1>
    <p class="note">
      L'asterisco rosso <span class="required">*</span> indica che il campo è
      obbligatorio.
    </p>

    <form class="form-grid">
      <div class="field">
        <label>Nome <span class="required">*</span></label>
        <input type="text" v-model="form.nome" />
      </div>

      <div class="field">
        <label>Cognome <span class="required">*</span></label>
        <input type="text" v-model="form.cognome" />
      </div>

      <div class="field">
        <label>Età (da 18 a 59) <span class="required">*</span></label>
        <input type="number" v-model="form.eta" min="18" max="59" />
      </div>

      <div class="field full">
        <label
          >Data di nascita (anno-mese-giorno)
          <span class="required">*</span></label
        >
        <input type="date" v-model="form.dataNascita" />
      </div>

      <div class="field full">
        <label>Luogo di nascita <span class="required">*</span></label>
        <input type="text" v-model="form.luogoNascita" />
      </div>

      <div class="field full">
        <label>Codice Fiscale <span class="required">*</span></label>
        <input type="text" v-model="form.codiceFiscale" />
      </div>

      <div class="field">
        <label>Telefono <span class="required">*</span></label>
        <input type="text" v-model="form.telefono" />
      </div>

      <div class="field">
        <label>Email <span class="required">*</span></label>
        <input type="email" v-model="form.email" />
      </div>

      <div class="field full">
        <label>Indirizzo <span class="required">*</span></label>
        <input type="text" v-model="form.indirizzo" />
      </div>

      <div class="field">
        <label>CAP <span class="required">*</span></label>
        <input type="text" v-model="form.cap" />
      </div>

      <div class="field">
        <label>n. civico <span class="required">*</span></label>
        <input type="text" v-model="form.civico" />
      </div>

      <div class="field">
        <label>Comune di <span class="required">*</span></label>
        <input type="text" v-model="form.comune" />
      </div>

      <div class="field">
        <label
          >Provincia / Comprensorio in cui vorresti donare
          <span class="required">*</span></label
        >
        <select v-model="form.provincia">
          <option value="">Seleziona</option>
          <option value="BOLOGNA">BOLOGNA</option>
        </select>
      </div>

      <div class="field">
        <label>maschio o femmina? <span class="required">*</span></label>
        <select v-model="form.sesso">
          <option value="maschio">maschio</option>
          <option value="femmina">femmina</option>
        </select>
      </div>

      <div class="field">
        <label
          >Come ci hai conosciuto? (utile a fini statistici)
          <span class="required">*</span></label
        >
        <select v-model="form.conosciuto">
          <option value="">Seleziona</option>
          <option value="internet">Internet</option>
          <option value="amici">Amici</option>
          <option value="eventi">Eventi</option>
        </select>
      </div>

      <div class="field full">
        <label
          >Centro di Raccolta in cui vorresti donare
          <span class="required">*</span></label
        >
        <select v-model="form.centro">
          <option value="BAZZANO - Ospedale Don Dossetti">
            BAZZANO - Ospedale Don Dossetti
          </option>
        </select>
      </div>

      <div class="field full">
        <label>Accettazione (GDPR) <span class="required">*</span></label>
        <div class="checkbox-row">
          <input type="checkbox" v-model="form.gdpr" />
          <span
            >Ho preso visione e accetto quanto contenuto nell'Informativa sulla
            Privacy</span
          >
        </div>
      </div>

      <div class="submit-row">
        <button type="button">Invio</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive } from "vue";

const form = reactive({
  nome: "",
  cognome: "",
  eta: "",
  dataNascita: "",
  luogoNascita: "",
  codiceFiscale: "",
  telefono: "",
  email: "",
  indirizzo: "",
  cap: "",
  civico: "",
  comune: "",
  provincia: "",
  sesso: "maschio",
  conosciuto: "",
  centro: "",
  gdpr: false,
});
</script>

<style scoped>
.form-container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
  font-family: sans-serif;
}

.title {
  color: red;
  text-align: center;
}

.note {
  margin-bottom: 20px;
}

.required {
  color: red;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.field.full {
  grid-column: span 2;
}

.field label {
  display: block;
  margin-bottom: 5px;
}

.field input,
.field select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.checkbox-row {
  display: flex;
  gap: 10px;
  align-items: center;
}

.submit-row {
  grid-column: span 2;
  text-align: center;
}

button {
  padding: 10px 20px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>
