<template>
  <div class="ticket-form">
    <h1>Posta un nuovo ticket</h1>
    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="ticket-title">Titolo del ticket *</label>
        <input
          id="ticket-title"
          v-model="ticket.title"
          type="text"
          placeholder="Inserisci il titolo"
          required
        />
      </div>

      <div class="form-group">
        <label for="contact-reason">Motivo del contatto *</label>
        <select
          id="contact-reason"
          v-model="ticket.contactReason"
          required
        >
          <option value="">Seleziona dipartimento</option>
          <option value="info-tecniche">Info tecniche sui prodotti</option>
          <option value="cambio-taglia">Cambio taglia</option>
          <option value="prodotto-errato">Prodotto errato / non conforme</option>
          <option value="info-stato-ordine">Info stato ordine</option>
          <option value="annullamento-ordine">Annullamento / modifica ordine</option>
          <option value="reso">Reso</option>
          <option value="problema-tecnico">Problema tecnico / informatico sito</option>
          <option value="info-sponsorizzazione">Info sponsorizzazione</option>
          <option value="diventare-rivenditore">Info per diventare rivenditore</option>
          <option value="altro">Altro</option>
        </select>
      </div>

      <div class="form-group">
        <label for="ticket-message">Messaggio del ticket *</label>
        <textarea
          id="ticket-message"
          v-model="ticket.message"
          placeholder="Descrivi il tuo problema"
          required
        ></textarea>
      </div>

      <div class="form-group">
        <label for="ticket-attachment">Allegato</label>
        <input
          id="ticket-attachment"
          type="file"
          @change="handleFileUpload"
        />
        <p v-if="fileName">File selezionato: {{ fileName }}</p>
      </div>

      <button type="submit" class="submit-btn">Conferma apertura ticket</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// Stato del form
const ticket = ref({
  title: '',
  contactReason: '',
  message: '',
});

// Stato per il nome del file
const fileName = ref('');

// Gestione del caricamento del file
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  if (file) {
    fileName.value = file.name;
  } else {
    fileName.value = '';
  }
};

// Funzione per il submit del form
const submitForm = () => {
  console.log(ticket.value);
  alert('Ticket inviato!');
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap');

* {
  font-family: 'Montserrat', sans-serif;
}

.ticket-form {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

h1 {
  text-align: center;
  font-size: 24px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  font-size: 16px;
  display: block;
  margin-bottom: 5px;
}

input[type="text"],
select,
textarea,
input[type="file"] {
  width: 100%;
  padding: 10px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

textarea {
  resize: vertical;
  height: 150px;
}

button.submit-btn {
  width: 100%;
  padding: 10px;
  background-color: #333;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
}

button.submit-btn:hover {
  background-color: #444;
}

input[type="file"] {
  padding: 5px;
}

p {
  font-size: 14px;
  color: #666;
}
</style>