<template>
  <div class="form-container">
    <h2 class="form-title">Modulo di pre-iscrizione</h2>

    <p class="form-note">
      L'asterisco rosso <span class="required">*</span> indica che il campo è
      obbligatorio per poter effettuare questa pre-iscrizione online ed essere
      contattato. Tutte le informazioni sul trattamento dei dati personali che
      verranno inseriti sono presenti nell'
      <a href="#" class="link">informativa specifica</a>, che puoi leggere
      <a href="#" class="link">QUI</a>.
    </p>

    <form @submit.prevent="handleSubmit" class="form">
      <!-- Nome, Cognome, Età -->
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
            >Età (da 18 a 59) <span class="required">*</span></label
          >
          <input
            type="number"
            id="eta"
            v-model="formData.eta"
            min="18"
            max="59"
            required
          />
        </div>
      </div>

      <!-- Data di nascita, Luogo di nascita -->
      <div class="form-row">
        <div class="form-group">
          <label for="dataNascita"
            >Data di nascita (anno-mese-giorno)
            <span class="required">*</span></label
          >
          <select id="dataNascita" v-model="formData.dataNascita" required>
            <option value="">Scegli AAAA-MM-GG o seleziona sotto</option>
          </select>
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

      <!-- Codice Fiscale, Telefono, Email -->
      <div class="form-row">
        <div class="form-group">
          <label for="codiceFiscale"
            >Codice Fiscale <span class="required">*</span></label
          >
          <input
            type="text"
            id="codiceFiscale"
            v-model="formData.codiceFiscale"
            maxlength="16"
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

      <!-- Indirizzo, CAP, N. civico -->
      <div class="form-row">
        <div class="form-group form-group-large">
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

        <div class="form-group form-group-small">
          <label for="cap">CAP <span class="required">*</span></label>
          <input
            type="text"
            id="cap"
            v-model="formData.cap"
            maxlength="5"
            placeholder="40121"
            required
          />
        </div>

        <div class="form-group form-group-small">
          <label for="civico">N. civico <span class="required">*</span></label>
          <input type="text" id="civico" v-model="formData.civico" required />
        </div>
      </div>

      <!-- Comune, Provincia -->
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
            <option value="">Seleziona</option>
            <option value="BOLOGNA">BOLOGNA</option>
          </select>
        </div>
      </div>

      <!-- Maschio o femmina, Come ci hai conosciuto -->
      <div class="form-row">
        <div class="form-group">
          <label for="genere"
            >maschio o femmina? <span class="required">*</span></label
          >
          <select id="genere" v-model="formData.genere" required>
            <option value="">Seleziona</option>
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>

        <div class="form-group">
          <label for="comeConosciuto"
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="required">*</span></label
          >
          <select
            id="comeConosciuto"
            v-model="formData.comeConosciuto"
            required
          >
            <option value="">Seleziona</option>
            <option value="internet">Internet</option>
            <option value="amici">Amici</option>
            <option value="social">Social media</option>
          </select>
        </div>
      </div>

      <!-- Centro di raccolta -->
      <div class="form-row">
        <div class="form-group form-group-full">
          <label for="centroRaccolta"
            >Centro di Raccolta in cui vorresti donare
            <span class="required">*</span></label
          >
          <select
            id="centroRaccolta"
            v-model="formData.centroRaccolta"
            required
          >
            <option value="">Seleziona</option>
            <option value="BAZZANO - Ospedale Don Dossetti">
              BAZZANO - Ospedale Don Dossetti
            </option>
          </select>
        </div>
      </div>

      <!-- Accettazione GDPR -->
      <div class="form-group checkbox-group">
        <label>Accettazione (GDPR) <span class="required">*</span></label>
        <div class="checkbox-wrapper">
          <input
            type="checkbox"
            id="gdpr"
            v-model="formData.gdprAccettato"
            required
          />
          <label for="gdpr" class="checkbox-label">
            Ho preso visione e accetto quanto contenuto nell'<a
              href="#"
              class="link"
              >Informativa sulla Privacy</a
            >
            e pertanto autorizzo l'Avis alla raccolta e al trattamento dei dati
            presenti nella domanda.
          </label>
        </div>
      </div>

      <!-- reCAPTCHA placeholder -->
      <div class="recaptcha-wrapper">
        <div class="recaptcha-placeholder">
          <input type="checkbox" id="recaptcha" required />
          <label for="recaptcha">Je ne suis pas un robot</label>
        </div>
      </div>

      <!-- Submit button -->
      <div class="form-actions">
        <button type="submit" class="submit-button">👍 Invio</button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "FormPreIscrizione",
  data() {
    return {
      formData: {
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
        genere: "",
        comeConosciuto: "",
        centroRaccolta: "",
        gdprAccettato: false,
      },
    };
  },
  methods: {
    handleSubmit() {
      // Logica di invio non implementata
      console.log("Form data:", this.formData);
    },
  },
};
</script>

<style scoped>
.form-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.form-title {
  color: #e31e24;
  text-align: center;
  font-size: 24px;
  margin-bottom: 20px;
  border-bottom: 2px solid #e31e24;
  padding-bottom: 10px;
}

.form-note {
  font-size: 13px;
  color: #666;
  margin-bottom: 25px;
  line-height: 1.5;
}

.required {
  color: #e31e24;
}

.link {
  color: #0066cc;
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.form-row {
  display: flex;
  gap: 15px;
}

.form-group {
  display: flex;
  flex-direction: column;
  flex: 1;
}

.form-group-large {
  flex: 2;
}

.form-group-small {
  flex: 0.5;
}

.form-group-full {
  flex: 1;
  width: 100%;
}

.form-group label {
  font-size: 13px;
  color: #333;
  margin-bottom: 5px;
}

.form-group input,
.form-group select {
  padding: 8px 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

.form-group input:focus,
.form-group select:focus {
  outline: none;
  border-color: #0066cc;
}

.checkbox-group {
  margin-top: 10px;
}

.checkbox-wrapper {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.checkbox-wrapper input[type="checkbox"] {
  margin-top: 4px;
  flex-shrink: 0;
}

.checkbox-label {
  font-size: 13px;
  color: #333;
  line-height: 1.5;
}

.recaptcha-wrapper {
  margin: 20px 0;
}

.recaptcha-placeholder {
  border: 1px solid #ccc;
  padding: 15px;
  background-color: #f9f9f9;
  display: flex;
  align-items: center;
  gap: 10px;
  border-radius: 4px;
  max-width: 300px;
}

.form-actions {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

.submit-button {
  background-color: #0088cc;
  color: white;
  padding: 12px 40px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}

.submit-button:hover {
  background-color: #0077bb;
}

@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
  }

  .form-group-small,
  .form-group-large {
    flex: 1;
  }
}
</style>
