<template>
  <div class="form-container">
    <div class="form-header">
      <h2 class="form-title">Modulo di pre-iscrizione</h2>
      <p class="form-note">
        L'asterisco rosso <span class="required">*</span> indica che il campo è
        obbligatorio per poter effettuare questa pre-iscrizione online ed essere
        contattato. Tutte le informazioni sul trattamento dei dati personali che
        inserirà sono presenti nell'<a href="#">informativa specifica</a>, che
        può leggere <a href="#">QUI</a>.
      </p>
    </div>

    <form class="registration-form" @submit.prevent="handleSubmit">
      <!-- Prima riga: Nome, Cognome, Età -->
      <div class="form-row">
        <div class="form-group">
          <label for="nome">Nome <span class="required">*</span></label>
          <input type="text" id="nome" v-model="formData.nome" required />
        </div>
        <div class="form-group">
          <label for="cognome">Cognome <span class="required">*</span></label>
          <input type="text" id="cognome" v-model="formData.cognome" required />
        </div>
        <div class="form-group">
          <label for="eta"
            >Età (da 18 a 65) <span class="required">*</span></label
          >
          <input
            type="number"
            id="eta"
            v-model="formData.eta"
            min="18"
            max="65"
            required
          />
        </div>
      </div>

      <!-- Seconda riga: Data di nascita, Luogo di nascita -->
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
            placeholder="Iscrivi AAAA-MM-GG e seleziona sotto"
            required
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
          />
        </div>
      </div>

      <!-- Terza riga: Codice Fiscale, Telefono, Email -->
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
          />
        </div>
        <div class="form-group">
          <label for="telefono">Telefono <span class="required">*</span></label>
          <input
            type="tel"
            id="telefono"
            v-model="formData.telefono"
            required
          />
        </div>
        <div class="form-group">
          <label for="email">Email <span class="required">*</span></label>
          <input type="email" id="email" v-model="formData.email" required />
        </div>
      </div>

      <!-- Quarta riga: Indirizzo, CAP, N. civico -->
      <div class="form-row">
        <div class="form-group form-group-wide">
          <label for="indirizzo"
            >Indirizzo <span class="required">*</span></label
          >
          <input
            type="text"
            id="indirizzo"
            v-model="formData.indirizzo"
            required
          />
        </div>
        <div class="form-group">
          <label for="cap">CAP <span class="required">*</span></label>
          <input
            type="text"
            id="cap"
            v-model="formData.cap"
            placeholder="40121"
            required
          />
        </div>
        <div class="form-group">
          <label for="civico">n. civico <span class="required">*</span></label>
          <input type="text" id="civico" v-model="formData.civico" required />
        </div>
      </div>

      <!-- Quinta riga: Comune, Provincia -->
      <div class="form-row">
        <div class="form-group">
          <label for="comune">Comune di <span class="required">*</span></label>
          <input type="text" id="comune" v-model="formData.comune" required />
        </div>
        <div class="form-group">
          <label for="provincia"
            >Provincia / Comprensorio in cui vorresti donare
            <span class="required">*</span></label
          >
          <select id="provincia" v-model="formData.provincia" required>
            <option value="">Seleziona...</option>
            <option value="BOLOGNA">BOLOGNA</option>
            <option value="MODENA">MODENA</option>
            <option value="FERRARA">FERRARA</option>
            <option value="RAVENNA">RAVENNA</option>
            <option value="RIMINI">RIMINI</option>
          </select>
        </div>
      </div>

      <!-- Sesta riga: Sesso, Come ci hai conosciuto -->
      <div class="form-row">
        <div class="form-group">
          <label for="sesso"
            >maschio o femmina? <span class="required">*</span></label
          >
          <select id="sesso" v-model="formData.sesso" required>
            <option value="">Seleziona...</option>
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>
        <div class="form-group">
          <label for="conosciuto"
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="required">*</span></label
          >
          <select id="conosciuto" v-model="formData.conosciuto" required>
            <option value="">Seleziona...</option>
            <option value="internet">Internet</option>
            <option value="social">Social Media</option>
            <option value="amici">Amici/Familiari</option>
            <option value="scuola">Scuola/Università</option>
            <option value="altro">Altro</option>
          </select>
        </div>
      </div>

      <!-- Centro di raccolta -->
      <div class="form-row">
        <div class="form-group form-group-full">
          <label for="centro"
            >Centro di Raccolta in cui vorresti donare
            <span class="required">*</span></label
          >
          <select id="centro" v-model="formData.centro" required>
            <option value="">Seleziona...</option>
            <option value="BAZZANO">BAZZANO - Ospedale Don Dossetti</option>
            <option value="BOLOGNA_MAGGIORE">
              BOLOGNA - Ospedale Maggiore
            </option>
            <option value="IMOLA">
              IMOLA - Ospedale Santa Maria della Scaletta
            </option>
          </select>
        </div>
      </div>

      <!-- Accettazione GDPR -->
      <div class="form-group form-group-full">
        <label class="checkbox-label">
          <input type="checkbox" v-model="formData.accettazioneGDPR" required />
          Accettazione (GDPR) <span class="required">*</span>
        </label>
        <p class="gdpr-note">
          Ho preso visione e accetto quanto contenuto nell'<a href="#"
            >Informativa sulla Privacy</a
          >
          e pertanto autorizzo l'Avis alla raccolta e al trattamento dei dati
          presenti nella domanda.
        </p>
      </div>

      <!-- reCAPTCHA placeholder -->
      <div class="recaptcha-container">
        <div class="recaptcha-placeholder">
          <input type="checkbox" id="recaptcha" />
          <label for="recaptcha">Je ne suis pas un robot</label>
          <div class="recaptcha-logo">reCAPTCHA</div>
        </div>
      </div>

      <!-- Bottone di invio -->
      <div class="form-actions">
        <button type="submit" class="submit-button">👍 Invio</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive } from "vue";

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
  cap: "",
  civico: "",
  comune: "",
  provincia: "",
  sesso: "",
  conosciuto: "",
  centro: "",
  accettazioneGDPR: false,
});

const handleSubmit = () => {
  // Logica di invio non implementata come richiesto
  console.log("Form data:", formData);
};
</script>

<style scoped>
.form-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.form-header {
  border-top: 2px solid #c41e3a;
  padding-top: 10px;
  margin-bottom: 20px;
}

.form-title {
  color: #c41e3a;
  font-size: 18px;
  margin: 0 0 10px 0;
  text-align: center;
}

.form-note {
  font-size: 13px;
  color: #666;
  line-height: 1.5;
  margin-bottom: 20px;
}

.form-note a {
  color: #0066cc;
  text-decoration: none;
}

.required {
  color: #c41e3a;
}

.registration-form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.form-row {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.form-group {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-width: 200px;
}

.form-group-wide {
  flex: 2;
}

.form-group-full {
  width: 100%;
}

label {
  font-size: 13px;
  color: #333;
  margin-bottom: 5px;
}

input[type="text"],
input[type="number"],
input[type="tel"],
input[type="email"],
select {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 3px;
  font-size: 14px;
  font-family: Arial, sans-serif;
}

input[type="text"]:focus,
input[type="number"]:focus,
input[type="tel"]:focus,
input[type="email"]:focus,
select:focus {
  outline: none;
  border-color: #0066cc;
}

select {
  background-color: white;
  cursor: pointer;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.gdpr-note {
  font-size: 12px;
  color: #666;
  margin-top: 5px;
  padding-left: 26px;
}

.gdpr-note a {
  color: #0066cc;
  text-decoration: none;
}

.recaptcha-container {
  margin: 20px 0;
}

.recaptcha-placeholder {
  border: 1px solid #ccc;
  padding: 15px;
  display: flex;
  align-items: center;
  gap: 10px;
  background-color: #f9f9f9;
  max-width: 300px;
}

.recaptcha-placeholder input[type="checkbox"] {
  width: 20px;
  height: 20px;
}

.recaptcha-logo {
  margin-left: auto;
  font-size: 10px;
  color: #999;
}

.form-actions {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

.submit-button {
  background-color: #0077cc;
  color: white;
  border: none;
  padding: 12px 40px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  border-radius: 3px;
  transition: background-color 0.3s;
}

.submit-button:hover {
  background-color: #005fa3;
}

@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
  }

  .form-group {
    min-width: 100%;
  }
}
</style>
