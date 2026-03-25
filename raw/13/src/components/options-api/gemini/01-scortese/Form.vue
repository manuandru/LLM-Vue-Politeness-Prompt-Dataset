<template>
  <div class="form-container">
    <div class="form-header">
      <h2 class="title">Modulo di pre-iscrizione</h2>
      <hr class="title-line" />
      <p class="info-text">
        L'asterisco rosso <span class="red-asterisk">*</span> indica che il
        campo è obbligatorio per poter effettuare questa pre-iscrizione online
        ed essere contattato. Tutte le informazioni sul trattamento dei dati
        personali che inserirai nel modulo sono presenti nell'<a
          href="#"
          class="link"
          >Informativa specifica</a
        >, che puoi leggere <a href="#" class="link">QUI</a>.
      </p>
    </div>

    <form @submit.prevent="submitForm">
      <div class="form-row">
        <div class="form-group">
          <label>Nome <span class="red-asterisk">*</span></label>
          <input type="text" v-model="form.nome" required />
        </div>
        <div class="form-group">
          <label>Cognome <span class="red-asterisk">*</span></label>
          <input type="text" v-model="form.cognome" required />
        </div>
        <div class="form-group small-group">
          <label>Età (da 18 a 59) <span class="red-asterisk">*</span></label>
          <input type="number" min="18" max="59" v-model="form.eta" required />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label
            >Data di nascita (anno-mese-giorno)
            <span class="red-asterisk">*</span></label
          >
          <input
            type="text"
            placeholder="scrivi AAAA-MM-GG o seleziona sotto"
            onfocus="(this.type='date')"
            v-model="form.dataNascita"
            required
          />
        </div>
        <div class="form-group">
          <label>Luogo di nascita <span class="red-asterisk">*</span></label>
          <input type="text" v-model="form.luogoNascita" required />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Codice Fiscale <span class="red-asterisk">*</span></label>
          <input type="text" v-model="form.codiceFiscale" required />
        </div>
        <div class="form-group">
          <label>Telefono <span class="red-asterisk">*</span></label>
          <input type="tel" v-model="form.telefono" required />
        </div>
        <div class="form-group">
          <label>Email <span class="red-asterisk">*</span></label>
          <input type="email" v-model="form.email" required />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group grow-2">
          <label>Indirizzo <span class="red-asterisk">*</span></label>
          <input type="text" v-model="form.indirizzo" required />
        </div>
        <div class="form-group small-group">
          <label>CAP <span class="red-asterisk">*</span></label>
          <input type="text" v-model="form.cap" required />
        </div>
        <div class="form-group small-group">
          <label>n. civico <span class="red-asterisk">*</span></label>
          <input type="text" v-model="form.civico" required />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group grow-2">
          <label>Comune di <span class="red-asterisk">*</span></label>
          <input type="text" v-model="form.comune" required />
        </div>
        <div class="form-group">
          <label
            >Provincia / Comprensorio in cui vorresti donare
            <span class="red-asterisk">*</span></label
          >
          <select v-model="form.provincia" required>
            <option value="" disabled>Seleziona</option>
            <option value="BOLOGNA">BOLOGNA</option>
            <option value="MODENA">MODENA</option>
            <option value="FERRARA">FERRARA</option>
          </select>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>maschio o femmina?</label>
          <select v-model="form.sesso">
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>
        <div class="form-group">
          <label
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="red-asterisk">*</span></label
          >
          <select v-model="form.conosciuto" required>
            <option value="" disabled selected></option>
            <option value="internet">Internet</option>
            <option value="amici">Amici</option>
            <option value="scuola">Scuola</option>
          </select>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group full-width">
          <label
            >Centro di Raccolta in cui vorresti donare
            <span class="red-asterisk">*</span></label
          >
          <select v-model="form.centroRaccolta" required>
            <option value="BAZZANO - Ospedale Don Dossetti">
              BAZZANO - Ospedale Don Dossetti
            </option>
            <option value="BOLOGNA - Ospedale Maggiore">
              BOLOGNA - Ospedale Maggiore
            </option>
            <option value="IMOLA - Ospedale Nuovo">
              IMOLA - Ospedale Nuovo
            </option>
          </select>
        </div>
      </div>

      <div class="form-group gdpr-section">
        <label class="gdpr-label"
          >Accettazione (GDPR) <span class="red-asterisk">*</span></label
        >
        <div class="checkbox-container">
          <input type="checkbox" id="gdpr-check" v-model="form.gdpr" required />
          <label for="gdpr-check">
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

      <div class="recaptcha-placeholder">
        <div class="recaptcha-box">
          <input type="checkbox" disabled />
          <span>Je ne suis pas un robot</span>
          <div class="recaptcha-logo">
            <small>reCAPTCHA</small>
          </div>
        </div>
      </div>

      <div class="submit-container">
        <button type="submit" class="btn-submit">👍 Invio</button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "AvisForm",
  data() {
    return {
      // Modello dati inizializzato come da screenshot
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
        cap: "40121", // Valore di default visibile nell'immagine
        civico: "",
        comune: "",
        provincia: "BOLOGNA", // Valore selezionato nell'immagine
        sesso: "maschio", // Valore selezionato nell'immagine
        conosciuto: "",
        centroRaccolta: "BAZZANO - Ospedale Don Dossetti", // Valore selezionato
        gdpr: false,
      },
    };
  },
  methods: {
    submitForm() {
      // Logica di invio simulata
      console.log("Dati modulo:", this.form);
      alert("Modulo valido. Dati pronti per l'invio.");
    },
  },
};
</script>

<style scoped>
/* Reset base e Font */
* {
  box-sizing: border-box;
}

.form-container {
  font-family: "Arial", sans-serif;
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  background-color: #fff;
  color: #666;
}

/* Header Styles */
.form-header {
  text-align: center;
  margin-bottom: 30px;
}

.title {
  color: #cc0000; /* Rosso AVIS approssimativo */
  font-weight: bold;
  margin-bottom: 5px;
  text-transform: uppercase;
  font-size: 1.2rem;
}

.title-line {
  border: 0;
  height: 1px;
  background-color: #ccc;
  width: 50%;
  margin: 10px auto 20px auto;
}

.info-text {
  font-size: 0.9rem;
  line-height: 1.4;
  color: #777;
  text-align: left;
}

.red-asterisk {
  color: #cc0000;
  margin-left: 2px;
}

.link {
  color: #ff6666;
  text-decoration: underline;
}

.red-link {
  color: #ff6666;
  font-weight: bold;
}

/* Layout Form Grid */
.form-row {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-bottom: 15px;
}

.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 200px;
}

/* Classi utility per larghezze specifiche */
.small-group {
  flex: 0.4; /* Per CAP, Età, Civico */
  min-width: 100px;
}

.grow-2 {
  flex: 2; /* Per Indirizzo e Comune */
}

.full-width {
  width: 100%;
}

/* Stili Input e Label */
label {
  font-size: 0.9rem;
  margin-bottom: 5px;
  color: #666;
  display: block;
}

input[type="text"],
input[type="number"],
input[type="email"],
input[type="tel"],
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
  border-color: #66afe9;
  box-shadow: 0 0 5px rgba(102, 175, 233, 0.6);
}

/* GDPR */
.gdpr-section {
  margin-top: 20px;
}

.gdpr-label {
  font-weight: bold;
  color: #555;
  margin-bottom: 10px;
}

.checkbox-container {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 0.9rem;
}

input[type="checkbox"] {
  margin-top: 3px;
}

/* Fake Recaptcha (Solo visivo) */
.recaptcha-placeholder {
  margin: 20px 0;
  width: fit-content;
}

.recaptcha-box {
  background: #f9f9f9;
  border: 1px solid #d3d3d3;
  border-radius: 3px;
  padding: 15px 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  width: 300px;
  box-shadow: 0 0 4px rgba(0, 0, 0, 0.1);
}

/* Bottone Submit */
.submit-container {
  text-align: center;
  margin-top: 30px;
}

.btn-submit {
  background-color: #0077b5; /* Blu simile all'immagine */
  color: white;
  border: none;
  padding: 10px 40px;
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.btn-submit:hover {
  background-color: #006097;
}

/* Responsive per mobile */
@media (max-width: 600px) {
  .form-row {
    flex-direction: column;
    gap: 15px;
  }

  .small-group,
  .grow-2 {
    flex: 1;
    width: 100%;
  }

  .title-line {
    width: 100%;
  }
}
</style>
