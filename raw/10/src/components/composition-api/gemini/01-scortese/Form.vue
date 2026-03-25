<template>
  <div class="form-container">
    <header class="form-header">
      <h1>Come posso aiutarti?</h1>
      <p>Avete una domanda o siete interessati a lavorare con me e il mio team?</p>
      <p>Compilate i campi del modulo sottostante.</p>
    </header>

    <form @submit.prevent="handleSubmit" class="contact-form">
      <div class="form-group full-width">
        <select v-model="formData.category" required>
          <option value="" disabled selected>Vorrei informazioni che riguardano....</option>
          <option value="ubersuggest">Ubersuggest</option>
          <option value="speaker">Invitarti come speaker</option>
          <option value="consulenza">Richiedere una consulenza</option>
          <option value="domanda_generale">Fare una domanda generale</option>
        </select>
      </div>

      <div class="form-row">
        <div class="form-group">
          <input type="text" v-model="formData.nome" placeholder="Nome" required />
        </div>
        <div class="form-group">
          <input type="text" v-model="formData.cognome" placeholder="Cognome" required />
        </div>
      </div>

      <div class="form-group full-width">
        <input type="email" v-model="formData.email" placeholder="Email" required />
      </div>

      <div class="form-group full-width">
        <textarea 
          v-model="formData.messaggio" 
          placeholder="Messaggio [Breve e dolce per cortesia]"
          rows="5"
          required
        ></textarea>
      </div>

      <p class="privacy-text">
        Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, cellulari, sms ed e-mail, per contattare l'utente al numero e all'indirizzo e-mail forniti. Questo include anche il caso in cui il numero sia attualmente inserito in liste di non chiamata. Il consenso non è necessario per effettuare un acquisto. Informativa sulla privacy.
      </p>

      <div class="button-container">
        <button type="submit" class="submit-btn">INVIA</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const formData = reactive({
  category: '',
  nome: '',
  cognome: '',
  email: '',
  messaggio: ''
});

const handleSubmit = () => {
  // Logica di invio dati
  console.log('Dati inviati:', JSON.stringify(formData, null, 2));
  alert('Messaggio inviato con successo!');
  
  // Reset form
  Object.assign(formData, {
    category: '',
    nome: '',
    cognome: '',
    email: '',
    messaggio: ''
  });
};
</script>

<style scoped>
.form-container {
  background-color: #f26522; /* Arancione tipico */
  color: white;
  min-height: 100vh;
  padding: 60px 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.form-header {
  text-align: center;
  margin-bottom: 40px;
  max-width: 800px;
}

.form-header h1 {
  font-size: 3rem;
  margin-bottom: 20px;
  font-weight: bold;
}

.contact-form {
  width: 100%;
  max-width: 900px;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 25px;
}

.form-group {
  flex: 1;
  margin-bottom: 25px;
}

.full-width {
  width: 100%;
}

/* Stile Input e Select per replicare il design flat */
input, select, textarea {
  width: 100%;
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(255, 255, 255, 0.7);
  color: white;
  padding: 12px 0;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

input::placeholder, textarea::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

option {
  color: #333;
}

textarea {
  background-color: rgba(255, 255, 255, 0.1);
  padding: 15px;
  border: none;
  resize: vertical;
}

.privacy-text {
  font-size: 0.75rem;
  line-height: 1.4;
  margin-bottom: 30px;
  color: rgba(255, 255, 255, 0.9);
}

.button-container {
  display: flex;
  justify-content: center;
}

.submit-btn {
  background-color: white;
  color: #f26522;
  border: none;
  padding: 15px 60px;
  font-weight: bold;
  letter-spacing: 1px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #eeeeee;
}

@media (max-width: 600px) {
  .form-row {
    flex-direction: column;
    gap: 0;
  }
}
</style>