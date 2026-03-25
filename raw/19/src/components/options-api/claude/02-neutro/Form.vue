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
        <label for="ticket-message" class="form-label">
          Messaggio del ticket <span class="required">*</span>
        </label>
        <textarea
          id="ticket-message"
          v-model="ticketMessage"
          class="form-textarea"
          rows="5"
        ></textarea>
      </div>

      <div class="form-group">
        <label for="attachment" class="form-label">Allegato</label>
        <div class="file-input-wrapper">
          <input
            id="attachment"
            type="file"
            @change="handleFileChange"
            accept=".jpg,. doc,.pdf,.jpeg,.png"
            class="file-input"
          />
          <label for="attachment" class="file-label">
            <span class="file-button">Scegli file</span>
            <span class="file-text">{{ fileName }}</span>
          </label>
        </div>
        <p class="file-help-text">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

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
      contactReason: '',
      ticketMessage: '',
      fileName: 'Nessun file selezionato'
    }
  },
  methods: {
    handleSubmit() {
      // Logica di invio del form non implementata
      console.log('Form submitted')
    },
    handleFileChange(event) {
      const file = event.target.files[0]
      if (file) {
        this.fileName = file. name
      } else {
        this.fileName = 'Nessun file selezionato'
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
  max-width: 1300px;
  margin: 0 auto;
  padding: 40px;
  background-color: #e8e8e8;
}

.form-title {
  font-size: 36px;
  font-weight:  600;
  color: #2d2d2d;
  margin:  0 0 40px 0;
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
  font-family:  'Montserrat', sans-serif;
}

.required {
  color: #2d2d2d;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 16px 20px;
  font-size: 16px;
  font-weight: 400;
  color: #2d2d2d;
  background-color: #ffffff;
  border: 1px solid #d1d1d1;
  border-radius: 6px;
  box-sizing: border-box;
  font-family: 'Montserrat', sans-serif;
  outline: none;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  border-color: #b0b0b0;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 16px center;
  background-size: 20px;
  padding-right: 45px;
  cursor: pointer;
  color: #757575;
}

.form-select option:first-child {
  color: #757575;
}

.form-select option:not(:first-child) {
  color: #2d2d2d;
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
  opacity: 0;
  width: 0;
  height: 0;
}

.file-label {
  display: flex;
  align-items: center;
  width: 100%;
  padding:  16px 20px;
  background-color: #ffffff;
  border: 1px solid #d1d1d1;
  border-radius: 6px;
  cursor: pointer;
  box-sizing: border-box;
}

.file-button {
  display: inline-block;
  padding: 8px 16px;
  background-color: #f5f5f5;
  border: 1px solid #c8c8c8;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 400;
  color: #2d2d2d;
  font-family: 'Montserrat', sans-serif;
  margin-right: 12px;
}

.file-text {
  font-size:  14px;
  font-weight: 400;
  color: #757575;
  font-family:  'Montserrat', sans-serif;
}

.file-help-text {
  margin:  10px 0 0 0;
  font-size: 14px;
  font-weight: 400;
  color: #5a5a5a;
  font-family: 'Montserrat', sans-serif;
}

.submit-button {
  width: 100%;
  padding: 18px 20px;
  font-size:  18px;
  font-weight: 600;
  color: #ffffff;
  background-color: #2d2d2d;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-family: 'Montserrat', sans-serif;
  margin-top: 20px;
  transition: background-color 0.2s ease;
}

.submit-button:hover {
  background-color: #1a1a1a;
}

.submit-button:active {
  background-color: #000000;
}
</style>