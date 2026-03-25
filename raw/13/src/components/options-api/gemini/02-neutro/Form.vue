<template>
  <div class="avis-form-container">
    <div class="form-header">
      <h2 class="title">Modulo di pre-iscrizione</h2>
    </div>

    <p class="info-text">
      L'asterisco rosso <span class="asterisk">*</span> indica che il campo è
      obbligatorio per poter effettuare questa pre-iscrizione online ed essere
      contattato. Tutte le informazioni sul trattamento dei dati personali che
      inserirai nel modulo sono presenti nell'Informativa specifica, che puoi
      leggere <a href="#" class="link">QUI</a>.
    </p>

    <form @submit.prevent="submitForm">
      <div class="row three-cols-top">
        <div class="form-group">
          <label for="nome">Nome <span class="asterisk">*</span></label>
          <input type="text" id="nome" v-model="form.nome" required />
        </div>
        <div class="form-group">
          <label for="cognome">Cognome <span class="asterisk">*</span></label>
          <input type="text" id="cognome" v-model="form.cognome" required />
        </div>
        <div class="form-group small-col">
          <label for="eta"
            >Età (da 18 a 59) <span class="asterisk">*</span></label
          >
          <input
            type="number"
            id="eta"
            v-model="form.eta"
            min="18"
            max="59"
            required
          />
        </div>
      </div>

      <div class="row two-cols">
        <div class="form-group">
          <label for="dataNascita"
            >Data di nascita (anno-mese-giorno)
            <span class="asterisk">*</span></label
          >
          <input
            type="text"
            id="dataNascita"
            v-model="form.dataNascita"
            placeholder="scrivi AAAA-MM-GG o seleziona sotto"
            onfocus="(this.type='date')"
            onblur="(this.type='text')"
            required
          />
        </div>
        <div class="form-group">
          <label for="luogoNascita"
            >Luogo di nascita <span class="asterisk">*</span></label
          >
          <input
            type="text"
            id="luogoNascita"
            v-model="form.luogoNascita"
            required
          />
        </div>
      </div>

      <div class="row three-cols">
        <div class="form-group">
          <label for="cf">Codice Fiscale <span class="asterisk">*</span></label>
          <input type="text" id="cf" v-model="form.codiceFiscale" required />
        </div>
        <div class="form-group">
          <label for="telefono">Telefono <span class="asterisk">*</span></label>
          <input type="tel" id="telefono" v-model="form.telefono" required />
        </div>
        <div class="form-group">
          <label for="email">Email <span class="asterisk">*</span></label>
          <input type="email" id="email" v-model="form.email" required />
        </div>
      </div>

      <div class="row address-row">
        <div class="form-group address-col">
          <label for="indirizzo"
            >Indirizzo <span class="asterisk">*</span></label
          >
          <input type="text" id="indirizzo" v-model="form.indirizzo" required />
        </div>
        <div class="form-group cap-col">
          <label for="cap">CAP <span class="asterisk">*</span></label>
          <input type="text" id="cap" v-model="form.cap" required />
        </div>
        <div class="form-group civico-col">
          <label for="civico">n. civico <span class="asterisk">*</span></label>
          <input type="text" id="civico" v-model="form.civico" required />
        </div>
      </div>

      <div class="row two-cols">
        <div class="form-group">
          <label for="comune">Comune di <span class="asterisk">*</span></label>
          <input type="text" id="comune" v-model="form.comune" required />
        </div>
        <div class="form-group">
          <label for="provincia"
            >Provincia / Comprensorio in cui vorresti donare
            <span class="asterisk">*</span></label
          >
          <select id="provincia" v-model="form.provincia" required>
            <option value="BOLOGNA">BOLOGNA</option>
            <option value="MODENA">MODENA</option>
            <option value="FERRARA">FERRARA</option>
          </select>
        </div>
      </div>

      <div class="row two-cols">
        <div class="form-group">
          <label for="sesso">maschio o femmina?</label>
          <select id="sesso" v-model="form.sesso">
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>
        <div class="form-group">
          <label for="conosciuto"
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="asterisk">*</span></label
          >
          <select id="conosciuto" v-model="form.comeConosciuto" required>
            <option value="" disabled selected></option>
            <option value="web">Web</option>
            <option value="amici">Amici</option>
            <option value="evento">Evento</option>
          </select>
        </div>
      </div>

      <div class="row">
        <div class="form-group full-width">
          <label for="centro"
            >Centro di Raccolta in cui vorresti donare
            <span class="asterisk">*</span></label
          >
          <select id="centro" v-model="form.centroRaccolta" required>
            <option value="BAZZANO - Ospedale Don Dossetti">
              BAZZANO - Ospedale Don Dossetti
            </option>
            <option value="BOLOGNA - Ospedale Maggiore">
              BOLOGNA - Ospedale Maggiore
            </option>
          </select>
        </div>
      </div>

      <div class="row gdpr-row">
        <label class="gdpr-label"
          >Accettazione (GDPR) <span class="asterisk">*</span></label
        >
        <div class="checkbox-container">
          <input
            type="checkbox"
            id="privacy"
            v-model="form.privacyAccepted"
            required
          />
          <label for="privacy" class="privacy-text">
            Ho preso visione e accetto quanto contenuto nell'<a
              href="#"
              class="link red-link"
              >Informativa sulla Privacy</a
            >
            e pertanto autorizzo l'Avis alla raccolta e al trattamento dei dati
            presenti nella domanda.
          </label>
        </div>
      </div>

      <div class="captcha-mock">
        <div class="captcha-box">
          <input type="checkbox" disabled />
          <span>Je ne suis pas un robot</span>
        </div>
        <div class="captcha-logo">
          <img
            src="https://www.gstatic.com/recaptcha/api2/logo_48.png"
            alt="reCAPTCHA logo"
            width="32"
          />
          <small>reCAPTCHA</small>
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

<script>
export default {
  name: "AvisPreRegistrationForm",
  data() {
    return {
      // Modello dati inizializzato (Opzionale: valori predefiniti come da foto)
      form: {
        nome: "",
        cognome: "",
        eta: "",
        dataNascita: "",
        luogoNascita: "",
        codiceFiscale: "",
        telefono: "",
        email: "",
        indirizzo: "",
        cap: "40121", // Valore presente nella foto
        civico: "",
        comune: "",
        provincia: "BOLOGNA", // Valore preselezionato nella foto
        sesso: "maschio", // Valore preselezionato nella foto
        comeConosciuto: "",
        centroRaccolta: "BAZZANO - Ospedale Don Dossetti", // Valore preselezionato
        privacyAccepted: false,
      },
    };
  },
  methods: {
    submitForm() {
      // Logica di invio non richiesta, solo log per debug
      console.log("Form submitted:", this.form);
      alert("Modulo validato (Struttura Only)");
    },
  },
};
</script>

<style scoped>
/* Reset base e Font */
.avis-form-container {
  max-width: 900px;
  margin: 0 auto;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  color: #555;
  background: #fff;
  padding: 20px;
}

/* Stili Header */
.form-header {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
}

.title {
  color: #cc0000; /* Rosso AVIS */
  font-weight: bold;
  text-transform: uppercase;
  font-size: 1.2rem;
  position: relative;
  display: inline-block;
  padding: 0 15px;
}

/* Linee laterali al titolo */
.title::before,
.title::after {
  content: "";
  position: absolute;
  top: 50%;
  width: 50px;
  height: 2px;
  background-color: #cc0000;
}

.title::before {
  left: -60px;
}

.title::after {
  right: -60px;
}

.info-text {
  font-size: 0.9rem;
  margin-bottom: 25px;
  line-height: 1.5;
}

.asterisk {
  color: red;
  font-weight: bold;
}

.link {
  color: #cc0000;
  text-decoration: underline;
}

/* Layout Griglia/Flex */
.row {
  display: flex;
  gap: 20px;
  margin-bottom: 15px;
  flex-wrap: wrap;
}

.form-group {
  display: flex;
  flex-direction: column;
  flex: 1;
}

label {
  font-size: 0.95rem;
  margin-bottom: 5px;
  color: #666;
}

input,
select {
  padding: 8px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  color: #333;
  width: 100%;
  box-sizing: border-box; /* Importante per width 100% */
}

input:focus,
select:focus {
  outline: none;
  border-color: #66afe9;
  box-shadow: 0 0 5px rgba(102, 175, 233, 0.6);
}

/* Gestione colonne specifiche */
.three-cols-top > .form-group {
  flex: 1;
}
.three-cols-top > .small-col {
  flex: 0 0 15%; /* Colonna età più piccola */
  min-width: 120px;
}

.address-row {
  align-items: flex-end;
}
.address-col {
  flex: 3; /* Indirizzo largo */
}
.cap-col {
  flex: 1;
}
.civico-col {
  flex: 1;
}

/* Stili specifici GDPR */
.gdpr-row {
  flex-direction: column;
  gap: 10px;
  margin-top: 20px;
}

.checkbox-container {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.checkbox-container input {
  width: auto;
  margin-top: 5px;
}

.privacy-text {
  font-size: 0.9rem;
  line-height: 1.4;
}

.red-link {
  color: #ff6666; /* Un rosso più chiaro come nell'immagine per il link privacy */
}

/* Mock Captcha */
.captcha-mock {
  width: 250px;
  background: #f9f9f9;
  border: 1px solid #d3d3d3;
  border-radius: 3px;
  padding: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  box-shadow: 0 0 4px rgba(0, 0, 0, 0.08);
}

.captcha-box {
  display: flex;
  align-items: center;
  gap: 10px;
}

.captcha-logo {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-size: 10px;
  color: #555;
}

/* Bottone Invio */
.submit-container {
  text-align: center;
}

.btn-submit {
  background-color: #0073b1; /* Blu simile alla foto */
  color: white;
  border: none;
  padding: 10px 40px;
  font-size: 1.1rem;
  border-radius: 4px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-weight: bold;
}

.btn-submit:hover {
  background-color: #005f93;
}

/* Media Query per Mobile */
@media (max-width: 768px) {
  .row {
    flex-direction: column;
    gap: 15px;
  }

  .title::before,
  .title::after {
    display: none;
  }
}
</style>
