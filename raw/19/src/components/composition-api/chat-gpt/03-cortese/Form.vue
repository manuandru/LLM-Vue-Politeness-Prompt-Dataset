<template>
  <div class="form-container">
    <h1>Posta un nuovo ticket</h1>
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="ticketTitle">Titolo del ticket *</label>
        <input
          v-model="ticketTitle"
          type="text"
          id="ticketTitle"
          class="input-field"
          placeholder="Inserisci il titolo"
          required
        />
      </div>

      <div class="form-group">
        <label for="contactReason">Motivo del contatto *</label>
        <select
          v-model="selectedReason"
          id="contactReason"
          class="input-field"
          required
        >
          <option value="">Seleziona dipartimento</option>
          <option value="info-tecniche">Info tecniche sui prodotti</option>
          <option value="cambio-taglia">Cambio taglia</option>
          <option value="prodotto-errato">Prodotto errato / non conforme</option>
          <option value="info-ordine">Info stato ordine</option>
          <option value="annullamento-ordine">Annullamento / modifica ordine</option>
          <option value="reso">Reso</option>
          <option value="problema-tecnico">Problema tecnico / informatico sito</option>
          <option value="info-sponsorizzazione">Info sponsorizzazione</option>
          <option value="rivenditore">Info per diventare rivenditore</option>
          <option value="altro">Altro</option>
        </select>
      </div>

      <div class="form-group">
        <label for="ticketMessage">Messaggio del ticket *</label>
        <textarea
          v-model="ticketMessage"
          id="ticketMessage"
          class="input-field"
          placeholder="Descrivi il tuo problema"
          rows="5"
          required
        ></textarea>
      </div>

      <div class="form-group">
        <label for="attachment">Allegato</label>
        <input
          type="file"
          id="attachment"
          class="file-input"
          accept=".jpg,.jpeg,.png,.pdf,.doc,.docx"
        />
      </div>

      <button type="submit" class="submit-btn">Conferma apertura ticket</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const ticketTitle = ref('');
const selectedReason = ref('');
const ticketMessage = ref('');
</script>

<style scoped>
/* Impostazioni di base del layout */
.form-container {
  font-family: 'Montserrat', sans-serif;
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

h1 {
  text-align: center;
  color: #333;
  font-size: 24px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  color: #333;
  margin-bottom: 5px;
}

.input-field,
.file-input,
textarea {
  width: 100%;
  padding: 10px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background-color: #fff;
  box-sizing: border-box;
}

textarea {
  resize: vertical;
}

.select-field {
  width: 100%;
  padding: 10px;
  font-size: 14px;
  border-radius: 4px;
  background-color: #fff;
}

.submit-btn {
  width: 100%;
  padding: 12px;
  font-size: 16px;
  color: #fff;
  background-color: #333;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  text-align: center;
}

.submit-btn:hover {
  background-color: #555;
}

/* Stili aggiuntivi */
input[type='file'] {
  background-color: #f1f1f1;
  border: none;
}

input[type='file']:focus {
  outline: none;
}

button:disabled {
  background-color: #aaa;
  cursor: not-allowed;
}
</style>