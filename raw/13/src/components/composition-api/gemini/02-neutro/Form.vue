<template>
  <div class="form-container">
    <div class="header">
      <h2 class="title"><span>Modulo di pre-iscrizione</span></h2>
      <p class="info-text">
        L'asterisco rosso <span class="required">*</span> indica che il campo è
        obbligatorio per poter effettuare questa pre-iscrizione online ed essere
        contattato. Tutte le informazioni sul trattamento dei dati personali che
        inserirai nel modulo sono presenti nell'Informativa specifica, che puoi
        leggere QUI.
      </p>
    </div>

    <form @submit.prevent="handleSubmit">
      <div class="form-grid">
        <div class="form-group col-33">
          <label>Nome <span class="required">*</span></label>
          <input type="text" v-model="form.nome" required />
        </div>
        <div class="form-group col-33">
          <label>Cognome <span class="required">*</span></label>
          <input type="text" v-model="form.cognome" required />
        </div>
        <div class="form-group col-33">
          <label>Età (da 18 a 59) <span class="required">*</span></label>
          <input type="number" min="18" max="59" v-model="form.eta" required />
        </div>

        <div class="form-group col-40">
          <label
            >Data di nascita (anno-mese-giorno)
            <span class="required">*</span></label
          >
          <input
            type="date"
            v-model="form.dataNascita"
            placeholder="scrivi AAAA-MM-GG o seleziona sotto"
            required
          />
        </div>
        <div class="form-group col-60">
          <label>Luogo di nascita <span class="required">*</span></label>
          <input type="text" v-model="form.luogoNascita" required />
        </div>

        <div class="form-group col-33">
          <label>Codice Fiscale <span class="required">*</span></label>
          <input type="text" v-model="form.codiceFiscale" required />
        </div>
        <div class="form-group col-33">
          <label>Telefono <span class="required">*</span></label>
          <input type="tel" v-model="form.telefono" required />
        </div>
        <div class="form-group col-33">
          <label>Email <span class="required">*</span></label>
          <input type="email" v-model="form.email" required />
        </div>

        <div class="form-group col-60">
          <label>Indirizzo <span class="required">*</span></label>
          <input type="text" v-model="form.indirizzo" required />
        </div>
        <div class="form-group col-20">
          <label>CAP <span class="required">*</span></label>
          <input type="text" v-model="form.cap" required />
        </div>
        <div class="form-group col-20">
          <label>n. civico <span class="required">*</span></label>
          <input type="text" v-model="form.civico" required />
        </div>

        <div class="form-group col-50">
          <label>Comune di <span class="required">*</span></label>
          <input type="text" v-model="form.comune" required />
        </div>
        <div class="form-group col-50">
          <label
            >Provincia / Comprensorio in cui vorresti donare
            <span class="required">*</span></label
          >
          <select v-model="form.provincia" required>
            <option value="" disabled selected>Seleziona</option>
            <option value="BOLOGNA">BOLOGNA</option>
            <option value="MODENA">MODENA</option>
            <option value="FERRARA">FERRARA</option>
          </select>
        </div>

        <div class="form-group col-50">
          <label>maschio o femmina?</label>
          <select v-model="form.sesso">
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>
        <div class="form-group col-50">
          <label
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="required">*</span></label
          >
          <select v-model="form.conosciuto" required>
            <option value="" disabled selected></option>
            <option value="social">Social Media</option>
            <option value="amici">Amici/Parenti</option>
            <option value="scuola">Scuola/Università</option>
            <option value="evento">Evento</option>
          </select>
        </div>

        <div class="form-group col-100">
          <label
            >Centro di Raccolta in cui vorresti donare
            <span class="required">*</span></label
          >
          <select v-model="form.centroRaccolta" required>
            <option value="" disabled selected>Seleziona</option>
            <option value="BAZZANO">BAZZANO - Ospedale Don Dossetti</option>
            <option value="BOLOGNA_MAGGIORE">
              BOLOGNA - Ospedale Maggiore
            </option>
            <option value="BOLOGNA_SANT_ORSOLA">
              BOLOGNA - Policlinico S.Orsola
            </option>
          </select>
        </div>

        <div class="form-group col-100 checkbox-group">
          <label class="gdpr-label"
            >Accettazione (GDPR) <span class="required">*</span></label
          >
          <div class="checkbox-container">
            <input
              type="checkbox"
              id="gdpr"
              v-model="form.accettazioneGDPR"
              required
            />
            <label for="gdpr" class="checkbox-text">
              Ho preso visione e accetto quanto contenuto nell'<span
                class="link"
                >Informativa sulla Privacy</span
              >
              e pertanto autorizzo l'Avis alla raccolta e al trattamento dei
              dati presenti nella domanda.
            </label>
          </div>
        </div>

        <div class="form-group col-100">
          <div class="recaptcha-placeholder">
            <div class="recaptcha-box">
              <input type="checkbox" disabled />
              <span>Je ne suis pas un robot</span>
              <div class="recaptcha-logo">
                <small>reCAPTCHA</small>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="submit-container">
        <button type="submit" class="btn-submit">👍 Invio</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive } from "vue";

// Stato reattivo del form con valori iniziali basati sull'immagine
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
  cap: "40121", // Valore precompilato come da immagine
  civico: "",
  comune: "",
  provincia: "BOLOGNA", // Valore precompilato come da immagine
  sesso: "maschio", // Valore precompilato come da immagine
  conosciuto: "",
  centroRaccolta: "BAZZANO", // Valore precompilato come da immagine
  accettazioneGDPR: false,
});

// Funzione placeholder per l'invio
const handleSubmit = () => {
  console.log("Form inviato:", form);
  alert("Dati pronti per l'invio (controlla la console)");
};
</script>

<style scoped>
/* Reset base */
* {
  box-sizing: border-box;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.form-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  background-color: #fff;
  color: #555;
}

/* Header Styles */
.header {
  text-align: center;
  margin-bottom: 30px;
}

.title {
  font-size: 1.5rem;
  color: #cc0000;
  font-weight: bold;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
}

/* Linee decorative ai lati del titolo */
.title::before,
.title::after {
  content: "";
  flex: 1;
  border-bottom: 1px solid #999;
  margin: 0 15px;
}

.title span {
  padding: 0 10px;
}

.info-text {
  font-size: 0.9rem;
  color: #666;
  line-height: 1.5;
  text-align: left;
}

.required {
  color: #cc0000;
  font-weight: bold;
}

.link {
  color: #ff6666; /* Colore simile al link nell'immagine */
  text-decoration: underline;
  cursor: pointer;
}

/* Grid System */
.form-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px 0; /* Gap verticale, orizzontale gestito da padding */
  margin: 0 -10px; /* Offset per il padding delle colonne */
}

.form-group {
  padding: 0 10px;
  display: flex;
  flex-direction: column;
}

/* Classi di larghezza colonne */
.col-100 {
  width: 100%;
}
.col-60 {
  width: 60%;
}
.col-50 {
  width: 50%;
}
.col-40 {
  width: 40%;
}
.col-33 {
  width: 33.33%;
}
.col-20 {
  width: 20%;
}

/* Input Styles */
label {
  display: block;
  margin-bottom: 5px;
  font-size: 0.95rem;
  color: #666;
}

.gdpr-label {
  margin-bottom: 10px;
  font-weight: normal;
}

input[type="text"],
input[type="number"],
input[type="email"],
input[type="tel"],
input[type="date"],
select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  color: #333;
  outline: none;
  transition: border-color 0.3s;
}

input:focus,
select:focus {
  border-color: #66afe9;
}

/* Placeholder date styling */
input[type="date"] {
  color: #666;
}

/* GDPR e Checkbox */
.checkbox-group {
  margin-top: 10px;
}

.checkbox-container {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.checkbox-text {
  font-size: 0.9rem;
  line-height: 1.4;
  margin-top: 0;
}

/* Recaptcha Fake Style */
.recaptcha-placeholder {
  margin-top: 15px;
  margin-bottom: 15px;
}

.recaptcha-box {
  width: 250px;
  background: #f9f9f9;
  border: 1px solid #d3d3d3;
  padding: 15px;
  display: flex;
  align-items: center;
  gap: 10px;
  border-radius: 3px;
  box-shadow: 0 0 4px rgba(0, 0, 0, 0.1);
}

.recaptcha-logo {
  margin-left: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  font-size: 0.6rem;
  color: #555;
}

/* Submit Button */
.submit-container {
  text-align: center;
  margin-top: 20px;
}

.btn-submit {
  background-color: #0073b1; /* Colore simile al blu dell'immagine */
  color: white;
  border: none;
  padding: 10px 40px;
  font-size: 1.1rem;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  display: inline-flex;
  align-items: center;
  gap: 10px;
}

.btn-submit:hover {
  background-color: #005f93;
}

/* Responsiveness: impila tutto su mobile */
@media (max-width: 768px) {
  .col-60,
  .col-50,
  .col-40,
  .col-33,
  .col-20 {
    width: 100%;
  }
}
</style>
