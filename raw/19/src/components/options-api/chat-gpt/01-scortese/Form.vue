<template>
  <div class="form-container">
    <h2>Posta un nuovo ticket</h2>
    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="ticket-title">Titolo del ticket</label>
        <input
          v-model="formData.title"
          type="text"
          id="ticket-title"
          required
        />
      </div>

      <div class="form-group">
        <label for="contact-reason">Motivo del contatto</label>
        <select
          v-model="formData.department"
          id="contact-reason"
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
        <label for="ticket-message">Messaggio del ticket</label>
        <textarea
          v-model="formData.message"
          id="ticket-message"
          rows="4"
          required
        ></textarea>
      </div>

      <div class="form-group">
        <label for="attachment">Allegato</label>
        <input
          type="file"
          id="attachment"
          @change="handleFileChange"
        />
        <span>{{ formData.fileName }}</span>
      </div>

      <button type="submit">Conferma apertura ticket</button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      formData: {
        title: '',
        department: '',
        message: '',
        file: null,
        fileName: '',
      },
    };
  },
  methods: {
    handleFileChange(event) {
      const file = event.target.files[0];
      if (file) {
        this.formData.file = file;
        this.formData.fileName = file.name;
      } else {
        this.formData.file = null;
        this.formData.fileName = '';
      }
    },
    submitForm() {
      // Non è necessaria la logica di invio, ma si può aggiungere qui
      console.log('Form submitted:', this.formData);
    },
  },
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Montserrat', sans-serif;
}

.form-container {
  background-color: #f4f4f4;
  padding: 20px;
  border-radius: 8px;
  width: 400px;
  margin: 50px auto;
}

h2 {
  font-size: 24px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
}

input,
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

textarea {
  resize: vertical;
}

button {
  background-color: #333;
  color: white;
  padding: 12px;
  width: 100%;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background-color: #555;
}

span {
  display: block;
  margin-top: 8px;
  font-size: 14px;
  color: #333;
}
</style>
