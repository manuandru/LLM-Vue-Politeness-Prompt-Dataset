<template>
  <div class="form-container">
    <div class="header">
      <h1 class="logo">PASSIONE<span>BEAUTY</span></h1>
    </div>
    
    <div class="form-wrapper">
      <h2 class="form-title">INVIA UNA RICHIESTA</h2>
      
      <form @submit.prevent="handleSubmit">
        <!-- Email -->
        <div class="form-group">
          <label for="email">E-mail<span class="required">*</span></label>
          <input
            id="email"
            v-model="formData.email"
            type="email"
            required
          />
        </div>

        <!-- Nome e Cognome -->
        <div class="form-row">
          <div class="form-group">
            <label for="nome">Nome<span class="required">*</span></label>
            <input
              id="nome"
              v-model="formData.nome"
              type="text"
              required
            />
          </div>
          
          <div class="form-group">
            <label for="cognome">Cognome<span class="required">*</span></label>
            <input
              id="cognome"
              v-model="formData.cognome"
              type="text"
              required
            />
          </div>
        </div>

        <!-- Numero di telefono -->
        <div class="form-group">
          <label for="telefono">Numero di telefono</label>
          <div class="phone-group">
            <select v-model="formData.prefisso" class="country-select">
              <option value="+39">Italy (Italia)</option>
              <option value="+41">Switzerland (Svizzera)</option>
              <option value="+33">France (Francia)</option>
              <option value="+49">Germany (Germania)</option>
              <option value="+34">Spain (Spagna)</option>
              <option value="+44">United Kingdom (Regno Unito)</option>
            </select>
            <input
              id="telefono"
              v-model="formData.telefono"
              type="tel"
              class="phone-input"
              placeholder="+39"
            />
          </div>
        </div>

        <!-- Numero d'ordine -->
        <div class="form-group">
          <label for="ordine">Numero d'ordine</label>
          <p class="field-hint">Inserire solo numeri (senza caratteri aggiuntivi)</p>
          <input
            id="ordine"
            v-model="formData.numeroOrdine"
            type="text"
            pattern="[0-9]*"
          />
        </div>

        <!-- Oggetto della richiesta -->
        <div class="form-group">
          <label for="oggetto">Oggetto della richiesta<span class="required">*</span></label>
          <input
            id="oggetto"
            v-model="formData.oggetto"
            type="text"
            required
          />
        </div>

        <!-- Descrizione -->
        <div class="form-group">
          <label for="descrizione">Descrizione</label>
          <textarea
            id="descrizione"
            v-model="formData.descrizione"
            rows="5"
            placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
          ></textarea>
        </div>

        <!-- Allegati -->
        <div class="form-group">
          <label for="allegati">Allegati</label>
          <div class="file-input-wrapper">
            <input
              id="allegati"
              type="file"
              multiple
              @change="handleFileChange"
              ref="fileInput"
            />
            <label for="allegati" class="file-label">
              <span class="file-button">Scegli file</span>
              <span class="file-name">{{ fileNames }}</span>
            </label>
          </div>
        </div>

        <!-- Submit Button -->
        <button type="submit" class="submit-button">
          INVIA
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Dati del form
const formData = ref({
  email: '',
  nome: '',
  cognome: '',
  prefisso: '+39',
  telefono: '',
  numeroOrdine: '',
  oggetto: '',
  descrizione: ''
})

// Gestione file
const fileInput = ref(null)
const selectedFiles = ref([])

const fileNames = computed(() => {
  if (selectedFiles.value.length === 0) {
    return 'Nessun file selezionato'
  }
  if (selectedFiles.value.length === 1) {
    return selectedFiles.value[0].name
  }
  return `${selectedFiles.value.length} file selezionati`
})

const handleFileChange = (event) => {
  selectedFiles.value = Array.from(event.target.files)
}

const handleSubmit = () => {
  // Qui andrà la logica di invio del form
  console.log('Form data:', formData.value)
  console.log('Files:', selectedFiles.value)
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.form-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif;
}

.header {
  border-bottom: 2px solid #000;
  padding-bottom: 20px;
  margin-bottom: 40px;
}

.logo {
  font-size: 32px;
  font-weight: 300;
  letter-spacing: 2px;
  margin: 0;
}

.logo span {
  font-weight: 700;
}

.form-wrapper {
  max-width: 100%;
}

.form-title {
  font-size: 24px;
  font-weight: 400;
  margin-bottom: 30px;
  letter-spacing: 1px;
}

.form-group {
  margin-bottom: 25px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 25px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-size: 14px;
  font-weight: 400;
}

.required {
  color: #d32f2f;
}

input[type="text"],
input[type="email"],
input[type="tel"],
textarea,
select {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  font-size: 14px;
  font-family: inherit;
  transition: border-color 0.3s;
}

input[type="text"]:focus,
input[type="email"]:focus,
input[type="tel"]:focus,
textarea:focus,
select:focus {
  outline: none;
  border-color: #666;
}

.field-hint {
  font-size: 12px;
  color: #666;
  margin: 5px 0;
}

.phone-group {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 10px;
}

.country-select {
  padding: 12px;
}

.phone-input {
  padding: 12px;
}

textarea {
  resize: vertical;
  min-height: 120px;
}

/* File Input Styling */
.file-input-wrapper {
  position: relative;
}

.file-input-wrapper input[type="file"] {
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
  gap: 10px;
  cursor: pointer;
  padding: 12px;
  border: 1px solid #ccc;
  background: #fff;
}

.file-button {
  padding: 8px 16px;
  background: #f5f5f5;
  border: 1px solid #ccc;
  font-size: 14px;
  flex-shrink: 0;
}

.file-name {
  font-size: 14px;
  color: #666;
}

.file-label:hover .file-button {
  background: #e0e0e0;
}

/* Submit Button */
.submit-button {
  background: #000;
  color: #fff;
  border: none;
  padding: 15px 40px;
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 1px;
  cursor: pointer;
  transition: background 0.3s;
}

.submit-button:hover {
  background: #333;
}

.submit-button:active {
  background: #000;
}

/* Responsive Design */
@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .phone-group {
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