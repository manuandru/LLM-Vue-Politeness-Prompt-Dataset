<template>
  <div class="ticket-form">
    <h1>Posta un nuovo ticket</h1>
    <form @submit.prevent="submitForm">
      <!-- Titolo del ticket -->
      <div class="form-group">
        <label for="ticket-title">Titolo del ticket</label>
        <input
          type="text"
          id="ticket-title"
          v-model="form.title"
          required
          placeholder="Inserisci il titolo"
        />
      </div>

      <!-- Motivo del contatto -->
      <div class="form-group">
        <label for="contact-reason">Motivo del contatto</label>
        <select id="contact-reason" v-model="form.reason" required>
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

      <!-- Messaggio del ticket -->
      <div class="form-group">
        <label for="ticket-message">Messaggio del ticket</label>
        <textarea
          id="ticket-message"
          v-model="form.message"
          rows="5"
          required
          placeholder="Inserisci il messaggio"
        ></textarea>
      </div>

      <!-- Allegato -->
      <div class="form-group">
        <label for="attachment">Allegato</label>
        <input
          type="file"
          id="attachment"
          @change="handleFileChange"
          accept=".jpg,.doc,.pdf,.jpeg,.png"
        />
        <span>{{ fileName || 'Nessun file selezionato' }}</span>
      </div>

      <!-- Button -->
      <div class="form-group">
        <button type="submit" class="submit-button">Conferma apertura ticket</button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      form: {
        title: '',
        reason: '',
        message: '',
      },
      fileName: '',
    };
  },
  methods: {
    handleFileChange(event) {
      const file = event.target.files[0];
      if (file) {
        this.fileName = file.name;
      }
    },
    submitForm() {
      // La logica di invio del form non è implementata, ma qui è dove andrebbe gestito.
      alert('Form inviato!');
    },
  },
};
</script>

<style scoped>
.ticket-form {
  font-family: 'Montserrat', sans-serif;
  background-color: #f9f9f9;
  padding: 30px;
  border-radius: 8px;
  max-width: 600px;
  margin: 0 auto;
}

h1 {
  font-size: 24px;
  margin-bottom: 20px;
  text-align: center;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  font-weight: 600;
  margin-bottom: 8px;
}

input[type="text"],
textarea,
select,
input[type="file"] {
  width: 100%;
  padding: 10px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 4px;
  margin-top: 5px;
}

textarea {
  resize: vertical;
}

button.submit-button {
  background-color: #333;
  color: white;
  padding: 12px 20px;
  font-size: 16px;
  border: none;
  border-radius: 4px;
  width: 100%;
  cursor: pointer;
}

button.submit-button:hover {
  background-color: #444;
}

span {
  display: block;
  margin-top: 5px;
  font-size: 14px;
  color: #555;
}

input[type="file"] {
  padding: 0;
}
</style>
