<template>
  <div class="form-container">
    <div class="header">
      <h1 class="logo">PASSIONE<span class="logo-beauty">BEAUTY</span></h1>
    </div>
    
    <div class="divider"></div>
    
    <h2 class="form-title">INVIA UNA RICHIESTA</h2>
    
    <form class="contact-form">
      <div class="form-group">
        <label for="email">E-mail<span class="required">*</span></label>
        <input 
          type="email" 
          id="email" 
          v-model="formData.email"
          class="form-input"
        />
      </div>
      
      <div class="form-row">
        <div class="form-group form-half">
          <label for="nome">Nome<span class="required">*</span></label>
          <input 
            type="text" 
            id="nome" 
            v-model="formData.nome"
            class="form-input"
          />
        </div>
        
        <div class="form-group form-half">
          <label for="cognome">Cognome<span class="required">*</span></label>
          <input 
            type="text" 
            id="cognome" 
            v-model="formData.cognome"
            class="form-input"
          />
        </div>
      </div>
      
      <div class="form-group">
        <label for="telefono">Numero di telefono</label>
        <div class="phone-input-group">
          <select v-model="formData.countryCode" class="country-select">
            <option value="+39">Italy (Italia)</option>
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
      
      <div class="form-group">
        <label for="numeroOrdine">Numero d'ordine</label>
        <p class="field-description">Inserire solo numeri (senza caratteri aggiuntivi)</p>
        <input 
          type="text" 
          id="numeroOrdine" 
          v-model="formData.numeroOrdine"
          class="form-input"
        />
      </div>
      
      <div class="form-group">
        <label for="oggetto">Oggetto della richiesta<span class="required">*</span></label>
        <input 
          type="text" 
          id="oggetto" 
          v-model="formData.oggetto"
          class="form-input"
        />
      </div>
      
      <div class="form-group">
        <label for="descrizione">Descrizione</label>
        <textarea 
          id="descrizione" 
          v-model="formData.descrizione"
          class="form-textarea"
          placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
          rows="5"
        ></textarea>
      </div>
      
      <div class="form-group">
        <label>Allegati</label>
        <div class="file-input-wrapper">
          <input 
            type="file" 
            id="allegati" 
            ref="fileInput"
            @change="handleFileChange"
            class="file-input-hidden"
          />
          <button type="button" @click="triggerFileInput" class="file-button">
            Scegli file
          </button>
          <span class="file-label">{{ fileName }}</span>
        </div>
      </div>
      
      <button type="button" class="submit-button">
        INVIA
      </button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'Form',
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
      fileName: 'Nessun file selezionato'
    }
  },
  methods: {
    triggerFileInput() {
      this.$refs.fileInput.click();
    },
    handleFileChange(event) {
      const file = event.target.files[0];
      if (file) {
        this.fileName = file.name;
      } else {
        this.fileName = 'Nessun file selezionato';
      }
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
  font-family: Arial, sans-serif;
}

.header {
  text-align: center;
  margin-bottom: 10px;
}

.logo {
  font-size: 32px;
  font-weight: 300;
  letter-spacing: 2px;
  margin: 0;
}

.logo-beauty {
  font-weight: 700;
}

.divider {
  height: 1px;
  background-color: #000;
  margin: 20px 0 30px 0;
}

.form-title {
  font-size: 24px;
  font-weight: 300;
  letter-spacing: 1px;
  margin-bottom: 30px;
}

.contact-form {
  width: 100%;
}

.form-group {
  margin-bottom: 20px;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

.form-half {
  flex: 1;
  margin-bottom: 0;
}

label {
  display: block;
  font-size: 14px;
  margin-bottom: 8px;
  color: #000;
}

.required {
  color: #c00;
}

.field-description {
  font-size: 12px;
  color: #666;
  margin: -5px 0 8px 0;
}

.form-input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
  font-family: Arial, sans-serif;
}

.form-input:focus {
  outline: none;
  border-color: #000;
}

.phone-input-group {
  display: flex;
  gap: 10px;
}

.country-select {
  width: 180px;
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
  background-color: #fff;
  cursor: pointer;
}

.country-select:focus {
  outline: none;
  border-color: #000;
}

.phone-input {
  flex: 1;
}

.form-textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
  font-family: Arial, sans-serif;
  resize: vertical;
}

.form-textarea:focus {
  outline: none;
  border-color: #000;
}

.file-input-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px;
  border: 1px solid #ccc;
  background-color: #fff;
}

.file-input-hidden {
  display: none;
}

.file-button {
  padding: 8px 16px;
  background-color: #f5f5f5;
  border: 1px solid #ccc;
  cursor: pointer;
  font-size: 14px;
  white-space: nowrap;
}

.file-button:hover {
  background-color: #e8e8e8;
}

.file-label {
  font-size: 14px;
  color: #666;
}

.submit-button {
  padding: 14px 40px;
  background-color: #000;
  color: #fff;
  border: none;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 1px;
  cursor: pointer;
  margin-top: 10px;
}

.submit-button:hover {
  background-color: #333;
}

@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
    gap: 0;
  }
  
  .form-half {
    margin-bottom: 20px;
  }
  
  .phone-input-group {
    flex-direction: column;
  }
  
  .country-select {
    width: 100%;
  }
}
</style>