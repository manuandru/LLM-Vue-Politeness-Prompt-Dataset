<template>
  <div class="form-container">
    <h1 class="form-title">Posta un nuovo ticket</h1>

    <div class="form-group">
      <label class="form-label">Titolo del ticket *</label>
      <input 
        type="text" 
        v-model="ticketTitle" 
        class="form-input"
      />
    </div>

    <div class="form-group">
      <label class="form-label">Motivo del contatto *</label>
      <select v-model="department" class="form-select">
        <option value="">Seleziona dipartimento</option>
        <option value="info-tecniche">Info tecniche sui prodotti</option>
        <option value="cambio-taglia">Cambio taglia</option>
        <option value="prodotto-errato">Prodotto errato / non conforme</option>
        <option value="info-ordine">Info stato ordine</option>
        <option value="annullamento">Annullamento / modifica ordine</option>
        <option value="reso">Reso</option>
        <option value="problema-tecnico">Problema tecnico / informatico sito</option>
        <option value="sponsorizzazione">Info sponsorizzazione</option>
        <option value="rivenditore">Info per diventare rivenditore</option>
        <option value="altro">Altro</option>
      </select>
    </div>

    <div class="form-group">
      <label class="form-label">Messaggio del ticket *</label>
      <textarea 
        v-model="message" 
        class="form-textarea"
        rows="5"
      ></textarea>
    </div>

    <div class="form-group">
      <label class="form-label">Allegato</label>
      <div class="file-input-wrapper">
        <input 
          type="file" 
          ref="fileInput"
          @change="handleFileChange"
          accept=".jpg,. doc,.pdf,. jpeg,.png"
          class="file-input-hidden"
        />
        <button type="button" @click="triggerFileInput" class="file-button">
          Scegli file
        </button>
        <span class="file-label">{{ fileName }}</span>
      </div>
    </div>

    <div class="form-info">
      Tipi supportati: jpg,doc,pdf,jpeg,png
    </div>

    <button type="button" class="submit-button">
      Conferma apertura ticket
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const ticketTitle = ref('');
const department = ref('');
const message = ref('');
const fileName = ref('Nessun file selezionato');
const fileInput = ref(null);

const triggerFileInput = () => {
  fileInput.value.click();
};

const handleFileChange = (event) => {
  const file = event.target.files[0];
  if (file) {
    fileName.value = file. name;
  } else {
    fileName.value = 'Nessun file selezionato';
  }
};
</script>

<style scoped>
.form-container {
  max-width: 1300px;
  margin: 0 auto;
  padding: 40px;
  background-color: #f0f0f0;
  font-family: 'Montserrat', sans-serif;
}

.form-title {
  font-family: 'Montserrat', sans-serif;
  font-size: 36px;
  font-weight:  600;
  color: #2d2d2d;
  margin:  0 0 40px 0;
}

.form-group {
  margin-bottom: 30px;
}

.form-label {
  display: block;
  font-family: 'Montserrat', sans-serif;
  font-size: 16px;
  font-weight:  400;
  color: #2d2d2d;
  margin-bottom: 12px;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  font-family: 'Montserrat', sans-serif;
  font-size: 16px;
  padding: 16px 20px;
  border: 1px solid #d0d0d0;
  border-radius: 8px;
  background-color: #ffffff;
  color: #2d2d2d;
  box-sizing: border-box;
  outline: none;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  border-color:  #a0a0a0;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg width='12' height='8' viewBox='0 0 12 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M1 1L6 6L11 1' stroke='%232d2d2d' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 20px center;
  padding-right: 50px;
  color: #777777;
  cursor: pointer;
}

.form-select:not([value=""]) {
  color: #2d2d2d;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  line-height: 1.5;
}

.file-input-wrapper {
  display: flex;
  align-items: center;
  padding: 16px 20px;
  border: 1px solid #d0d0d0;
  border-radius: 8px;
  background-color: #ffffff;
}

.file-input-hidden {
  display: none;
}

.file-button {
  font-family: 'Montserrat', sans-serif;
  font-size: 14px;
  font-weight:  500;
  padding: 8px 20px;
  background-color:  #ffffff;
  border: 1px solid #b0b0b0;
  border-radius: 4px;
  color: #2d2d2d;
  cursor: pointer;
  margin-right: 12px;
  white-space: nowrap;
}

.file-button:hover {
  background-color: #f8f8f8;
}

.file-label {
  font-family: 'Montserrat', sans-serif;
  font-size: 14px;
  color: #777777;
}

.form-info {
  font-family: 'Montserrat', sans-serif;
  font-size: 14px;
  color: #5d5d5d;
  margin-bottom: 30px;
}

.submit-button {
  width: 100%;
  font-family: 'Montserrat', sans-serif;
  font-size: 18px;
  font-weight: 600;
  padding: 20px;
  background-color: #2d2d2d;
  color: #ffffff;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color:  #1a1a1a;
}
</style>