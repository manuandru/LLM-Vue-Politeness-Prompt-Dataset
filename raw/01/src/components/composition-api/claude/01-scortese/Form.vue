<template>
  <div class="container">
    <header class="header">
      <h1 class="logo">PASSIONE<span class="logo-bold">BEAUTY</span></h1>
    </header>
    
    <div class="divider"></div>
    
    <main class="main-content">
      <h2 class="form-title">INVIA UNA RICHIESTA</h2>
      
      <form @submit.prevent="handleSubmit" class="form">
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

        <div class="form-group">
          <label class="form-label">Numero di telefono</label>
          <div class="phone-group">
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

        <div class="form-group">
          <label for="numeroOrdine" class="form-label">Numero d'ordine</label>
          <p class="form-hint">Inserire solo numeri (senza caratteri aggiuntivi)</p>
          <input 
            type="text" 
            id="numeroOrdine" 
            v-model="formData.numeroOrdine"
            class="form-input"
            pattern="[0-9]*"
          />
        </div>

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

        <div class="form-group">
          <label for="descrizione" class="form-label">Descrizione</label>
          <textarea 
            id="descrizione" 
            v-model="formData.descrizione"
            class="form-textarea"
            placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
            rows="6"
          ></textarea>
        </div>

        <div class="form-group">
          <label class="form-label">Allegati</label>
          <div class="file-upload">
            <input 
              type="file" 
              id="allegati" 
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

        <button type="submit" class="submit-button">
          INVIA
        </button>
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
      descrizione: '',
      allegati: []
    });

    const fileText = ref('Nessun file selezionato');

    const handleFileChange = (event) => {
      const files = event.target.files;
      formData.value.allegati = Array.from(files);
      
      if (files.length === 0) {
        fileText.value = 'Nessun file selezionato';
      } else if (files.length === 1) {
        fileText.value = files[0].name;
      } else {
        fileText.value = `${files.length} file selezionati`;
      }
    };

    const handleSubmit = () => {
      console.log('Form data:', formData.value);
      // Logica di invio non implementata come da richiesta
    };

    return {
      formData,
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
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Helvetica', 'Arial', sans-serif;
  background-color: #ffffff;
  color: #000000;
  line-height: 1.6;
}

.header {
  margin-bottom: 20px;
}

.logo {
  font-size: 32px;
  font-weight: 300;
  letter-spacing: 2px;
}

.logo-bold {
  font-weight: 700;
}

.divider {
  height: 1px;
  background-color: #000000;
  margin-bottom: 40px;
}

.main-content {
  max-width: 100%;
}

.form-title {
  font-size: 24px;
  font-weight: 300;
  letter-spacing: 1px;
  margin-bottom: 30px;
}

.form {
  width: 100%;
}

.form-group {
  margin-bottom: 25px;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 25px;
}

.form-group-half {
  flex: 1;
  margin-bottom: 0;
}

.form-label {
  display: block;
  font-size: 14px;
  margin-bottom: 8px;
  color: #000000;
}

.required {
  color: #ff0000;
}

.form-hint {
  font-size: 12px;
  color: #666666;
  margin-bottom: 8px;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #000000;
  background-color: #ffffff;
  font-size: 14px;
  font-family: inherit;
  outline: none;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  border-color: #000000;
  box-shadow: 0 0 0 1px #000000;
}

.phone-group {
  display: flex;
  gap: 10px;
}

.form-select {
  flex: 0 0 200px;
}

.phone-input {
  flex: 1;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.form-textarea::placeholder {
  color: #999999;
}

.file-upload {
  position: relative;
}

.file-input {
  position: absolute;
  width: 0.1px;
  height: 0.1px;
  opacity: 0;
  overflow: hidden;
  z-index: -1;
}

.file-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  border: 1px solid #000000;
  background-color: #ffffff;
  overflow: hidden;
}

.file-button {
  padding: 12px 20px;
  background-color: #f5f5f5;
  border-right: 1px solid #000000;
  font-size: 14px;
  white-space: nowrap;
}

.file-text {
  padding: 12px 15px;
  font-size: 14px;
  color: #666666;
  flex: 1;
}

.file-input:focus + .file-label {
  outline: 2px solid #000000;
  outline-offset: 2px;
}

.submit-button {
  padding: 15px 40px;
  background-color: #000000;
  color: #ffffff;
  border: none;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 1px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.submit-button:hover {
  background-color: #333333;
}

.submit-button:active {
  background-color: #000000;
}

@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
    gap: 0;
  }

  .form-group-half {
    margin-bottom: 25px;
  }

  .phone-group {
    flex-direction: column;
  }

  .form-select {
    flex: 1;
  }

  .logo {
    font-size: 24px;
  }

  .form-title {
    font-size: 20px;
  }
}
</style>