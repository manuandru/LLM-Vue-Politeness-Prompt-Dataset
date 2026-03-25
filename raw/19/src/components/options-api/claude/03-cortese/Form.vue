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
          class="form-input" 
          v-model="ticketTitle"
        />
      </div>

      <!-- Motivo del contatto -->
      <div class="form-group">
        <label class="form-label">
          Motivo del contatto <span class="required">*</span>
        </label>
        <select 
          class="form-select" 
          v-model="department"
        >
          <option value="">Seleziona dipartimento</option>
          <option value="info-prodotti">Info tecniche sui prodotti</option>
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

      <!-- Messaggio del ticket -->
      <div class="form-group">
        <label class="form-label">
          Messaggio del ticket <span class="required">*</span>
        </label>
        <textarea 
          class="form-textarea" 
          v-model="message"
          rows="5"
        ></textarea>
      </div>

      <!-- Allegato -->
      <div class="form-group">
        <label class="form-label">Allegato</label>
        <div class="file-input-wrapper">
          <input 
            type="file" 
            id="file-upload" 
            class="file-input-hidden"
            @change="handleFileChange"
            accept=".jpg,. doc,.pdf,.jpeg,.png"
          />
          <label for="file-upload" class="file-input-button">
            Scegli file
          </label>
          <span class="file-input-text">{{ fileName }}</span>
        </div>
        <p class="file-info">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

      <!-- Submit button -->
      <button type="submit" class="submit-button">
        Conferma apertura ticket
      </button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    return {
      ticketTitle: '',
      department: '',
      message: '',
      fileName: 'Nessun file selezionato'
    }
  },
  methods: {
    handleSubmit() {
      // Logica di invio non implementata come richiesto
      console.log('Form submitted');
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
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap');

* {
  font-family: 'Montserrat', sans-serif;
}

.form-container {
  background-color: #f0f0f0;
  padding: 40px 48px;
  min-height: 100vh;
}

.form-title {
  font-size: 36px;
  font-weight:  700;
  color: #2d2d2d;
  margin:  0 0 40px 0;
}

.form-group {
  margin-bottom: 32px;
}

.form-label {
  display: block;
  font-size: 16px;
  font-weight:  400;
  color: #2d2d2d;
  margin-bottom: 12px;
}

.required {
  color: #2d2d2d;
}

.form-input,
.form-select,
.form-textarea {
  width:  100%;
  padding: 14px 20px;
  font-size: 16px;
  font-weight: 400;
  color: #2d2d2d;
  background-color: #ffffff;
  border: 1px solid #d9d9d9;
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
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg width='14' height='8' viewBox='0 0 14 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3e%3cpath d='M1 1L7 7L13 1' stroke='%232d2d2d' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 20px center;
  padding-right: 45px;
  cursor: pointer;
  color: #808080;
}

.form-select:not([value=""]) {
  color: #2d2d2d;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.file-input-wrapper {
  display: flex;
  align-items: center;
  padding: 14px 20px;
  background-color: #ffffff;
  border: 1px solid #d9d9d9;
  border-radius: 8px;
}

.file-input-hidden {
  display: none;
}

.file-input-button {
  padding: 8px 20px;
  font-size: 14px;
  font-weight:  400;
  color: #2d2d2d;
  background-color: #e8e8e8;
  border: 1px solid #c0c0c0;
  border-radius: 4px;
  cursor: pointer;
  font-family: 'Montserrat', sans-serif;
  white-space: nowrap;
}

.file-input-button:hover {
  background-color: #d8d8d8;
}

.file-input-text {
  margin-left: 16px;
  font-size:  16px;
  font-weight:  400;
  color: #808080;
}

.file-info {
  margin-top: 10px;
  font-size:  14px;
  font-weight: 400;
  color: #5a5a5a;
}

.submit-button {
  width: 100%;
  padding:  18px;
  font-size:  18px;
  font-weight: 600;
  color: #ffffff;
  background-color: #2d2d2d;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-family: 'Montserrat', sans-serif;
  transition: background-color 0.3s ease;
}

.submit-button:hover {
  background-color: #1a1a1a;
}

.submit-button:active {
  background-color: #0d0d0d;
}
</style>