<script setup>
import { ref } from 'vue';

const ticketTitle = ref('');
const contactReason = ref('');
const ticketMessage = ref('');
const attachment = ref(null);
const fileName = ref('Nessun file selezionato');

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
    attachment.value = file;
    fileName.value = file.name;
  } else {
    attachment.value = null;
    fileName.value = 'Nessun file selezionato';
  }
};

const handleSubmit = () => {
  // Logica di invio non implementata come richiesto
  console.log('Form submission');
};
</script>

<template>
  <div class="form-container">
    <h1 class="form-title">Posta un nuovo ticket</h1>
    
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="ticket-title" class="form-label">
          Titolo del ticket <span class="required">*</span>
        </label>
        <input
          id="ticket-title"
          v-model="ticketTitle"
          type="text"
          class="form-input"
        />
      </div>

      <div class="form-group">
        <label for="contact-reason" class="form-label">
          Motivo del contatto <span class="required">*</span>
        </label>
        <select
          id="contact-reason"
          v-model="contactReason"
          class="form-select"
        >
          <option
            v-for="dept in departments"
            :key="dept"
            :value="dept"
          >
            {{ dept }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="ticket-message" class="form-label">
          Messaggio del ticket <span class="required">*</span>
        </label>
        <textarea
          id="ticket-message"
          v-model="ticketMessage"
          class="form-textarea"
        ></textarea>
      </div>

      <div class="form-group">
        <label class="form-label">Allegato</label>
        <div class="file-input-wrapper">
          <label for="file-input" class="file-input-button">
            Scegli file
          </label>
          <input
            id="file-input"
            type="file"
            accept=".jpg,.doc,.pdf,.jpeg,.png"
            class="file-input-hidden"
            @change="handleFileChange"
          />
          <span class="file-input-label">{{ fileName }}</span>
        </div>
        <p class="file-info">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

      <button type="submit" class="submit-button">
        Conferma apertura ticket
      </button>
    </form>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap');

* {
  box-sizing: border-box;
}

.form-container {
  font-family: 'Montserrat', sans-serif;
  max-width: 1350px;
  margin: 0 auto;
  padding: 40px;
  background-color: #e8e8e8;
}

.form-title {
  font-size: 36px;
  font-weight: 600;
  color: #2d2d2d;
  margin: 0 0 40px 0;
  font-family: 'Montserrat', sans-serif;
}

.form-group {
  margin-bottom: 32px;
}

.form-label {
  display: block;
  font-size: 16px;
  font-weight: 600;
  color: #2d2d2d;
  margin-bottom: 12px;
  font-family: 'Montserrat', sans-serif;
}

.required {
  color: #2d2d2d;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 14px 16px;
  font-size: 16px;
  font-family: 'Montserrat', sans-serif;
  border: 1px solid #d0d0d0;
  border-radius: 4px;
  background-color: #ffffff;
  color: #2d2d2d;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #a0a0a0;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 16px center;
  background-size: 20px;
  padding-right: 45px;
  color: #808080;
  cursor: pointer;
}

.form-textarea {
  min-height: 120px;
  resize: vertical;
  font-family: 'Montserrat', sans-serif;
}

.file-input-wrapper {
  display: flex;
  align-items: center;
  gap: 12px;
}

.file-input-button {
  display: inline-block;
  padding: 10px 24px;
  font-size: 14px;
  font-weight: 600;
  font-family: 'Montserrat', sans-serif;
  color: #2d2d2d;
  background-color: #ffffff;
  border: 1px solid #d0d0d0;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
  white-space: nowrap;
}

.file-input-button:hover {
  background-color: #f5f5f5;
}

.file-input-hidden {
  display: none;
}

.file-input-label {
  font-size: 14px;
  font-family: 'Montserrat', sans-serif;
  color: #666666;
}

.file-info {
  margin: 8px 0 0 0;
  font-size: 13px;
  font-family: 'Montserrat', sans-serif;
  color: #666666;
}

.submit-button {
  width: 100%;
  padding: 18px 24px;
  font-size: 16px;
  font-weight: 600;
  font-family: 'Montserrat', sans-serif;
  color: #ffffff;
  background-color: #2d2d2d;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
  margin-top: 12px;
}

.submit-button:hover {
  background-color: #1a1a1a;
}

.submit-button:active {
  background-color: #000000;
}
</style>