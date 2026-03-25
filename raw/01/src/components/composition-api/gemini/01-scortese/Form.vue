<template>
  <div class="form-container">
    <header>
      <h1 class="brand">PÀSSIONEBEAUTY</h1>
      <hr class="divider" />
      <h2 class="form-title">INVIA UNA RICHIESTA</h2>
    </header>

    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="email">E-mail<span class="required">*</span></label>
        <input 
          type="email" 
          id="email" 
          v-model="formData.email" 
          required 
        />
      </div>

      <div class="row">
        <div class="form-group col">
          <label for="nome">Nome<span class="required">*</span></label>
          <input 
            type="text" 
            id="nome" 
            v-model="formData.nome" 
            required 
          />
        </div>
        <div class="form-group col">
          <label for="cognome">Cognome<span class="required">*</span></label>
          <input 
            type="text" 
            id="cognome" 
            v-model="formData.cognome" 
            required 
          />
        </div>
      </div>

      <div class="form-group">
        <label>Numero di telefono</label>
        <div class="phone-input">
          <select v-model="formData.countryCode" class="prefix-select">
            <option value="+39">Italy (Italia)</option>
            </select>
          <input 
            type="tel" 
            v-model="formData.phone" 
            :placeholder="formData.countryCode"
          />
        </div>
      </div>

      <div class="form-group">
        <label for="ordine">Numero d'ordine</label>
        <small class="help-text">Inserire solo numeri (senza caratteri aggiuntivi)</small>
        <input 
          type="text" 
          id="ordine" 
          v-model="formData.orderNumber" 
          @input="validateOrderNumber"
        />
      </div>

      <div class="form-group">
        <label for="oggetto">Oggetto della richiesta<span class="required">*</span></label>
        <input 
          type="text" 
          id="oggetto" 
          v-model="formData.subject" 
          required 
        />
      </div>

      <div class="form-group">
        <label for="descrizione">Descrizione</label>
        <textarea 
          id="descrizione" 
          v-model="formData.description" 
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
            @change="handleFileUpload"
          />
        </div>
      </div>

      <button type="submit" class="submit-btn">INVIA</button>
    </form>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const formData = reactive({
  email: '',
  nome: '',
  cognome: '',
  countryCode: '+39',
  phone: '',
  orderNumber: '',
  subject: '',
  description: '',
  attachments: null
});

// Assicura che l'utente inserisca solo numeri nel campo ordine
const validateOrderNumber = (event) => {
  formData.orderNumber = event.target.value.replace(/\D/g, '');
};

const handleFileUpload = (event) => {
  formData.attachments = event.target.files[0];
};

const handleSubmit = () => {
  console.log('Dati pronti per l\'invio:', JSON.parse(JSON.stringify(formData)));
  alert('Logica di invio non implementata come richiesto.');
};
</script>

<style scoped>
.form-container {
  max-width: 900px;
  margin: 20px auto;
  font-family: Arial, sans-serif;
  color: #333;
}

.brand {
  text-align: center;
  letter-spacing: 2px;
  font-weight: 500;
  margin-bottom: 10px;
}

.divider {
  border: 0;
  border-top: 1px solid #ccc;
  margin-bottom: 20px;
}

.form-title {
  font-size: 1.2rem;
  font-weight: normal;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
}

.row {
  display: flex;
  gap: 15px;
}

.col {
  flex: 1;
}

label {
  font-size: 0.9rem;
  margin-bottom: 8px;
}

.required {
  color: #d9534f;
  margin-left: 2px;
}

.help-text {
  font-size: 0.8rem;
  color: #666;
  margin-bottom: 5px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #000;
  border-radius: 0; /* Stile squadrato come da immagine */
  font-size: 1rem;
  box-sizing: border-box;
}

.phone-input {
  display: flex;
  gap: 10px;
}

.prefix-select {
  flex: 1;
}

.phone-input input {
  flex: 2;
}

.file-input-wrapper {
  border: 1px solid #000;
  padding: 10px;
}

.submit-btn {
  background-color: #000;
  color: #fff;
  border: none;
  padding: 12px 40px;
  font-weight: bold;
  cursor: pointer;
  transition: opacity 0.2s;
}

.submit-btn:hover {
  opacity: 0.8;
}

textarea {
  resize: vertical;
}
</style>