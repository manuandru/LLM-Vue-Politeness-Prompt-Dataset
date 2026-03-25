<template>
  <div class="form-container">
    <header class="header">
      <h1 class="logo">PASSIONE<span class="logo-light">BEAUTY</span></h1>
    </header>

    <div class="form-wrapper">
      <h2 class="form-title">INVIA UNA RICHIESTA</h2>

      <form @submit.prevent="handleSubmit" class="contact-form">
        <!-- Email -->
        <div class="form-group full-width">
          <label for="email" class="form-label">
            E-mail<span class="required">*</span>
          </label>
          <input
            type="email"
            id="email"
            v-model="formData.email"
            class="form-input"
            required
          />
        </div>

        <!-- Nome e Cognome -->
        <div class="form-row">
          <div class="form-group">
            <label for="nome" class="form-label">
              Nome<span class="required">*</span>
            </label>
            <input
              type="text"
              id="nome"
              v-model="formData.nome"
              class="form-input"
              required
            />
          </div>

          <div class="form-group">
            <label for="cognome" class="form-label">
              Cognome<span class="required">*</span>
            </label>
            <input
              type="text"
              id="cognome"
              v-model="formData.cognome"
              class="form-input"
              required
            />
          </div>
        </div>

        <!-- Numero di telefono -->
        <div class="form-group full-width">
          <label for="telefono" class="form-label">Numero di telefono</label>
          <div class="phone-input-group">
            <select v-model="formData.countryCode" class="country-select">
              <option value="+39">Italy (Italia)</option>
              <option value="+1">United States</option>
              <option value="+44">United Kingdom</option>
              <option value="+33">France</option>
              <option value="+49">Germany</option>
              <option value="+34">Spain</option>
            </select>
            <input
              type="tel"
              id="telefono"
              v-model="formData.telefono"
              class="form-input phone-input"
              placeholder="+39"
            />
          </div>
        </div>

        <!-- Numero d'ordine -->
        <div class="form-group full-width">
          <label for="ordine" class="form-label">Numero d'ordine</label>
          <p class="form-hint">Inserire solo numeri (senza caratteri aggiuntivi)</p>
          <input
            type="text"
            id="ordine"
            v-model="formData.numeroOrdine"
            class="form-input"
            pattern="[0-9]*"
          />
        </div>

        <!-- Oggetto della richiesta -->
        <div class="form-group full-width">
          <label for="oggetto" class="form-label">
            Oggetto della richiesta<span class="required">*</span>
          </label>
          <input
            type="text"
            id="oggetto"
            v-model="formData.oggetto"
            class="form-input"
            required
          />
        </div>

        <!-- Descrizione -->
        <div class="form-group full-width">
          <label for="descrizione" class="form-label">Descrizione</label>
          <textarea
            id="descrizione"
            v-model="formData.descrizione"
            class="form-textarea"
            placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
            rows="5"
          ></textarea>
        </div>

        <!-- Allegati -->
        <div class="form-group full-width">
          <label for="allegati" class="form-label">Allegati</label>
          <div class="file-input-wrapper">
            <input
              type="file"
              id="allegati"
              @change="handleFileChange"
              class="file-input"
              multiple
            />
            <label for="allegati" class="file-input-label">
              <span class="file-button">Scegli file</span>
              <span class="file-text">{{ fileText }}</span>
            </label>
          </div>
        </div>

        <!-- Submit Button -->
        <div class="form-actions">
          <button type="submit" class="submit-button">INVIA</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ContactForm',
  data() {
    return {
      formData: {
        email: '',
        nome: '',
        cognome: '',
        countryCode: '+39',
        telefono: '',
        numeroOrdine: '',
        oggetto: '',
        descrizione: ''
      },
      selectedFiles: []
    };
  },
  computed: {
    fileText() {
      if (this.selectedFiles.length === 0) {
        return 'Nessun file selezionato';
      } else if (this.selectedFiles.length === 1) {
        return this.selectedFiles[0].name;
      } else {
        return `${this.selectedFiles.length} file selezionati`;
      }
    }
  },
  methods: {
    handleFileChange(event) {
      this.selectedFiles = Array.from(event.target.files);
    },
    handleSubmit() {
      // Logica di invio da implementare
      console.log('Form submitted:', this.formData);
      console.log('Files:', this.selectedFiles);
    }
  }
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.form-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.header {
  border-bottom: 1px solid #000;
  padding-bottom: 20px;
  margin-bottom: 40px;
}

.logo {
  font-size: 24px;
  font-weight: bold;
  letter-spacing: 2px;
  margin: 0;
}

.logo-light {
  font-weight: 300;
}

.form-wrapper {
  max-width: 100%;
}

.form-title {
  font-size: 20px;
  font-weight: normal;
  margin-bottom: 30px;
  letter-spacing: 1px;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group.full-width {
  width: 100%;
}

.form-label {
  font-size: 14px;
  margin-bottom: 8px;
  color: #000;
}

.required {
  color: #d32f2f;
  margin-left: 2px;
}

.form-input {
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
  width: 100%;
  transition: border-color 0.3s;
}

.form-input:focus {
  outline: none;
  border-color: #666;
}

.phone-input-group {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 10px;
}

.country-select {
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
  background-color: white;
  cursor: pointer;
}

.phone-input {
  flex: 1;
}

.form-hint {
  font-size: 12px;
  color: #666;
  margin: 5px 0;
}

.form-textarea {
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
  font-family: Arial, sans-serif;
  resize: vertical;
  width: 100%;
  transition: border-color 0.3s;
}

.form-textarea:focus {
  outline: none;
  border-color: #666;
}

.file-input-wrapper {
  position: relative;
}

.file-input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.file-input-label {
  display: flex;
  align-items: center;
  padding: 12px;
  border: 1px solid #ccc;
  cursor: pointer;
  background-color: white;
}

.file-button {
  padding: 8px 16px;
  background-color: #f5f5f5;
  border: 1px solid #ccc;
  margin-right: 12px;
  font-size: 14px;
}

.file-text {
  font-size: 14px;
  color: #666;
}

.form-actions {
  margin-top: 10px;
}

.submit-button {
  padding: 14px 40px;
  background-color: #000;
  color: white;
  border: none;
  font-size: 14px;
  font-weight: bold;
  letter-spacing: 1px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-button:hover {
  background-color: #333;
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .phone-input-group {
    grid-template-columns: 1fr;
  }
}
</style>