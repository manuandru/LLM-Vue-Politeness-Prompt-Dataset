<script setup>
import { reactive } from "vue";

// Definiamo lo stato del form utilizzando un oggetto reattivo
const formData = reactive({
  nome: "",
  cognome: "",
  eta: "",
  dataNascita: "",
  luogoNascita: "",
  codiceFiscale: "",
  telefono: "",
  email: "",
  indirizzo: "",
  cap: "40121", // Default visibile in foto
  civico: "",
  comune: "",
  provincia: "BOLOGNA", // Default visibile in foto
  sesso: "maschio", // Default visibile in foto
  conoscenza: "",
  centroRaccolta: "BAZZANO - Ospedale Don Dossetti", // Default visibile in foto
  accettazionePrivacy: false,
  captcha: false,
});

// Opzioni per i menu a tendina (mockup basati sull'immagine)
const opzioniProvincia = ["BOLOGNA", "MODENA", "FERRARA"];
const opzioniSesso = ["maschio", "femmina"];
const opzioniConoscenza = [
  "Passaparola",
  "Social Media",
  "Sito Web",
  "Eventi",
  "Altro",
];
const opzioniCentri = [
  "BAZZANO - Ospedale Don Dossetti",
  "BOLOGNA - Ospedale Maggiore",
  "IMOLA - Ospedale S. Maria",
];

// Funzione placeholder per l'invio
const gestisciInvio = () => {
  if (!formData.accettazionePrivacy) {
    alert("È necessario accettare la privacy policy.");
    return;
  }
  console.log("Dati form:", formData);
  alert(
    "Form strutturale pronto. Logica di invio non implementata come richiesto."
  );
};
</script>

<template>
  <div class="form-container">
    <header class="form-header">
      <h2 class="main-title">Modulo di pre-iscrizione</h2>
      <div class="separator"></div>
    </header>

    <p class="info-text">
      L'asterisco rosso <span class="required">*</span> indica che il campo è
      obbligatorio per poter effettuare questa pre-iscrizione online ed essere
      contattato. Tutte le informazioni sul trattamento dei dati personali che
      inserirai nel modulo sono presenti nell'<a href="#" class="link-red"
        >Informativa specifica</a
      >, che puoi leggere <a href="#" class="link-red">QUI</a>.
    </p>

    <form @submit.prevent="gestisciInvio">
      <div class="row three-cols-custom">
        <div class="form-group">
          <label>Nome <span class="required">*</span></label>
          <input type="text" v-model="formData.nome" required />
        </div>
        <div class="form-group">
          <label>Cognome <span class="required">*</span></label>
          <input type="text" v-model="formData.cognome" required />
        </div>
        <div class="form-group">
          <label>Età (da 18 a 59) <span class="required">*</span></label>
          <input
            type="number"
            min="18"
            max="59"
            v-model="formData.eta"
            required
          />
        </div>
      </div>

      <div class="row two-cols">
        <div class="form-group">
          <label
            >Data di nascita (anno-mese-giorno)
            <span class="required">*</span></label
          >
          <input
            type="text"
            placeholder="scrivi AAAA-MM-GG o seleziona sotto"
            onfocus="(this.type='date')"
            v-model="formData.dataNascita"
            required
          />
        </div>
        <div class="form-group">
          <label>Luogo di nascita <span class="required">*</span></label>
          <input type="text" v-model="formData.luogoNascita" required />
        </div>
      </div>

      <div class="row three-cols">
        <div class="form-group">
          <label>Codice Fiscale <span class="required">*</span></label>
          <input type="text" v-model="formData.codiceFiscale" required />
        </div>
        <div class="form-group">
          <label>Telefono <span class="required">*</span></label>
          <input type="tel" v-model="formData.telefono" required />
        </div>
        <div class="form-group">
          <label>Email <span class="required">*</span></label>
          <input type="email" v-model="formData.email" required />
        </div>
      </div>

      <div class="row address-row">
        <div class="form-group wide">
          <label>Indirizzo <span class="required">*</span></label>
          <input type="text" v-model="formData.indirizzo" required />
        </div>
        <div class="form-group narrow">
          <label>CAP <span class="required">*</span></label>
          <input type="text" v-model="formData.cap" required />
        </div>
        <div class="form-group narrow">
          <label>n. civico <span class="required">*</span></label>
          <input type="text" v-model="formData.civico" required />
        </div>
      </div>

      <div class="row two-cols">
        <div class="form-group">
          <label>Comune di <span class="required">*</span></label>
          <input type="text" v-model="formData.comune" required />
        </div>
        <div class="form-group">
          <label
            >Provincia / Comprensorio in cui vorresti donare
            <span class="required">*</span></label
          >
          <select v-model="formData.provincia" required>
            <option v-for="prov in opzioniProvincia" :key="prov" :value="prov">
              {{ prov }}
            </option>
          </select>
        </div>
      </div>

      <div class="row two-cols">
        <div class="form-group">
          <label>maschio o femmina?</label>
          <select v-model="formData.sesso">
            <option v-for="s in opzioniSesso" :key="s" :value="s">
              {{ s }}
            </option>
          </select>
        </div>
        <div class="form-group">
          <label
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="required">*</span></label
          >
          <select v-model="formData.conoscenza" required>
            <option value="" disabled selected></option>
            <option v-for="c in opzioniConoscenza" :key="c" :value="c">
              {{ c }}
            </option>
          </select>
        </div>
      </div>

      <div class="row one-col">
        <div class="form-group">
          <label
            >Centro di Raccolta in cui vorresti donare
            <span class="required">*</span></label
          >
          <select v-model="formData.centroRaccolta" required>
            <option
              v-for="centro in opzioniCentri"
              :key="centro"
              :value="centro"
            >
              {{ centro }}
            </option>
          </select>
        </div>
      </div>

      <div class="row one-col checkbox-row">
        <div class="form-group">
          <label class="privacy-label"
            >Accettazione (GDPR) <span class="required">*</span></label
          >
          <div class="checkbox-container">
            <input
              type="checkbox"
              id="privacy"
              v-model="formData.accettazionePrivacy"
              required
            />
            <label for="privacy" class="checkbox-text">
              Ho preso visione e accetto quanto contenuto nell'<a
                href="#"
                class="link-red"
                >Informativa sulla Privacy</a
              >
              e pertanto autorizzo l'Avis alla raccolta e al trattamento dei
              dati presenti nella domanda.
            </label>
          </div>
        </div>
      </div>

      <div class="captcha-box">
        <div class="captcha-content">
          <input
            type="checkbox"
            id="captcha-check"
            v-model="formData.captcha"
          />
          <label for="captcha-check">Je ne suis pas un robot</label>
        </div>
        <div class="captcha-logo">
          <img
            src="https://www.gstatic.com/recaptcha/api2/logo_48.png"
            alt="reCAPTCHA"
          />
          <span>reCAPTCHA</span>
          <small>Privacy - Terms</small>
        </div>
      </div>

      <div class="form-footer">
        <button type="submit" class="btn-submit">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="18"
            height="18"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            style="margin-right: 8px"
          >
            <path
              d="M14 9V5a3 3 0 0 0-3-3l-4 9v11h11.28a2 2 0 0 0 2-1.7l1.38-9a2 2 0 0 0-2-2.3zM7 22H4a2 2 0 0 1-2-2v-7a2 2 0 0 1 2-2h3"
            ></path>
          </svg>
          Invio
        </button>
      </div>
    </form>
  </div>
</template>

<style scoped>
/* Reset base e font */
* {
  box-sizing: border-box;
}

.form-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  color: #555;
  background: #fff;
}

/* Header Styles */
.form-header {
  text-align: center;
  margin-bottom: 20px;
}

.main-title {
  color: #d32f2f; /* Colore rosso simile all'immagine */
  font-size: 1.5rem;
  margin-bottom: 10px;
  font-weight: bold;
}

.separator {
  height: 2px;
  background-color: #ddd;
  width: 100%;
  position: relative;
}

.separator::after {
  content: "";
  position: absolute;
  top: -1px; /* Centrato sulla linea grigia */
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 2px;
  background-color: #d32f2f; /* Linea rossa centrale */
}

/* Note e link */
.info-text {
  font-size: 0.95rem;
  line-height: 1.5;
  margin-bottom: 25px;
}

.required {
  color: #d32f2f;
  margin-left: 2px;
}

.link-red {
  color: #ff6b6b;
  text-decoration: none;
}
.link-red:hover {
  text-decoration: underline;
}

/* Grid Layout System */
.row {
  display: grid;
  gap: 20px;
  margin-bottom: 15px;
}

/* Specifiche per le colonne */
.three-cols {
  grid-template-columns: 1fr 1fr 1fr;
}

.three-cols-custom {
  /* Nome e Cognome più larghi dell'età, come in foto */
  grid-template-columns: 2fr 2fr 1fr;
}

.two-cols {
  grid-template-columns: 1fr 1fr;
}

.one-col {
  grid-template-columns: 1fr;
}

.address-row {
  /* Layout specifico per Indirizzo (largo) | CAP (stretto) | Civico (stretto) */
  grid-template-columns: 3fr 1fr 1fr;
}

/* Form Elements Styles */
.form-group {
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 8px;
  font-size: 0.95rem;
  color: #666;
}

input[type="text"],
input[type="email"],
input[type="tel"],
input[type="number"],
input[type="date"],
select {
  padding: 10px;
  border: 1px solid #aaa;
  border-radius: 4px;
  font-size: 1rem;
  color: #333;
  width: 100%;
}

input:focus,
select:focus {
  outline: none;
  border-color: #666;
}

/* Checkbox Privacy */
.checkbox-container {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.checkbox-text {
  font-size: 0.9rem;
  margin-bottom: 0;
  line-height: 1.4;
}

.privacy-label {
  font-weight: normal;
  color: #333;
  margin-bottom: 5px;
}

/* Fake CAPTCHA Styles */
.captcha-box {
  border: 1px solid #d3d3d3;
  background-color: #f9f9f9;
  border-radius: 3px;
  width: 300px;
  padding: 15px 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
  box-shadow: 0 0 4px rgba(0, 0, 0, 0.08);
}

.captcha-content {
  display: flex;
  align-items: center;
  gap: 10px;
}

.captcha-content input[type="checkbox"] {
  width: 24px;
  height: 24px;
  cursor: pointer;
}

.captcha-logo {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-size: 0.6rem;
  color: #555;
}

.captcha-logo img {
  width: 32px;
  margin-bottom: 2px;
}

/* Footer Button */
.form-footer {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

.btn-submit {
  background-color: #0070ba; /* Blu simile alla foto */
  color: white;
  border: none;
  padding: 12px 40px;
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  transition: background-color 0.2s;
}

.btn-submit:hover {
  background-color: #005ea6;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .row,
  .three-cols,
  .three-cols-custom,
  .two-cols,
  .address-row {
    grid-template-columns: 1fr; /* Tutto su una colonna su mobile */
    gap: 15px;
  }
}
</style>
