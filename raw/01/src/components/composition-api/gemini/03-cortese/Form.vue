<template>
  <div class="form-container">
    <header>
      <h1 class="logo">PÀSSIONE<span>BEAUTY</span></h1>
    </header>

    <main>
      <h2 class="title">INVIA UNA RICHIESTA</h2>

      <form @submit.prevent="handleSubmit">
        <div class="field">
          <label>E-mail<span class="required">*</span></label>
          <input type="email" v-model="formData.email" required />
        </div>

        <div class="row">
          <div class="field">
            <label>Nome<span class="required">*</span></label>
            <input type="text" v-model="formData.nome" required />
          </div>
          <div class="field">
            <label>Cognome<span class="required">*</span></label>
            <input type="text" v-model="formData.cognome" required />
          </div>
        </div>

        <div class="field">
          <label>Numero di telefono</label>
          <div class="phone-input">
            <select v-model="formData.country">
              <option value="Italy">Italy (Italia)</option>
            </select>
            <div class="prefix-container">
              <span class="prefix">+39</span>
              <input type="tel" v-model="formData.telefono" />
            </div>
          </div>
        </div>

        <div class="field">
          <label>Numero d'ordine</label>
          <p class="helper-text">Inserire solo numeri (senza caratteri aggiuntivi)</p>
          <input type="text" v-model="formData.ordine" />
        </div>

        <div class="field">
          <label>Oggetto della richiesta<span class="required">*</span></label>
          <input type="text" v-model="formData.oggetto" required />
        </div>

        <div class="field">
          <label>Descrizione</label>
          <textarea 
            v-model="formData.descrizione" 
            placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
          ></textarea>
        </div>

        <div class="field">
          <label>Allegati</label>
          <div class="file-upload">
            <input type="file" @change="handleFileUpload" />
          </div>
        </div>

        <button type="submit" class="submit-btn">INVIA</button>
      </form>
    </main>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

// Stato reattivo del form
const formData = reactive({
  email: '',
  nome: '',
  cognome: '',
  country: 'Italy',
  telefono: '',
  ordine: '',
  oggetto: '',
  descrizione: '',
  allegato: null
});

// Gestione del caricamento file
const handleFileUpload = (event) => {
  formData.allegato = event.target.files[0];
};

// Funzione di invio (placeholder)
const handleSubmit = () => {
  console.log('Dati inviati:', formData);
  alert('Richiesta registrata (vedi console)');
};
</script>

<style scoped>
.form-container {
  font-family: Arial, sans-serif;
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  color: #333;
}

.logo {
  text-align: center;
  font-weight: bold;
  letter-spacing: 2px;
  margin-bottom: 30px;
}

.title {
  border-bottom: 1px solid #ccc;
  padding-bottom: 10px;
  font-size: 1.2rem;
  font-weight: normal;
}

.field {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
}

label {
  font-size: 0.9rem;
  margin-bottom: 5px;
}

.required {
  color: #d9534f;
  margin-left: 2px;
}

.helper-text {
  font-size: 0.8rem;
  margin: 0 0 5px 0;
}

input[type="text"],
input[type="email"],
input[type="tel"],
textarea,
select {
  padding: 10px;
  border: 1px solid #000;
  border-radius: 2px;
  font-size: 1rem;
}

.row {
  display: flex;
  gap: 15px;
}

.row .field {
  flex: 1;
}

.phone-input {
  display: flex;
  gap: 10px;
}

.prefix-container {
  display: flex;
  flex-grow: 1;
  border: 1px solid #000;
  align-items: center;
}

.prefix {
  padding: 0 10px;
  border-right: 1px solid #ccc;
  background-color: #f9f9f9;
}

.prefix-container input {
  border: none;
  width: 100%;
  padding: 10px;
}

textarea {
  min-height: 100px;
  resize: vertical;
}

.file-upload {
  border: 1px solid #000;
  padding: 10px;
}

.submit-btn {
  margin-top: 30px;
  background-color: #000;
  color: #fff;
  padding: 12px 30px;
  border: none;
  cursor: pointer;
  font-weight: bold;
  font-size: 0.9rem;
}

.submit-btn:hover {
  background-color: #333;
}
</style>
