<script setup>
import { reactive } from 'vue';

// Definizione dei dati reattivi del form
const formData = reactive({
  title: '',
  department: 'Seleziona dipartimento', // Valore di default come richiesto
  message: '',
  file: null
});

// Lista delle opzioni per il menu a tendina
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

// Funzione placeholder per la gestione del file (opzionale per logica futura)
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  formData.file = file;
};

// Funzione placeholder per il submit
const submitTicket = () => {
  console.log('Ticket inviato:', formData);
};
</script>

<template>
  <div class="ticket-form-container">
    <h2 class="form-title">Posta un nuovo ticket</h2>

    <form @submit.prevent="submitTicket" class="ticket-form">
      
      <div class="form-group">
        <label for="ticket-title">Titolo del ticket <span>*</span></label>
        <input 
          type="text" 
          id="ticket-title" 
          v-model="formData.title" 
          class="form-control"
        />
      </div>

      <div class="form-group">
        <label for="ticket-dept">Motivo del contatto <span>*</span></label>
        <div class="select-wrapper">
          <select 
            id="ticket-dept" 
            v-model="formData.department" 
            class="form-control"
          >
            <option 
              v-for="dept in departments" 
              :key="dept" 
              :value="dept"
              :disabled="dept === 'Seleziona dipartimento' && formData.department !== 'Seleziona dipartimento'"
            >
              {{ dept }}
            </option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label for="ticket-message">Messaggio del ticket <span>*</span></label>
        <textarea 
          id="ticket-message" 
          v-model="formData.message" 
          class="form-control textarea-resize" 
          rows="5"
        ></textarea>
      </div>

      <div class="form-group">
        <label for="ticket-file">Allegato</label>
        <input 
          type="file" 
          id="ticket-file" 
          @change="handleFileUpload" 
          class="form-control file-input"
        />
        <p class="file-support-text">Tipi supportati: jpg,doc,pdf,jpeg,png</p>
      </div>

      <button type="submit" class="submit-btn">
        Conferma apertura ticket
      </button>

    </form>
  </div>
</template>

<style scoped>
/* Importazione Font Montserrat */
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&display=swap');

/* Reset e Stile Container */
* {
  box-sizing: border-box;
}

.ticket-form-container {
  font-family: 'Montserrat', sans-serif;
  background-color: #f4f4f4; /* Colore sfondo fedele all'immagine */
  padding: 30px;
  max-width: 800px; /* Larghezza ragionevole per un form desktop */
  margin: 0 auto;
  color: #333;
}

/* Titolo */
.form-title {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 25px;
  color: #2c2c2c;
}

/* Gruppi e Label */
.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  font-size: 15px;
  color: #444;
  margin-bottom: 8px;
  font-weight: 400;
}

label span {
  /* L'asterisco nell'immagine sembra solo testo normale, ma qui lo gestisco se serve stile diverso */
}

/* Input Styles (Text, Select, Textarea) */
.form-control {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #e1e1e1; /* Bordo grigio chiaro */
  border-radius: 5px; /* Angoli arrotondati */
  background-color: #ffffff;
  font-family: 'Montserrat', sans-serif;
  font-size: 15px;
  color: #555;
  outline: none;
  transition: border-color 0.2s;
}

.form-control:focus {
  border-color: #bbb;
}

/* Specifiche Textarea */
.textarea-resize {
  resize: vertical; /* Permette resize solo verticale come standard */
  min-height: 100px;
}

/* Specifiche File Input */
.file-input {
  padding: 8px; /* Un po' meno padding per allineare il bottone nativo */
  background-color: #fff;
  cursor: pointer;
}

/* Il testo di supporto sotto l'input file */
.file-support-text {
  font-size: 13px;
  color: #666;
  margin-top: 8px;
  margin-bottom: 0;
}

/* Bottone Submit */
.submit-btn {
  width: 100%;
  background-color: #212529; /* Grigio molto scuro / quasi nero */
  color: #ffffff;
  border: none;
  padding: 15px;
  font-size: 16px;
  font-family: 'Montserrat', sans-serif;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 10px;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #32383e;
}

/* Fix per dropdown arrow (opzionale per uniformità browser) */
select.form-control {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%23333' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 15px center;
  background-size: 12px;
}
</style>