<template>
  <div class="form-container">
    <h1 class="form-title">Posta un nuovo ticket</h1>
    
    <form @submit.prevent="handleSubmit">
      <!-- Titolo del ticket -->
      <div class="form-group">
        <label class="form-label">
          Titolo del ticket <span class="required">*</span>
        </label>
        <input 
          type="text" 
          v-model="formData.title"
          class="form-input"
        />
      </div>

      <!-- Motivo del contatto -->
      <div class="form-group">
        <label class="form-label">
          Motivo del contatto <span class="required">*</span>
        </label>
        <select 
          v-model="formData.department"
          class="form-select"
        >
          <option value="">Seleziona dipartimento</option>
          <option value="info-tecniche">Info tecniche sui prodotti</option>
          <option value="cambio-taglia">Cambio taglia</option>
          <option value="prodotto-errato">Prodotto errato / non conforme</option>
          <option value="info-stato-ordine">Info stato ordine</option>
          <option value="annullamento-modifica">Annullamento / modifica ordine</option>
          <option value="reso">Reso</option>
          <option value="problema-tecnico">Problema tecnico / informatico sito</option>
          <option value="info-sponsorizzazione">Info sponsorizzazione</option>
          <option value="info-rivenditore">Info per diventare rivenditore</option>
          <option value="altro">Altro</option>
        </select>
      </div>

      <!-- Messaggio del ticket -->
      <div class="form-group">
        <label class="form-label">
          Messaggio del ticket <span class="required">*</span>
        </label>
        <textarea 
          v-model="formData.message"
          class="form-textarea"
          rows="5"
        ></textarea>
      </div>

      <!-- Allegato -->
      <div class="form-group">
        <label class="form-label">Allegato</label>
        <div class="file-input-wrapper">
          <input 
            type="file" 
            ref="fileInput"
            @change="handleFileChange"
            class="file-input"
            id="file-upload"
            accept=".jpg,. doc,.pdf,.jpeg,.png"
          />
          <label for="file-upload" class="file-input-label">
            <span class="file-button">Scegli file</span>
            <span class="file-name">{{ fileName }}</span>
          </label>
        </div>
        <p class="file-info">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

      <!-- Submit Button -->
      <button type="submit" class="submit-button">
        Conferma apertura ticket
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const formData = ref({
  title: '',
  department: '',
  message: ''
});

const fileInput = ref(null);
const fileName = ref('Nessun file selezionato');

const handleFileChange = (event) => {
  const file = event. target.files[0];
  if (file) {
    fileName.value = file.name;
  } else {
    fileName.value = 'Nessun file selezionato';
  }
};

const handleSubmit = () => {
  // Logic di invio non implementata come richiesto
  console.log('Form submitted', formData.value);
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap');

* {
  font-family: 'Montserrat', sans-serif;
}

.form-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 50px;
  background-color: #f5f5f5;
}

.form-title {
  font-size: 36px;
  font-weight:  700;
  color: #2d2d2d;
  margin-bottom: 40px;
  font-family: 'Montserrat', sans-serif;
}

.form-group {
  margin-bottom: 30px;
}

.form-label {
  display: block;
  font-size: 16px;
  font-weight: 400;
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
  width:  100%;
  padding: 16px 20px;
  font-size: 16px;
  font-weight: 400;
  color: #2d2d2d;
  background-color: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-sizing: border-box;
  font-family: 'Montserrat', sans-serif;
  outline: none;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  border-color: #d0d0d0;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 16px center;
  background-size: 20px;
  padding-right: 45px;
  color: #808080;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.file-input-wrapper {
  position: relative;
}

.file-input {
  position: absolute;
  width: 0. 1px;
  height: 0.1px;
  opacity: 0;
  overflow:  hidden;
  z-index:  -1;
}

.file-input-label {
  display: flex;
  align-items: center;
  width: 100%;
  padding: 16px 20px;
  background-color: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  cursor: pointer;
  box-sizing: border-box;
}

.file-button {
  display: inline-block;
  padding: 8px 20px;
  background-color: #ffffff;
  border: 1px solid #d0d0d0;
  border-radius: 4px;
  font-size: 14px;
  font-weight:  400;
  color: #2d2d2d;
  font-family: 'Montserrat', sans-serif;
  margin-right: 12px;
}

.file-name {
  font-size: 16px;
  font-weight:  400;
  color: #808080;
  font-family: 'Montserrat', sans-serif;
}

.file-info {
  font-size: 14px;
  font-weight: 400;
  color: #2d2d2d;
  margin-top: 12px;
  margin-bottom: 0;
  font-family: 'Montserrat', sans-serif;
}

.submit-button {
  width: 100%;
  padding: 18px;
  background-color: #2d2d2d;
  color: #ffffff;
  font-size: 16px;
  font-weight:  600;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-family: 'Montserrat', sans-serif;
  margin-top: 20px;
  transition: background-color 0.3s ease;
}

.submit-button:hover {
  background-color:  #1a1a1a;
}
</style>