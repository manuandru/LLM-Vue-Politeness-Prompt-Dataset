<template>
  <div class="contact-page">
    <div class="form-container">
      <header class="form-header">
        <h1>Come posso aiutarti?</h1>
        <p>Avete una domanda o siete interessati a lavorare con me e il mio team?</p>
        <p>Compilate i campi del modulo sottostante.</p>
      </header>

      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <select v-model="formData.category" class="form-control select-input" required>
            <option value="" disabled selected>Vorrei informazioni che riguardano....</option>
            <option value="Ubersuggest">Ubersuggest</option>
            <option value="Invitarti come speaker">Invitarti come speaker</option>
            <option value="Richiedere una consulenza">Richiedere una consulenza</option>
            <option value="Fare una domanda generale">Fare una domanda generale</option>
          </select>
        </div>

        <div class="form-row">
          <div class="form-group half-width">
            <input type="text" v-model="formData.nome" placeholder="Nome" required />
          </div>
          <div class="form-group half-width">
            <input type="text" v-model="formData.cognome" placeholder="Cognome" required />
          </div>
        </div>

        <div class="form-group">
          <input type="email" v-model="formData.email" placeholder="Email" required />
        </div>

        <div class="form-group">
          <textarea 
            v-model="formData.messaggio" 
            placeholder="Messaggio [Breve e dolce per cortesia]"
            rows="4"
          ></textarea>
        </div>

        <p class="privacy-text">
          Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, cellulari, sms ed e-mail, per contattare l'utente al numero e all'indirizzo e-mail forniti. Questo include anche il caso in cui il numero sia attualmente inserito in liste di non chiamata. Il consenso non è necessario per effettuare un acquisto. Informativa sulla privacy.
        </p>

        <div class="button-container">
          <button type="submit" class="submit-button">INVIA</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ContactForm',
  data() {
    return {
      formData: {
        category: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      }
    };
  },
  methods: {
    handleSubmit() {
      // Logica di invio form
      console.log('Dati inviati:', this.formData);
      alert('Form inviato con successo!');
    }
  }
};
</script>

<style scoped>
.contact-page {
  background-color: #f26522; /* L'arancione tipico di Neil Patel */
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial, sans-serif;
  color: white;
  padding: 20px;
}

.form-container {
  max-width: 800px;
  width: 100%;
}

.form-header {
  text-align: center;
  margin-bottom: 40px;
}

.form-header h1 {
  font-size: 3rem;
  font-weight: bold;
  margin-bottom: 20px;
}

.form-header p {
  font-size: 1.1rem;
  margin: 5px 0;
}

.form-row {
  display: flex;
  gap: 20px;
}

.form-group {
  margin-bottom: 25px;
}

.half-width {
  flex: 1;
}

input, select, textarea {
  width: 100%;
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(255, 255, 255, 0.7);
  padding: 12px 0;
  color: white;
  font-size: 1rem;
  outline: none;
}

input::placeholder, textarea::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

textarea {
  background: rgba(255, 255, 255, 0.1);
  padding: 15px;
  border: none;
  border-radius: 4px;
  resize: vertical;
}

.select-input {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%23FFFFFF%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E");
  background-repeat: no-repeat;
  background-position: right 0.7em top 50%;
  background-size: 0.65em auto;
}

.select-input option {
  color: #333;
}

.privacy-text {
  font-size: 0.75rem;
  line-height: 1.4;
  margin: 20px 0;
  color: rgba(255, 255, 255, 0.9);
}

.button-container {
  display: flex;
  justify-content: flex-end;
}

.submit-button {
  background-color: white;
  color: #f26522;
  border: none;
  padding: 15px 50px;
  font-weight: bold;
  cursor: pointer;
  transition: opacity 0.3s;
  text-transform: uppercase;
}

.submit-button:hover {
  opacity: 0.9;
}
</style>