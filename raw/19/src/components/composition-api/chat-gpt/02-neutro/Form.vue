<template>
  <div class="ticket-form-container">
    <h1>Posta un nuovo ticket</h1>
    
    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="ticketTitle">Titolo del ticket *</label>
        <input 
          type="text" 
          id="ticketTitle" 
          v-model="form.title" 
          placeholder="Inserisci il titolo del ticket" 
          required 
        />
      </div>
      
      <div class="form-group">
        <label for="contactReason">Motivo del contatto *</label>
        <select 
          id="contactReason" 
          v-model="form.contactReason" 
          required
        >
          <option disabled value="">Seleziona dipartimento</option>
          <option>Info tecniche sui prodotti</option>
          <option>Cambio taglia</option>
          <option>Prodotto errato / non conforme</option>
          <option>Info stato ordine</option>
          <option>Annullamento / modifica ordine</option>
          <option>Reso</option>
          <option>Problema tecnico / informatico sito</option>
          <option>Info sponsorizzazione</option>
          <option>Info per diventare rivenditore</option>
          <option>Altro</option>
        </select>
      </div>
      
      <div class="form-group">
        <label for="ticketMessage">Messaggio del ticket *</label>
        <textarea 
          id="ticketMessage" 
          v-model="form.message" 
          placeholder="Descrivi il problema" 
          required
        ></textarea>
      </div>
      
      <div class="form-group">
        <label for="attachment">Allegato</label>
        <input 
          type="file" 
          id="attachment" 
          @change="handleFileUpload" 
        />
        <span>{{ fileName }}</span>
      </div>
      
      <button type="submit" class="submit-btn">Conferma apertura ticket</button>
    </form>
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  name: 'TicketForm',
  setup() {
    const form = ref({
      title: '',
      contactReason: '',
      message: '',
    });
    const fileName = ref('');

    const handleFileUpload = (event) => {
      const file = event.target.files[0];
      fileName.value = file ? file.name : '';
    };

    const submitForm = () => {
      console.log('Form submitted', form.value);
      // You can add logic to handle form submission here.
    };

    return {
      form,
      fileName,
      handleFileUpload,
      submitForm,
    };
  },
};
</script>

<style scoped>
* {
  font-family: 'Montserrat', sans-serif;
}

.ticket-form-container {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
  background-color: #f7f7f7;
  border-radius: 8px;
}

h1 {
  font-size: 24px;
  text-align: center;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  font-weight: bold;
  margin-bottom: 5px;
}

input,
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
}

textarea {
  height: 100px;
  resize: vertical;
}

button.submit-btn {
  width: 100%;
  padding: 10px;
  background-color: #333;
  color: white;
  font-size: 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

button.submit-btn:hover {
  background-color: #555;
}

input[type="file"] {
  padding: 5px;
  font-size: 14px;
}

input[type="file"] + span {
  display: block;
  margin-top: 5px;
  color: #666;
}
</style>