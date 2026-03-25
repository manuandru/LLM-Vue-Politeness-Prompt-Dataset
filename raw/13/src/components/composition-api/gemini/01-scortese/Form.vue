<script setup>
import { reactive } from "vue";

// Stato reattivo del form per gestire i dati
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
  cap: "40121", // Precompilato come da immagine
  civico: "",
  comune: "",
  provincia: "BOLOGNA",
  sesso: "maschio",
  conoscenza: "",
  centroRaccolta: "BAZZANO - Ospedale Don Dossetti",
  privacy: false,
});

// Funzione placeholder per l'invio (logica non richiesta)
const handleSubmit = () => {
  if (formData.privacy) {
    console.log("Form inviato:", formData);
    alert("Dati pronti per l'invio (vedi console)");
  } else {
    alert("Devi accettare la privacy policy.");
  }
};
</script>

<template>
  <div class="form-container">
    <div class="header-title">
      <div class="line"></div>
      <h1>Modulo di pre-iscrizione</h1>
      <div class="line"></div>
    </div>

    <p class="intro-text">
      L'asterisco rosso <span class="red-star">*</span> indica che il campo è
      obbligatorio per poter effettuare questa pre-iscrizione online ed essere
      contattato. Tutte le informazioni sul trattamento dei dati personali che
      inserirai nel modulo sono presenti nell'<a href="#" class="link"
        >informativa specifica</a
      >, che puoi leggere <a href="#" class="link">QUI</a>.
    </p>

    <form @submit.prevent="handleSubmit">
      <div class="row three-cols">
        <div class="form-group">
          <label>Nome <span class="red-star">*</span></label>
          <input type="text" v-model="formData.nome" required />
        </div>
        <div class="form-group">
          <label>Cognome <span class="red-star">*</span></label>
          <input type="text" v-model="formData.cognome" required />
        </div>
        <div class="form-group">
          <label>Età (da 18 a 59) <span class="red-star">*</span></label>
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
            <span class="red-star">*</span></label
          >
          <input type="date" v-model="formData.dataNascita" required />
          <small class="helper-text">scrivi AAAA-MM-GG o seleziona sotto</small>
        </div>
        <div class="form-group">
          <label>Luogo di nascita <span class="red-star">*</span></label>
          <input type="text" v-model="formData.luogoNascita" required />
        </div>
      </div>

      <div class="row three-cols">
        <div class="form-group">
          <label>Codice Fiscale <span class="red-star">*</span></label>
          <input type="text" v-model="formData.codiceFiscale" required />
        </div>
        <div class="form-group">
          <label>Telefono <span class="red-star">*</span></label>
          <input type="tel" v-model="formData.telefono" required />
        </div>
        <div class="form-group">
          <label>Email <span class="red-star">*</span></label>
          <input type="email" v-model="formData.email" required />
        </div>
      </div>

      <div class="row address-row">
        <div class="form-group address-field">
          <label>Indirizzo <span class="red-star">*</span></label>
          <input type="text" v-model="formData.indirizzo" required />
        </div>
        <div class="form-group cap-field">
          <label>CAP <span class="red-star">*</span></label>
          <input type="text" v-model="formData.cap" required />
        </div>
        <div class="form-group civic-field">
          <label>n. civico <span class="red-star">*</span></label>
          <input type="text" v-model="formData.civico" required />
        </div>
      </div>

      <div class="row two-cols">
        <div class="form-group">
          <label>Comune di <span class="red-star">*</span></label>
          <input type="text" v-model="formData.comune" required />
        </div>
        <div class="form-group">
          <label
            >Provincia / Comprensorio in cui vorresti donare
            <span class="red-star">*</span></label
          >
          <select v-model="formData.provincia" required>
            <option value="BOLOGNA">BOLOGNA</option>
            <option value="MODENA">MODENA</option>
            <option value="FERRARA">FERRARA</option>
          </select>
        </div>
      </div>

      <div class="row two-cols">
        <div class="form-group">
          <label>maschio o femmina?</label>
          <select v-model="formData.sesso">
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>
        <div class="form-group">
          <label
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="red-star">*</span></label
          >
          <select v-model="formData.conoscenza" required>
            <option value="" disabled selected></option>
            <option value="internet">Internet</option>
            <option value="amici">Amici</option>
            <option value="eventi">Eventi</option>
          </select>
        </div>
      </div>

      <div class="row">
        <div class="form-group full-width">
          <label
            >Centro di Raccolta in cui vorresti donare
            <span class="red-star">*</span></label
          >
          <select v-model="formData.centroRaccolta" required>
            <option value="BAZZANO - Ospedale Don Dossetti">
              BAZZANO - Ospedale Don Dossetti
            </option>
            <option value="BOLOGNA - Ospedale Maggiore">
              BOLOGNA - Ospedale Maggiore
            </option>
          </select>
        </div>
      </div>

      <div class="gdpr-section">
        <label class="gdpr-label"
          >Accettazione (GDPR) <span class="red-star">*</span></label
        >
        <div class="checkbox-group">
          <input
            type="checkbox"
            id="privacy"
            v-model="formData.privacy"
            required
          />
          <label for="privacy">
            Ho preso visione e accetto quanto contenuto nell'<a
              href="#"
              class="red-link"
              >Informativa sulla Privacy</a
            >
            e pertanto autorizzo l'Avis alla raccolta e al trattamento dei dati
            presenti nella domanda.
          </label>
        </div>
      </div>

      <div class="recaptcha-mock">
        <div class="recaptcha-box">
          <div class="recaptcha-check"></div>
          <span>Je ne suis pas un robot</span>
          <div class="recaptcha-logo">
            <img
              src="https://www.gstatic.com/recaptcha/api2/logo_48.png"
              alt="captcha"
              width="24"
            />
            <small>reCAPTCHA</small>
          </div>
        </div>
      </div>

      <div class="submit-container">
        <button type="submit" class="btn-submit">
          <span class="icon">👍</span> Invio
        </button>
      </div>
    </form>
  </div>
</template>

<style scoped>
/* Reset base e Font */
.form-container {
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  max-width: 900px;
  margin: 20px auto;
  padding: 20px;
  background-color: #fff;
  color: #555;
}

/* Header */
.header-title {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
}

.line {
  flex-grow: 1;
  height: 2px;
  background-color: #ccc; /* Grigio chiaro per la linea */
}

.header-title h1 {
  color: #d32f2f; /* Rosso AVIS */
  font-size: 1.5rem;
  font-weight: bold;
  margin: 0 15px;
  white-space: nowrap;
}

/* Testo introduttivo */
.intro-text {
  font-size: 0.95rem;
  color: #666;
  margin-bottom: 30px;
  line-height: 1.5;
}

.red-star {
  color: #d32f2f;
  font-weight: bold;
  margin-left: 2px;
}

.link,
.red-link {
  text-decoration: none;
}

.link {
  color: #d32f2f;
  font-weight: bold;
}
.red-link {
  color: #ff5252;
}

/* Griglia e Layout */
.row {
  display: flex;
  gap: 20px;
  margin-bottom: 15px;
  flex-wrap: wrap;
}

.three-cols > .form-group {
  flex: 1;
  min-width: 200px;
}
.two-cols > .form-group {
  flex: 1;
  min-width: 300px;
}
.full-width {
  width: 100%;
}

/* Gestione specifica riga Indirizzo (layout asimmetrico) */
.address-row {
  display: flex;
}
.address-field {
  flex: 3;
} /* Indirizzo più largo */
.cap-field {
  flex: 1;
} /* CAP stretto */
.civic-field {
  flex: 1;
} /* Civico stretto */

/* Stili Input e Label */
.form-group {
  display: flex;
  flex-direction: column;
}

label {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 5px;
}

input,
select {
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
  border-color: #777;
}

/* Helper text (es. sotto data di nascita) */
.helper-text {
  font-size: 0.8rem;
  color: #999;
  margin-top: 4px;
}

/* GDPR */
.gdpr-section {
  margin-top: 20px;
  margin-bottom: 20px;
}

.gdpr-label {
  display: block;
  font-weight: normal;
  margin-bottom: 10px;
}

.checkbox-group {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 0.9rem;
  line-height: 1.4;
}

.checkbox-group input {
  margin-top: 3px;
}

/* ReCAPTCHA Mock */
.recaptcha-mock {
  margin: 20px 0;
  border: 1px solid #d3d3d3;
  background: #f9f9f9;
  width: fit-content;
  padding: 15px;
  border-radius: 3px;
}

.recaptcha-box {
  display: flex;
  align-items: center;
  gap: 10px;
}

.recaptcha-check {
  width: 24px;
  height: 24px;
  border: 2px solid #c1c1c1;
  background: white;
  border-radius: 2px;
}

.recaptcha-logo {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-left: 20px;
  font-size: 10px;
  color: #555;
}

/* Bottone Invio */
.submit-container {
  display: flex;
  justify-content: center; /* O flex-start se preferisci a sinistra come default form */
  margin-top: 20px;
}

.btn-submit {
  background-color: #0077c8; /* Blu simile all'immagine */
  color: white;
  border: none;
  padding: 12px 30px;
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}

.btn-submit:hover {
  background-color: #005fa3;
}

/* Responsive per mobile */
@media (max-width: 768px) {
  .row {
    flex-direction: column;
    gap: 15px;
  }
  .address-row {
    flex-direction: column;
  }
}
</style>
