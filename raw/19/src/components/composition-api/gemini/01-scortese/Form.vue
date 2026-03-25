<template>
  <div class="form-container">
    <h2 class="form-title">Posta un nuovo ticket</h2>

    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="title">Titolo del ticket <span>*</span></label>
        <input 
          type="text" 
          id="title" 
          v-model="formData.title" 
          class="form-control"
          required
        />
      </div>

      <div class="form-group">
        <label for="reason">Motivo del contatto <span>*</span></label>
        <div class="select-wrapper">
          <select 
            id="reason" 
            v-model="formData.reason" 
            class="form-control"
            required
          >
            <option disabled value="">Seleziona dipartimento</option>
            <option v-for="option in reasonOptions" :key="option" :value="option">
              {{ option }}
            </option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label for="message">Messaggio del ticket <span>*</span></label>
        <textarea 
          id="message" 
          v-model="formData.message" 
          class="form-control textarea"
          rows="5"
          required
        ></textarea>
      </div>

      <div class="form-group">
        <label for="attachment">Allegato</label>
        <div class="file-input-wrapper">
          <input 
            type="file" 
            id="attachment" 
            @change="handleFileUpload" 
            class="form-control-file"
          />
        </div>
        <p class="help-text">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

      <button type="submit" class="submit-btn">
        Conferma apertura ticket
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// Opzioni del menu a tendina come da richiesta
const reasonOptions = [
  "Info tecniche sui prodotti",
  "Cambio taglia",
  "Prodotto errato / non conforme",
  "Info stato ordine",
  "Annullamento / modifica ordine",
  "Reso",
  "Problema tecnico / informatico sito",
  "Info sponsorizzazione",
  "Info per diventare rivenditore",
  "Altro"
];

// Stato reattivo del form
const formData = ref({
  title: '',
  reason: '', // Il valore vuoto attiverà il placeholder "Seleziona dipartimento"
  message: '',
  file: null
});

// Gestione caricamento file
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  formData.value.file = file;
};

// Funzione placeholder per l'invio (logica non richiesta ma predisposta)
const submitForm = () => {
  console.log('Form inviato:', formData.value);
};
</script>

<style scoped>
/* Importazione Font Montserrat */
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap');

* {
  box-sizing: border-box;
}

.form-container {
  font-family: 'Montserrat', sans-serif;
  background-color: #f4f4f4; /* Colore sfondo grigio chiaro dell'immagine */
  padding: 30px;
  max-width: 800px;
  margin: 0 auto;
  border-radius: 4px;
  color: #333;
}

.form-title {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 25px;
  color: #212529;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-size: 15px;
  color: #444;
  font-weight: 400;
}

/* L'asterisco nell'immagine è semplice testo */
label span {
  font-size: 14px;
}

.form-control {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-family: 'Montserrat', sans-serif;
  font-size: 15px;
  background-color: #fff;
  color: #495057;
  outline: none;
  transition: border-color 0.2s;
}

.form-control:focus {
  border-color: #aaa;
}

/* Stile specifico per la textarea */
.textarea {
  resize: vertical;
  min-height: 100px;
}

/* Stile dropdown */
select.form-control {
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%23333%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E");
  background-repeat: no-repeat;
  background-position: right 15px top 50%;
  background-size: 10px auto;
  cursor: pointer;
}

/* Wrapper per l'input file per replicare il box bianco */
.file-input-wrapper {
  background-color: #fff;
  border: 1px solid #ddd;
  border-radius: 5px;
  padding: 6px;
}

.form-control-file {
  width: 100%;
  font-family: 'Montserrat', sans-serif;
  font-size: 14px;
}

/* Stile input file nativo per avvicinarsi all'immagine */
::file-selector-button {
  font-family: 'Montserrat', sans-serif;
  padding: 5px 10px;
  margin-right: 10px;
  border: 1px solid #ddd;
  background-color: #efefef;
  color: #333;
  border-radius: 2px;
  cursor: pointer;
}

.help-text {
  margin-top: 8px;
  font-size: 14px;
  color: #333;
}

.submit-btn {
  width: 100%;
  padding: 15px;
  background-color: #212529; /* Colore scuro del bottone */
  color: #fff;
  border: none;
  border-radius: 5px;
  font-size: 16px;
  font-family: 'Montserrat', sans-serif;
  cursor: pointer;
  margin-top: 20px;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #343a40;
}
</style>