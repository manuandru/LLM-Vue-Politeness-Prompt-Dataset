<template>
  <div class="avis-form-container">
    <header class="form-header">
      <h2 class="title">Modulo di pre-iscrizione</h2>
      <hr class="header-line" />
      <p class="description">
        L'asterisco rosso <span class="required-mark">*</span> indica che il
        campo è obbligatorio per poter effettuare questa pre-iscrizione online
        ed essere contattato. Tutte le informazioni sul trattamento dei dati
        personali che inserirai nel modulo sono presenti nell'<a
          href="#"
          class="link"
          >Informativa specifica</a
        >, che puoi leggere <a href="#" class="link">QUI</a>.
      </p>
    </header>

    <form @submit.prevent="submitForm">
      <div class="form-row">
        <div class="form-group flex-2">
          <label>Nome <span class="required-mark">*</span></label>
          <input type="text" v-model="form.nome" required />
        </div>
        <div class="form-group flex-2">
          <label>Cognome <span class="required-mark">*</span></label>
          <input type="text" v-model="form.cognome" required />
        </div>
        <div class="form-group flex-1">
          <label>Età (da 18 a 59) <span class="required-mark">*</span></label>
          <input type="number" v-model="form.eta" min="18" max="59" required />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group flex-1">
          <label
            >Data di nascita (anno-mese-giorno)
            <span class="required-mark">*</span></label
          >
          <input
            type="text"
            v-model="form.dataNascita"
            placeholder="scrivi AAAA-MM-GG o seleziona sotto"
            required
          />
        </div>
        <div class="form-group flex-2">
          <label>Luogo di nascita <span class="required-mark">*</span></label>
          <input type="text" v-model="form.luogoNascita" required />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Codice Fiscale <span class="required-mark">*</span></label>
          <input type="text" v-model="form.codiceFiscale" required />
        </div>
        <div class="form-group">
          <label>Telefono <span class="required-mark">*</span></label>
          <input type="tel" v-model="form.telefono" required />
        </div>
        <div class="form-group">
          <label>Email <span class="required-mark">*</span></label>
          <input type="email" v-model="form.email" required />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group flex-3">
          <label>Indirizzo <span class="required-mark">*</span></label>
          <input type="text" v-model="form.indirizzo" required />
        </div>
        <div class="form-group flex-1">
          <label>CAP <span class="required-mark">*</span></label>
          <input type="text" v-model="form.cap" required />
        </div>
        <div class="form-group flex-1">
          <label>n. civico <span class="required-mark">*</span></label>
          <input type="text" v-model="form.civico" required />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group flex-1">
          <label>Comune di <span class="required-mark">*</span></label>
          <input type="text" v-model="form.comune" required />
        </div>
        <div class="form-group flex-1">
          <label
            >Provincia / Comprensorio in cui vorresti donare
            <span class="required-mark">*</span></label
          >
          <select v-model="form.provincia" required>
            <option value="BOLOGNA">BOLOGNA</option>
            <option value="MODENA">MODENA</option>
            <option value="FERRARA">FERRARA</option>
          </select>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group flex-1">
          <label>maschio o femmina?</label>
          <select v-model="form.sesso">
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>
        <div class="form-group flex-1">
          <label
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="required-mark">*</span></label
          >
          <select v-model="form.conosciuto" required>
            <option value="" disabled selected></option>
            <option value="social">Social Media</option>
            <option value="amici">Amici/Parenti</option>
            <option value="evento">Evento</option>
          </select>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group full-width">
          <label
            >Centro di Raccolta in cui vorresti donare
            <span class="required-mark">*</span></label
          >
          <select v-model="form.centroRaccolta" required>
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
          >Accettazione (GDPR) <span class="required-mark">*</span></label
        >
        <div class="checkbox-wrapper">
          <input
            type="checkbox"
            id="gdpr"
            v-model="form.accettazioneGDPR"
            required
          />
          <label for="gdpr" class="checkbox-text">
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

      <div class="captcha-container">
        <div class="captcha-box">
          <div class="captcha-check">
            <input type="checkbox" disabled />
            <span>Je ne suis pas un robot</span>
          </div>
          <div class="captcha-logo">
            <img
              src="https://www.gstatic.com/recaptcha/api2/logo_48.png"
              alt="reCAPTCHA logo"
              width="24"
            />
            <span class="captcha-terms">reCAPTCHA<br />Privacy - Terms</span>
          </div>
        </div>
      </div>

      <div class="submit-container">
        <button type="submit" class="btn-submit">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="16"
            height="16"
            fill="currentColor"
            viewBox="0 0 16 16"
            style="margin-right: 8px"
          >
            <path
              d="M6.956 1.745C7.021.81 7.908.087 8.864.325l.261.066c.463.116.874.456 1.012.965.22.816.533 2.511.062 4.51a9.84 9.84 0 0 1 .443-.051c.713-.065 1.669-.072 2.516.21.518.173.994.681 1.2 1.273.184.532.16 1.162-.234 1.733.058.119.103.242.138.363.077.27.113.567.113.856 0 .289-.036.586-.113.856-.039.135-.09.273-.16.404.169.387.107.819-.003 1.148a3.163 3.163 0 0 1-.488.901c.054.152.076.312.076.465 0 .305-.089.625-.253.912C13.1 15.522 12.437 16 11.5 16H8c-.605 0-1.07-.081-1.466-.218a4.82 4.82 0 0 1-.97-.484l-.048-.03c-.504-.307-.999-.609-2.068-.722C2.682 14.464 2 13.846 2 13V9c0-.85.685-1.432 1.357-1.615.849-.232 1.574-.787 2.132-1.41.56-.627.914-1.28 1.039-1.639.199-.575.356-1.539.428-2.59z"
            />
          </svg>
          Invio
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
      // Inizializzazione dello stato del form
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
        cap: "40121", // Valore predefinito come da immagine
        civico: "",
        comune: "",
        provincia: "BOLOGNA", // Valore predefinito come da immagine
        sesso: "maschio", // Valore predefinito come da immagine
        conosciuto: "",
        centroRaccolta: "BAZZANO - Ospedale Don Dossetti", // Valore predefinito
        accettazioneGDPR: false,
      },
    };
  },
  methods: {
    submitForm() {
      // Logica simulata di invio
      console.log("Modulo inviato con i dati:", this.form);
      alert(
        "Validazione superata. Dati pronti per l'invio (logica backend non inclusa)."
      );
    },
  },
};
</script>

<style scoped>
/* Reset base per il componente */
* {
  box-sizing: border-box;
}

.avis-form-container {
  font-family: "Helvetica Neue", Arial, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  background-color: #fff;
  color: #333;
}

/* Stili Header */
.form-header {
  text-align: center;
  margin-bottom: 30px;
}

.title {
  color: #d32f2f; /* Rosso AVIS approssimativo */
  font-size: 1.5rem;
  font-weight: bold;
  margin-bottom: 5px;
  position: relative;
  display: inline-block;
  background-color: #fff;
  padding: 0 15px;
  z-index: 1;
}

.header-line {
  border: 0;
  border-top: 2px solid #aaa;
  margin-top: -15px; /* Sovrapposizione per effetto titolo centrato su riga */
  margin-bottom: 20px;
  z-index: 0;
}

.description {
  font-size: 0.9rem;
  color: #777;
  line-height: 1.4;
  text-align: left;
}

.required-mark {
  color: #d32f2f;
  margin-left: 2px;
}

.link {
  color: inherit;
  text-decoration: underline;
}

.red-link {
  color: #d32f2f;
}

/* Layout Form */
.form-row {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  margin-bottom: 15px;
}

.form-group {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-width: 200px; /* Previene schiacciamento su mobile */
}

/* Classi di utilità per larghezze relative */
.flex-1 {
  flex: 1;
}
.flex-2 {
  flex: 2;
}
.flex-3 {
  flex: 3;
}
.full-width {
  flex: 100%;
}

label {
  font-size: 0.95rem;
  color: #666;
  margin-bottom: 5px;
  text-align: left;
}

input,
select {
  padding: 8px 10px;
  font-size: 1rem;
  border: 1px solid #aaa;
  border-radius: 4px;
  color: #444;
  background-color: #fff;
}

input:focus,
select:focus {
  outline: none;
  border-color: #0277bd;
  box-shadow: 0 0 3px rgba(2, 119, 189, 0.3);
}

/* GDPR e Checkbox */
.gdpr-section {
  margin-top: 25px;
  margin-bottom: 20px;
}

.gdpr-label {
  display: block;
  font-weight: bold;
  color: #555;
  margin-bottom: 5px;
}

.checkbox-wrapper {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.checkbox-text {
  font-size: 0.9rem;
  margin: 0;
  line-height: 1.4;
}

/* Fake Captcha Styling */
.captcha-container {
  margin-bottom: 25px;
}

.captcha-box {
  width: 300px;
  height: 74px;
  background-color: #f9f9f9;
  border: 1px solid #d3d3d3;
  border-radius: 3px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 12px;
  box-shadow: 0 0 4px 1px rgba(0, 0, 0, 0.08);
}

.captcha-check {
  display: flex;
  align-items: center;
  gap: 12px;
}

.captcha-check span {
  font-family: Roboto, Arial, sans-serif;
  font-size: 14px;
  color: #000;
}

.captcha-logo {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.captcha-terms {
  font-size: 10px;
  color: #555;
  margin-top: 2px;
  line-height: 1;
}

/* Pulsante */
.submit-container {
  text-align: center;
}

.btn-submit {
  background-color: #006eb6; /* Blu simile all'immagine */
  color: white;
  border: none;
  padding: 10px 40px;
  font-size: 1.1rem;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  transition: background-color 0.2s;
}

.btn-submit:hover {
  background-color: #005a96;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
    gap: 10px;
  }

  .form-group {
    width: 100%;
  }
}
</style>
