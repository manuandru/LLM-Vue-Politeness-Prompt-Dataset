<template>
  <div class="form-container">
    <div class="form-header">
      <h1 class="brand-name">PASSIONE<span class="brand-beauty">BEAUTY</span></h1>
    </div>
    
    <div class="form-divider"></div>
    
    <h2 class="form-title">INVIA UNA RICHIESTA</h2>
    
    <form class="contact-form">
      <!-- Email -->
      <div class="form-group full-width">
        <label for="email">E-mail<span class="required">*</span></label>
        <input 
          type="email" 
          id="email" 
          v-model="formData.email"
          class="form-input"
        />
      </div>
      
      <!-- Nome e Cognome -->
      <div class="form-row">
        <div class="form-group half-width">
          <label for="nome">Nome<span class="required">*</span></label>
          <input 
            type="text" 
            id="nome" 
            v-model="formData.nome"
            class="form-input"
          />
        </div>
        
        <div class="form-group half-width">
          <label for="cognome">Cognome<span class="required">*</span></label>
          <input 
            type="text" 
            id="cognome" 
            v-model="formData.cognome"
            class="form-input"
          />
        </div>
      </div>
      
      <!-- Numero di telefono -->
      <div class="form-group full-width">
        <label for="telefono">Numero di telefono</label>
        <div class="phone-group">
          <select 
            v-model="formData.countryCode" 
            class="country-select"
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
            id="telefono" 
            v-model="formData.telefono"
            class="form-input phone-input"
            placeholder="+39"
          />
        </div>
      </div>
      
      <!-- Numero d'ordine -->
      <div class="form-group full-width">
        <label for="ordine">Numero d'ordine</label>
        <p class="field-hint">Inserire solo numeri (senza caratteri aggiuntivi)</p>
        <input 
          type="text" 
          id="ordine" 
          v-model="formData.numeroOrdine"
          class="form-input"
        />
      </div>
      
      <!-- Oggetto della richiesta -->
      <div class="form-group full-width">
        <label for="oggetto">Oggetto della richiesta<span class="required">*</span></label>
        <input 
          type="text" 
          id="oggetto" 
          v-model="formData.oggetto"
          class="form-input"
        />
      </div>
      
      <!-- Descrizione -->
      <div class="form-group full-width">
        <label for="descrizione">Descrizione</label>
        <textarea 
          id="descrizione" 
          v-model="formData.descrizione"
          class="form-textarea"
          placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
          rows="6"
        ></textarea>
      </div>
      
      <!-- Allegati -->
      <div class="form-group full-width">
        <label for="allegati">Allegati</label>
        <div class="file-upload-wrapper">
          <input 
            type="file" 
            id="allegati" 
            @change="handleFileUpload"
            class="file-input"
            ref="fileInput"
          />
          <label for="allegati" class="file-label">
            <span class="file-button">Scegli file</span>
            <span class="file-text">{{ fileName || 'Nessun file selezionato' }}</span>
          </label>
        </div>
      </div>
      
      <!-- Submit Button -->
      <div class="form-group full-width">
        <button type="submit" class="submit-button" @click.prevent="handleSubmit">
          INVIA
        </button>
      </div>
    </form>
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
      fileName: '',
      selectedFile: null
    }
  },
  methods: {
    handleFileUpload(event) {
      const file = event.target.files[0];
      if (file) {
        this.selectedFile = file;
        this.fileName = file.name;
      } else {
        this.selectedFile = null;
        this.fileName = '';
      }
    },
    handleSubmit() {
      // Logica di invio non implementata come richiesto
      console.log('Form data:', this.formData);
      console.log('Selected file:', this.selectedFile);
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.form-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.form-header {
  text-align: center;
  margin-bottom: 20px;
}

.brand-name {
  font-size: 32px;
  font-weight: 600;
  letter-spacing: 2px;
  margin: 0;
  color: #000;
}

.brand-beauty {
  font-weight: 300;
}

.form-divider {
  width: 100%;
  height: 1px;
  background-color: #000;
  margin: 20px 0 30px 0;
}

.form-title {
  font-size: 24px;
  font-weight: 400;
  letter-spacing: 1px;
  margin: 0 0 30px 0;
  color: #000;
}

.contact-form {
  width: 100%;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 0;
}

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.form-group.full-width {
  width: 100%;
}

.form-group.half-width {
  flex: 1;
}

label {
  font-size: 14px;
  margin-bottom: 8px;
  color: #000;
  font-weight: 400;
}

.required {
  color: #e74c3c;
  margin-left: 2px;
}

.field-hint {
  font-size: 12px;
  color: #666;
  margin: -4px 0 8px 0;
}

.form-input {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #ccc;
  font-size: 14px;
  font-family: inherit;
  outline: none;
  transition: border-color 0.2s;
}

.form-input:focus {
  border-color: #999;
}

.phone-group {
  display: flex;
  gap: 10px;
}

.country-select {
  width: 200px;
  padding: 12px 15px;
  border: 1px solid #ccc;
  font-size: 14px;
  font-family: inherit;
  outline: none;
  background-color: white;
  cursor: pointer;
}

.phone-input {
  flex: 1;
}

.form-textarea {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #ccc;
  font-size: 14px;
  font-family: inherit;
  outline: none;
  resize: vertical;
  transition: border-color 0.2s;
}

.form-textarea:focus {
  border-color: #999;
}

.form-textarea::placeholder {
  color: #999;
}

.file-upload-wrapper {
  position: relative;
}

.file-input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.file-label {
  display: flex;
  align-items: center;
  width: 100%;
  border: 1px solid #ccc;
  cursor: pointer;
  overflow: hidden;
}

.file-button {
  padding: 12px 20px;
  background-color: #f5f5f5;
  border-right: 1px solid #ccc;
  font-size: 14px;
  color: #000;
  white-space: nowrap;
}

.file-text {
  padding: 12px 15px;
  font-size: 14px;
  color: #666;
  flex: 1;
}

.submit-button {
  padding: 14px 40px;
  background-color: #000;
  color: #fff;
  border: none;
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 1px;
  cursor: pointer;
  transition: background-color 0.2s;
  font-family: inherit;
}

.submit-button:hover {
  background-color: #333;
}

.submit-button:active {
  background-color: #000;
}

/* Responsive */
@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
    gap: 0;
  }
  
  .phone-group {
    flex-direction: column;
  }
  
  .country-select {
    width: 100%;
  }
}
</style>
