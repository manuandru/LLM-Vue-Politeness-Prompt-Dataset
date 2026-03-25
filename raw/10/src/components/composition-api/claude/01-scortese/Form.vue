<template>
  <div class="contact-form-container">
    <div class="form-wrapper">
      <h1 class="title">Come posso aiutarti?</h1>
      <p class="subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team?
      </p>
      <p class="subtitle">Compilate i campi del modulo sottostante.</p>

      <form @submit.prevent="handleSubmit" class="contact-form">
        <div class="form-group">
          <select 
            v-model="formData.topic" 
            class="form-select"
            required
          >
            <option value="" disabled>Vorrei informazioni che riguardano...</option>
            <option value="ubersuggest">Ubersuggest</option>
            <option value="speaker">Invitarti come speaker</option>
            <option value="consulenza">Richiedere una consulenza</option>
            <option value="domanda">Fare una domanda generale</option>
          </select>
        </div>

        <div class="form-row">
          <div class="form-group">
            <input
              v-model="formData.nome"
              type="text"
              placeholder="Nome"
              class="form-input"
              required
            />
          </div>
          <div class="form-group">
            <input
              v-model="formData.cognome"
              type="text"
              placeholder="Cognome"
              class="form-input"
              required
            />
          </div>
        </div>

        <div class="form-group">
          <input
            v-model="formData.email"
            type="email"
            placeholder="Email"
            class="form-input"
            required
          />
        </div>

        <div class="form-group">
          <textarea
            v-model="formData.messaggio"
            placeholder="Messaggio [Breve e dolce per cortesia]"
            class="form-textarea"
            rows="6"
            required
          ></textarea>
        </div>

        <p class="privacy-text">
          Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, cellulare, sms ed e-mail, per contattare l'utente al numero e all'indirizzo e-mail forniti. Questo include anche i casi in cui il numero sia attualmente inserito in liste di non chiamare. Il consenso non è necessario per effettuare un acquisto. Informativa sulla privacy.
        </p>

        <button type="submit" class="submit-button">
          INVIA
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const formData = reactive({
  topic: '',
  nome: '',
  cognome: '',
  email: '',
  messaggio: ''
});

const handleSubmit = () => {
  console.log('Form submitted:', formData);
  
  // Qui puoi aggiungere la logica per inviare i dati
  alert('Form inviato con successo!');
  
  // Reset del form
  formData.topic = '';
  formData.nome = '';
  formData.cognome = '';
  formData.email = '';
  formData.messaggio = '';
};
</script>

<style scoped>
.contact-form-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #ff7b54 0%, #ff9472 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

.form-wrapper {
  max-width: 800px;
  width: 100%;
}

.title {
  color: white;
  font-size: 3.5rem;
  font-weight: 700;
  text-align: center;
  margin-bottom: 1.5rem;
  line-height: 1.2;
}

.subtitle {
  color: white;
  text-align: center;
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
}

.contact-form {
  margin-top: 3rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.form-select,
.form-input,
.form-textarea {
  width: 100%;
  padding: 1rem;
  background: transparent;
  border: none;
  border-bottom: 2px solid rgba(255, 255, 255, 0.5);
  color: white;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='white' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 1rem center;
  cursor: pointer;
}

.form-select option {
  background: #ff7b54;
  color: white;
}

.form-input::placeholder,
.form-textarea::placeholder,
.form-select {
  color: rgba(255, 255, 255, 0.8);
}

.form-select:focus,
.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-bottom-color: white;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  background: rgba(255, 255, 255, 0.1);
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 4px;
}

.privacy-text {
  color: white;
  font-size: 0.75rem;
  line-height: 1.5;
  margin: 1.5rem 0;
  opacity: 0.9;
}

.submit-button {
  background: white;
  color: #ff7b54;
  border: none;
  padding: 1rem 3rem;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  border-radius: 4px;
}

.submit-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.submit-button:active {
  transform: translateY(0);
}

@media (max-width: 768px) {
  .title {
    font-size: 2.5rem;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
}
</style>