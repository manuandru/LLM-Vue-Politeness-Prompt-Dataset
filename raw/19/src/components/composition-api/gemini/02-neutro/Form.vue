<template>
  <div class="form-wrapper">
    <h2 class="form-title">Posta un nuovo ticket</h2>

    <form @submit.prevent="submitForm">
      
      <div class="form-group">
        <label for="title">Titolo del ticket <span class="required">*</span></label>
        <input 
          type="text" 
          id="title" 
          v-model="formData.title" 
          class="form-control"
        >
      </div>

      <div class="form-group">
        <label for="department">Motivo del contatto <span class="required">*</span></label>
        <div class="select-wrapper">
          <select 
            id="department" 
            v-model="formData.department" 
            class="form-control"
            :class="{ 'placeholder-selected': formData.department === defaultDepartment }"
          >
            <option :value="defaultDepartment" disabled selected>Seleziona dipartimento</option>
            <option v-for="option in departmentOptions" :key="option" :value="option">
              {{ option }}
            </option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label for="message">Messaggio del ticket <span class="required">*</span></label>
        <textarea 
          id="message" 
          v-model="formData.message" 
          class="form-control textarea-control"
          rows="5"
        ></textarea>
      </div>

      <div class="form-group">
        <label for="attachment">Allegato</label>
        <div class="file-input-wrapper">
          <input 
            type="file" 
            id="attachment" 
            @change="handleFileUpload" 
            class="file-input-native"
          >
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
import { reactive, ref } from 'vue';

// Opzioni del menu a tendina come da richiesta
const defaultDepartment = "Seleziona dipartimento";
const departmentOptions = [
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

// Stato del form utilizzando la Composition API
const formData = reactive({
  title: '',
  department: defaultDepartment,
  message: '',
  file: null
});

// Gestione mock del caricamento file
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  formData.file = file;
};

// Funzione mock di invio (non richiesta logica reale)
const submitForm = () => {
  console.log('Form inviato:', formData);
};
</script>

<style scoped>
/* Contenitore principale Grigio */
.form-wrapper {
  background-color: #f4f4f4; /* Colore di sfondo fedele all'immagine */
  padding: 30px 40px;
  width: 100%;
  max-width: 800px; /* Larghezza ragionevole per un form desktop */
  margin: 0 auto;
  border-radius: 4px; /* Leggero arrotondamento agli angoli del box */
}

/* Tipografia Titolo */
.form-title {
  font-family: 'Montserrat', sans-serif;
  font-weight: 700;
  font-size: 24px;
  color: #212529;
  margin-top: 0;
  margin-bottom: 25px;
}

/* Spaziatura Gruppi Form */
.form-group {
  margin-bottom: 20px;
}

/* Etichette (Labels) */
label {
  display: block;
  font-weight: 400;
  color: #333;
  margin-bottom: 8px;
  font-size: 15px;
}

.required {
  color: #333; /* Nell'immagine l'asterisco è nero/scuro, non rosso */
}

/* Stile Input e Select condiviso */
.form-control {
  width: 100%;
  padding: 12px 15px;
  font-family: 'Montserrat', sans-serif;
  font-size: 15px;
  color: #555;
  background-color: #ffffff;
  border: 1px solid #e1e1e1; /* Bordo molto sottile e chiaro */
  border-radius: 4px;
  outline: none;
  transition: border-color 0.2s;
}

.form-control:focus {
  border-color: #bbb;
}

/* Select styling specifico per rimuovere stili nativi indesiderati */
select.form-control {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%23333%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E");
  background-repeat: no-repeat;
  background-position: right 15px top 50%;
  background-size: 10px auto;
  cursor: pointer;
  color: #555;
}

/* Colore grigio più chiaro se è selezionato il placeholder */
.placeholder-selected {
  color: #757575;
}

/* Textarea */
.textarea-control {
  resize: vertical;
  min-height: 100px;
}

/* Input File - Simulazione dell'aspetto browser standard all'interno di un box bianco */
.file-input-wrapper {
  background-color: #fff;
  border: 1px solid #e1e1e1;
  border-radius: 4px;
  padding: 6px; /* Padding ridotto per matchare l'input file nativo */
}

.file-input-native {
  width: 100%;
  font-family: 'Montserrat', sans-serif;
  font-size: 14px;
  color: #555;
}

/* Stile per il selettore file nativo di Chrome/Edge per renderlo grigio come nell'immagine */
::file-selector-button {
  background-color: #efefef;
  border: 1px solid #767676; /* Bordo grigio standard */
  border: none; /* Rimuoviamo il bordo per renderlo più simile all'immagine flat */
  background: #e9e9e9;
  padding: 5px 10px;
  border-radius: 2px;
  margin-right: 10px;
  font-family: 'Montserrat', sans-serif;
  color: #000;
  cursor: pointer;
}

/* Help text sotto l'input file */
.help-text {
  font-size: 14px;
  color: #333; /* Grigio scuro */
  margin-top: 8px;
  margin-bottom: 0;
}

/* Bottone di Invio */
.submit-btn {
  display: block;
  width: 100%;
  background-color: #212529; /* Grigio molto scuro / quasi nero */
  color: white;
  border: none;
  padding: 15px;
  font-size: 16px;
  font-family: 'Montserrat', sans-serif;
  font-weight: 500;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 30px;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #32383e;
}
</style>