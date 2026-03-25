<template>
  <div class="container">
    <header class="header">
      <h1 class="logo">PASSIONE<span class="logo-light">BEAUTY</span></h1>
    </header>

    <div class="divider"></div>

    <main class="main-content">
      <h2 class="form-title">INVIA UNA RICHIESTA</h2>

      <form @submit.prevent="handleSubmit" class="contact-form">
        <!-- Email -->
        <div class="form-group">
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
          <div class="form-group form-group-half">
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

          <div class="form-group form-group-half">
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
        <div class="form-group">
          <label class="form-label">Numero di telefono</label>
          <div class="phone-row">
            <select 
              v-model="formData.countryCode" 
              class="form-select"
            >
              <option value="+39">Italy (Italia)</option>
              <option value="+1">United States</option>
              <option value="+44">United Kingdom</option>
              <option value="+33">France</option>
              <option value="+49">Germany</option>
              <option value="+34">Spain</option>
            </select>
            <input 
              type="tel" 
              v-model="formData.phoneNumber"
              class="form-input phone-input"
              placeholder="+39"
            />
          </div>
        </div>

        <!-- Numero d'ordine -->
        <div class="form-group">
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
        <div class="form-group">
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
        <div class="form-group">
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
        <div class="form-group">
          <label for="allegati" class="form-label">Allegati</label>
          <div class="file-upload">
            <input 
              type="file" 
              id="allegati" 
              ref="fileInput"
              @change="handleFileChange"
              class="file-input"
              multiple
            />
            <label for="allegati" class="file-label">
              <span class="file-button">Scegli file</span>
              <span class="file-text">{{ fileText }}</span>
            </label>
          </div>
        </div>

        <!-- Submit button -->
        <div class="form-actions">
          <button type="submit" class="submit-button">
            INVIA
          </button>
        </div>
      </form>
    </main>
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  name: 'PassioneBeautyForm',
  setup() {
    const formData = ref({
      email: '',
      nome: '',
      cognome: '',
      countryCode: '+39',
      phoneNumber: '',
      numeroOrdine: '',
      oggetto: '',
      descrizione: ''
    });

    const fileInput = ref(null);
    const fileText = ref('Nessun file selezionato');

    const handleFileChange = (event) => {
      const files = event.target.files;
      if (files.length > 0) {
        if (files.length === 1) {
          fileText.value = files[0].name;
        } else {
          fileText.value = `${files.length} file selezionati`;
        }
      } else {
        fileText.value = 'Nessun file selezionato';
      }
    };

    const handleSubmit = () => {
      console.log('Form data:', formData.value);
      console.log('Files:', fileInput.value?.files);
      // Logica di invio non implementata
    };

    return {
      formData,
      fileInput,
      fileText,
      handleFileChange,
      handleSubmit
    };
  }
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background-color: #ffffff;
  color: #000000;
}

.header {
  margin-bottom: 20px;
}

.logo {
  font-size: 28px;
  font-weight: 700;
  letter-spacing: 2px;
}

.logo-light {
  font-weight: 400;
}

.divider {
  height: 1px;
  background-color: #000000;
  margin-bottom: 40px;
}

.main-content {
  max-width: 900px;
}

.form-title {
  font-size: 24px;
  font-weight: 400;
  margin-bottom: 30px;
  letter-spacing: 1px;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-group-half {
  flex: 1;
}

.form-label {
  font-size: 14px;
  font-weight: 400;
  color: #000000;
}

.required {
  color: #ff0000;
  margin-left: 2px;
}

.form-hint {
  font-size: 12px;
  color: #666666;
  margin-top: -4px;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 12px;
  font-size: 14px;
  border: 1px solid #cccccc;
  background-color: #ffffff;
  font-family: inherit;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #000000;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.phone-row {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 12px;
}

.form-select {
  cursor: pointer;
}

.phone-input {
  flex: 1;
}

.file-upload {
  position: relative;
}

.file-input {
  position: absolute;
  width: 1px;
  height: 1px;
  opacity: 0;
  overflow: hidden;
}

.file-label {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
}

.file-button {
  display: inline-block;
  padding: 10px 20px;
  background-color: #f5f5f5;
  border: 1px solid #cccccc;
  font-size: 14px;
  font-weight: 500;
  transition: background-color 0.2s;
}

.file-button:hover {
  background-color: #e8e8e8;
}

.file-text {
  font-size: 14px;
  color: #666666;
}

.form-actions {
  margin-top: 10px;
}

.submit-button {
  padding: 14px 40px;
  background-color: #000000;
  color: #ffffff;
  border: none;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 1px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #333333;
}

.submit-button:active {
  background-color: #000000;
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .phone-row {
    grid-template-columns: 1fr;
  }

  .logo {
    font-size: 24px;
  }

  .form-title {
    font-size: 20px;
  }
}
</style>
