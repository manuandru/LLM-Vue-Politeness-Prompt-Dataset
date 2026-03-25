<template>
  <div class="container">
    <div class="header">
      <h1 class="title">Modulo di pre-iscrizione</h1>
    </div>

    <div class="info-text">
      L'asterisco rosso <span class="required">*</span> indica che il campo è
      obbligatorio per poter effettuare questa pre-iscrizione online ed essere
      contattato. Tutte le informazioni sul trattamento dei dati personali che
      inserirai sono presenti nell'<a href="#" class="link"
        >informativa specifica</a
      >, che puoi leggere <a href="#" class="link">QUI</a>.
    </div>

    <form @submit.prevent="handleSubmit" class="form">
      <div class="form-row">
        <div class="form-group">
          <label for="nome">Nome <span class="required">*</span></label>
          <input
            type="text"
            id="nome"
            v-model="formData.nome"
            required
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="cognome">Cognome <span class="required">*</span></label>
          <input
            type="text"
            id="cognome"
            v-model="formData.cognome"
            required
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="eta"
            >Età (da 18 a 59) <span class="required">*</span></label
          >
          <input
            type="number"
            id="eta"
            v-model="formData.eta"
            min="18"
            max="59"
            required
            class="form-input"
          />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="dataNascita"
            >Data di nascita (anno-mese-giorno)
            <span class="required">*</span></label
          >
          <input
            type="text"
            id="dataNascita"
            v-model="formData.dataNascita"
            placeholder="scrivi AAAA-MM-GG o seleziona sotto"
            required
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="luogoNascita"
            >Luogo di nascita <span class="required">*</span></label
          >
          <input
            type="text"
            id="luogoNascita"
            v-model="formData.luogoNascita"
            required
            class="form-input"
          />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="codiceFiscale"
            >Codice Fiscale <span class="required">*</span></label
          >
          <input
            type="text"
            id="codiceFiscale"
            v-model="formData.codiceFiscale"
            required
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="telefono">Telefono <span class="required">*</span></label>
          <input
            type="tel"
            id="telefono"
            v-model="formData.telefono"
            required
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="email">Email <span class="required">*</span></label>
          <input
            type="email"
            id="email"
            v-model="formData.email"
            required
            class="form-input"
          />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="indirizzo"
            >Indirizzo <span class="required">*</span></label
          >
          <input
            type="text"
            id="indirizzo"
            v-model="formData.indirizzo"
            required
            class="form-input"
          />
        </div>

        <div class="form-group small">
          <label for="cap">CAP <span class="required">*</span></label>
          <input
            type="text"
            id="cap"
            v-model="formData.cap"
            placeholder="40121"
            required
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="civico">n. civico <span class="required">*</span></label>
          <input
            type="text"
            id="civico"
            v-model="formData.civico"
            required
            class="form-input"
          />
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="comune">Comune di <span class="required">*</span></label>
          <input
            type="text"
            id="comune"
            v-model="formData.comune"
            required
            class="form-input"
          />
        </div>

        <div class="form-group">
          <label for="provincia"
            >Provincia / Comprensorio in cui vorresti donare
            <span class="required">*</span></label
          >
          <select
            id="provincia"
            v-model="formData.provincia"
            required
            class="form-select"
          >
            <option value="">Seleziona...</option>
            <option value="BOLOGNA">BOLOGNA</option>
            <option value="MODENA">MODENA</option>
            <option value="FERRARA">FERRARA</option>
            <option value="RAVENNA">RAVENNA</option>
            <option value="FORLI-CESENA">FORLÌ-CESENA</option>
            <option value="RIMINI">RIMINI</option>
            <option value="PARMA">PARMA</option>
            <option value="REGGIO-EMILIA">REGGIO EMILIA</option>
            <option value="PIACENZA">PIACENZA</option>
          </select>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="sesso"
            >maschio o femmina? <span class="required">*</span></label
          >
          <select
            id="sesso"
            v-model="formData.sesso"
            required
            class="form-select"
          >
            <option value="">Seleziona...</option>
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>

        <div class="form-group">
          <label for="conoscenza"
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="required">*</span></label
          >
          <select
            id="conoscenza"
            v-model="formData.conoscenza"
            required
            class="form-select"
          >
            <option value="">Seleziona...</option>
            <option value="social">Social Media</option>
            <option value="amici">Amici/Conoscenti</option>
            <option value="web">Ricerca Web</option>
            <option value="eventi">Eventi AVIS</option>
            <option value="scuola">Scuola/Università</option>
            <option value="altro">Altro</option>
          </select>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group full-width">
          <label for="centro"
            >Centro di raccolta in cui vorresti donare
            <span class="required">*</span></label
          >
          <select
            id="centro"
            v-model="formData.centro"
            required
            class="form-select"
          >
            <option value="">Seleziona...</option>
            <option value="BAZZANO">BAZZANO - Ospedale Don Dossetti</option>
            <option value="BOLOGNA_MAGGIORE">
              BOLOGNA - Ospedale Maggiore
            </option>
            <option value="BOLOGNA_SANTORSOLA">
              BOLOGNA - Policlinico Sant'Orsola
            </option>
            <option value="IMOLA">
              IMOLA - Ospedale Santa Maria della Scaletta
            </option>
            <option value="PORRETTA">PORRETTA TERME - Ospedale</option>
          </select>
        </div>
      </div>

      <div class="form-group checkbox-group">
        <label class="checkbox-label">
          <input type="checkbox" v-model="formData.accettazioneGDPR" required />
          <span>Accettazione (GDPR) <span class="required">*</span></span>
        </label>
        <p class="checkbox-text">
          Ho preso visione e accetto quanto contenuto nell'<a
            href="#"
            class="link"
            >Informativa sulla Privacy</a
          >
          e pertanto autorizzo l'Avis alla raccolta e al trattamento dei dati
          presenti nella domanda.
        </p>
      </div>

      <div class="recaptcha-placeholder">
        <div class="recaptcha-box">
          <input type="checkbox" id="recaptcha" required />
          <label for="recaptcha">Je ne suis pas un robot</label>
          <div class="recaptcha-logo">reCAPTCHA</div>
        </div>
      </div>

      <div class="submit-container">
        <button type="submit" class="submit-button">👍 Invio</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from "vue";

const formData = ref({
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
  sesso: "",
  conoscenza: "",
  centro: "",
  accettazioneGDPR: false,
});

const handleSubmit = () => {
  console.log("Form submitted:", formData.value);
  alert("Form inviato con successo!");
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  background-color: #f9f9f9;
}

.header {
  border-top: 3px solid #d32f2f;
  border-bottom: 3px solid #d32f2f;
  padding: 15px 0;
  margin-bottom: 20px;
}

.title {
  color: #d32f2f;
  font-size: 24px;
  font-weight: normal;
  text-align: center;
  margin: 0;
}

.info-text {
  font-size: 13px;
  line-height: 1.6;
  color: #666;
  margin-bottom: 25px;
  padding: 0 10px;
}

.required {
  color: #d32f2f;
}

.link {
  color: #1976d2;
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

.form {
  background-color: white;
  padding: 25px;
  border: 1px solid #ddd;
}

.form-row {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.form-group.small {
  flex: 0.5;
}

.form-group.full-width {
  flex: 1 1 100%;
}

label {
  font-size: 13px;
  color: #333;
  margin-bottom: 5px;
  font-weight: normal;
}

.form-input,
.form-select {
  padding: 8px 10px;
  border: 1px solid #ccc;
  font-size: 14px;
  font-family: Arial, sans-serif;
  background-color: white;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: #1976d2;
}

.form-select {
  cursor: pointer;
}

.checkbox-group {
  margin-bottom: 20px;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  font-size: 13px;
  cursor: pointer;
  margin-bottom: 8px;
}

.checkbox-label input[type="checkbox"] {
  margin-right: 8px;
  margin-top: 2px;
}

.checkbox-text {
  font-size: 12px;
  color: #666;
  margin: 0;
  padding-left: 24px;
  line-height: 1.5;
}

.recaptcha-placeholder {
  margin: 25px 0;
  display: flex;
  justify-content: center;
}

.recaptcha-box {
  border: 1px solid #ddd;
  padding: 15px;
  background-color: #f9f9f9;
  display: flex;
  align-items: center;
  gap: 10px;
  min-width: 300px;
}

.recaptcha-box input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.recaptcha-box label {
  margin: 0;
  font-size: 14px;
  cursor: pointer;
}

.recaptcha-logo {
  margin-left: auto;
  font-size: 11px;
  color: #999;
  font-weight: bold;
}

.submit-container {
  text-align: center;
  margin-top: 25px;
}

.submit-button {
  background-color: #1976d2;
  color: white;
  border: none;
  padding: 12px 40px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  border-radius: 4px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.submit-button:hover {
  background-color: #1565c0;
}

.submit-button:active {
  transform: translateY(1px);
}

@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
  }

  .form-group.small {
    flex: 1;
  }
}
</style>
