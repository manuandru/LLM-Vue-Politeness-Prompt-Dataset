<script setup>
import { ref } from 'vue';

const ticketTitle = ref('');
const contactReason = ref('');
const ticketMessage = ref('');
const selectedFile = ref(null);
const fileInputRef = ref(null);

const departments = [
  'Seleziona dipartimento',
  'Info tecniche sui prodotti',
  'Cambio taglia',
  'Prodotto errato / non conforme',
  'Info stato ordine',
  'Annullamento / modifica ordine',
  'Reso',
  'Problema tecnico / informatico sito',
  'Info sponsorizzazione',
  'Info per diventare rivenditore',
  'Altro'
];

const handleFileChange = (event) => {
  const file = event.target.files[0];
  if (file) {
    selectedFile.value = file;
  }
};

const handleFileButtonClick = () => {
  fileInputRef.value.click();
};

const handleSubmit = () => {
  // Submit logic would go here
  console.log('Form submitted');
};
</script>

<template>
  <div class="form-container">
    <h1 class="form-title">Posta un nuovo ticket</h1>
    
    <div class="form-group">
      <label class="form-label">
        Titolo del ticket <span class="required">*</span>
      </label>
      <input 
        v-model="ticketTitle"
        type="text" 
        class="form-input"
      />
    </div>

    <div class="form-group">
      <label class="form-label">
        Motivo del contatto <span class="required">*</span>
      </label>
      <select 
        v-model="contactReason"
        class="form-select"
      >
        <option v-for="dept in departments" :key="dept" :value="dept">
          {{ dept }}
        </option>
      </select>
    </div>

    <div class="form-group">
      <label class="form-label">
        Messaggio del ticket <span class="required">*</span>
      </label>
      <textarea 
        v-model="ticketMessage"
        class="form-textarea"
      ></textarea>
    </div>

    <div class="form-group">
      <label class="form-label">Allegato</label>
      <div class="file-input-wrapper">
        <button 
          type="button"
          class="file-button"
          @click="handleFileButtonClick"
        >
          Scegli file
        </button>
        <span class="file-name">
          {{ selectedFile ? selectedFile.name : 'Nessun file selezionato' }}
        </span>
        <input 
          ref="fileInputRef"
          type="file"
          class="file-input-hidden"
          accept=".jpg,.doc,.pdf,.jpeg,.png"
          @change="handleFileChange"
        />
      </div>
      <p class="file-hint">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
    </div>

    <button 
      type="button"
      class="submit-button"
      @click="handleSubmit"
    >
      Conferma apertura ticket
    </button>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap');

* {
  font-family: 'Montserrat', sans-serif;
}

.form-container {
  max-width: 1344px;
  margin: 0 auto;
  padding: 48px;
  background-color: #f5f5f5;
}

.form-title {
  font-size: 36px;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0 0 32px 0;
}

.form-group {
  margin-bottom: 32px;
}

.form-label {
  display: block;
  font-size: 16px;
  font-weight: 400;
  color: #1a1a1a;
  margin-bottom: 12px;
}

.required {
  color: #1a1a1a;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 16px 20px;
  font-size: 16px;
  font-weight: 400;
  color: #1a1a1a;
  background-color: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-sizing: border-box;
  font-family: 'Montserrat', sans-serif;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #b0b0b0;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg width='14' height='8' viewBox='0 0 14 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M1 1L7 7L13 1' stroke='%231a1a1a' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 20px center;
  padding-right: 50px;
  cursor: pointer;
  color: #666666;
}

.form-textarea {
  min-height: 120px;
  resize: vertical;
}

.file-input-wrapper {
  display: flex;
  align-items: center;
  padding: 12px 16px;
  background-color: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
}

.file-button {
  padding: 8px 20px;
  font-size: 14px;
  font-weight: 500;
  color: #1a1a1a;
  background-color: #f0f0f0;
  border: 1px solid #d0d0d0;
  border-radius: 4px;
  cursor: pointer;
  font-family: 'Montserrat', sans-serif;
  white-space: nowrap;
}

.file-button:hover {
  background-color: #e8e8e8;
}

.file-name {
  margin-left: 16px;
  font-size: 14px;
  color: #666666;
}

.file-input-hidden {
  display: none;
}

.file-hint {
  margin-top: 8px;
  font-size: 14px;
  color: #666666;
  font-weight: 400;
}

.submit-button {
  width: 100%;
  padding: 18px 32px;
  font-size: 16px;
  font-weight: 600;
  color: #ffffff;
  background-color: #2d2d2d;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-family: 'Montserrat', sans-serif;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #1a1a1a;
}
</style>