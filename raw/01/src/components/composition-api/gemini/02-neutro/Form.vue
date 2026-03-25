<template>
  <div class="container">
    <header class="header">
      <h1 class="logo">PÀSSIONE<b>BEAUTY</b></h1>
    </header>

    <main class="form-wrapper">
      <h2 class="title">INVIA UNA RICHIESTA</h2>

      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <label for="email">E-mail<span class="required">*</span></label>
          <input type="email" id="email" v-model="formData.email" required />
        </div>

        <div class="row">
          <div class="form-group flex-1">
            <label for="nome">Nome<span class="required">*</span></label>
            <input type="text" id="nome" v-model="formData.nome" required />
          </div>
          <div class="form-group flex-1">
            <label for="cognome">Cognome<span class="required">*</span></label>
            <input type="text" id="cognome" v-model="formData.cognome" required />
          </div>
        </div>

        <div class="form-group">
          <label>Numero di telefono</label>
          <div class="phone-input">
            <select v-model="formData.country">
              <option value="Italy">Italy (Italia)</option>
              </select>
            <div class="phone-prefix">
              <span>+39</span>
              <input type="tel" v-model="formData.telefono" />
            </div>
          </div>
        </div>

        <div class="form-group">
          <label for="ordine">Numero d'ordine</label>
          <small class="hint">Inserire solo numeri (senza caratteri aggiuntivi)</small>
          <input type="text" id="ordine" v-model="formData.ordine" />
        </div>

        <div class="form-group">
          <label for="oggetto">Oggetto della richiesta<span class="required">*</span></label>
          <input type="text" id="oggetto" v-model="formData.oggetto" required />
        </div>

        <div class="form-group">
          <label for="descrizione">Descrizione</label>
          <textarea 
            id="descrizione" 
            v-model="formData.descrizione" 
            placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
          ></textarea>
        </div>

        <div class="form-group">
          <label>Allegati</label>
          <div class="file-upload">
            <input type="file" @change="handleFileUpload" />
          </div>
        </div>

        <button type="submit" class="btn-send">INVIA</button>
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

// Gestione caricamento file
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  formData.allegato = file;
};

// Logica di invio (placeholder)
const handleSubmit = () => {
  console.log('Dati del form pronti per l\'invio:', formData);
  alert('Richiesta pronta per l\'invio (controlla la console)');
};
</script>

<style scoped>
.container {
  font-family: Arial, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  color: #333;
}

.header {
  text-align: center;
  border-bottom: 1px solid #ccc;
  padding-bottom: 10px;
  margin-bottom: 20px;
}

.logo {
  font-size: 24px;
  letter-spacing: 2px;
  font-weight: normal;
}

.title {
  font-size: 18px;
  font-weight: normal;
  margin-bottom: 25px;
}

.form-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
}

label {
  font-size: 14px;
  margin-bottom: 5px;
}

.required {
  color: #e53935;
  margin-left: 2px;
}

.hint {
  font-size: 12px;
  color: #666;
  margin-bottom: 5px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  padding: 10px;
  border: 1px solid #333;
  font-size: 14px;
  outline: none;
}

textarea {
  min-height: 100px;
  resize: vertical;
}

.row {
  display: flex;
  gap: 15px;
}

.flex-1 {
  flex: 1;
}

.phone-input {
  display: flex;
  gap: 10px;
}

.phone-input select {
  width: 30%;
}

.phone-prefix {
  display: flex;
  align-items: center;
  border: 1px solid #333;
  flex: 1;
}

.phone-prefix span {
  padding: 0 10px;
  border-right: 1px solid #ccc;
  font-size: 14px;
}

.phone-prefix input {
  border: none;
  width: 100%;
  padding: 10px;
}

.file-upload {
  border: 1px solid #333;
  padding: 10px;
}

.btn-send {
  background-color: #000;
  color: #fff;
  border: none;
  padding: 12px 40px;
  font-size: 14px;
  cursor: pointer;
  font-weight: bold;
  margin-top: 10px;
}

.btn-send:hover {
  background-color: #333;
}
</style>
