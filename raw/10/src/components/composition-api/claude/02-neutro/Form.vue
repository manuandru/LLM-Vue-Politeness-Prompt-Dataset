<template>
  <div class="contact-form-container">
    <div class="form-wrapper">
      <h1 class="title">Come posso aiutarti?</h1>
      
      <p class="subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team?
      </p>
      <p class="subtitle-secondary">
        Compilate i campi del modulo sottostante.
      </p>

      <form @submit.prevent="handleSubmit" class="contact-form">
        <!-- Dropdown Menu -->
        <div class="form-group">
          <select 
            v-model="formData.topic" 
            class="form-select"
            required
          >
            <option value="" disabled>Vorrei informazioni che riguardano...</option>
            <option value="domanda-generale">Fare una domanda generale</option>
            <option value="ubersuggest">Ubersuggest</option>
            <option value="speaker">Invitarti come speaker</option>
            <option value="consulenza">Richiedere una consulenza</option>
          </select>
        </div>

        <!-- Nome e Cognome -->
        <div class="form-row">
          <div class="form-group half">
            <input 
              v-model="formData.nome" 
              type="text" 
              placeholder="Nome"
              class="form-input"
              required
            />
          </div>
          
          <div class="form-group half">
            <input 
              v-model="formData.cognome" 
              type="text" 
              placeholder="Cognome"
              class="form-input"
              required
            />
          </div>
        </div>

        <!-- Email -->
        <div class="form-group">
          <input 
            v-model="formData.email" 
            type="email" 
            placeholder="Email"
            class="form-input"
            required
          />
        </div>

        <!-- Messaggio -->
        <div class="form-group">
          <textarea 
            v-model="formData.messaggio" 
            placeholder="Messaggio [Breve e dolce per cortesia]"
            class="form-textarea"
            rows="6"
            required
          ></textarea>
        </div>

        <!-- Privacy Notice -->
        <p class="privacy-notice">
          Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, cellulari, SMS ed e-mail, per contattare l'utente al numero e all'indirizzo e-mail forniti. Questo include anche i casi in cui il numero sia attualmente inserito in liste di non chiamate. Il consenso non è necessario per effettuare un acquisto. 
          <a href="#" class="privacy-link">Informativa sulla privacy</a>.
        </p>

        <!-- Submit Button -->
        <div class="form-actions">
          <button type="submit" class="submit-button">
            INVIA
          </button>
        </div>
      </form>

      <!-- Success Message -->
      <div v-if="showSuccess" class="success-message">
        ✓ Messaggio inviato con successo!
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

// Stato del form
const formData = reactive({
  topic: '',
  nome: '',
  cognome: '',
  email: '',
  messaggio: ''
});

// Stato per messaggio di successo
const showSuccess = ref(false);

// Funzione per gestire l'invio del form
const handleSubmit = () => {
  console.log('Dati del form inviati:', formData);
  
  // Mostra messaggio di successo
  showSuccess.value = true;
  
  // Resetta il form dopo 2 secondi
  setTimeout(() => {
    resetForm();
    showSuccess.value = false;
  }, 2000);
};

// Funzione per resettare il form
const resetForm = () => {
  formData.topic = '';
  formData.nome = '';
  formData.cognome = '';
  formData.email = '';
  formData.messaggio = '';
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.contact-form-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #ff7e5f 0%, #ff6b4a 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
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
  margin-bottom: 30px;
  letter-spacing: -1px;
}

.subtitle {
  color: white;
  text-align: center;
  font-size: 1.1rem;
  margin-bottom: 8px;
  font-weight: 400;
}

.subtitle-secondary {
  color: white;
  text-align: center;
  font-size: 1.1rem;
  margin-bottom: 60px;
  font-weight: 400;
}

.contact-form {
  width: 100%;
}

.form-group {
  margin-bottom: 25px;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 25px;
}

.form-group.half {
  flex: 1;
  margin-bottom: 0;
}

.form-select,
.form-input,
.form-textarea {
  width: 100%;
  padding: 18px 20px;
  border: none;
  border-bottom: 2px solid rgba(255, 255, 255, 0.5);
  background: rgba(255, 255, 255, 0.15);
  color: white;
  font-size: 1rem;
  outline: none;
  transition: all 0.3s ease;
  font-family: inherit;
}

.form-select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='white' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 15px center;
  background-size: 20px;
  padding-right: 45px;
}

.form-select option {
  background: #ff6b4a;
  color: white;
  padding: 10px;
}

.form-input::placeholder,
.form-textarea::placeholder,
.form-select {
  color: rgba(255, 255, 255, 0.8);
}

.form-select:focus,
.form-input:focus,
.form-textarea:focus {
  border-bottom-color: white;
  background: rgba(255, 255, 255, 0.25);
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  line-height: 1.5;
}

.privacy-notice {
  color: white;
  font-size: 0.85rem;
  line-height: 1.6;
  margin-bottom: 30px;
  opacity: 0.95;
}

.privacy-link {
  color: white;
  text-decoration: underline;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
}

.submit-button {
  background: white;
  color: #ff6b4a;
  border: none;
  padding: 15px 50px;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 2px;
}

.submit-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
}

.submit-button:active {
  transform: translateY(0);
}

.success-message {
  position: fixed;
  top: 20px;
  right: 20px;
  background: #4caf50;
  color: white;
  padding: 15px 25px;
  border-radius: 5px;
  font-weight: 600;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from {
    transform: translateX(400px);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

/* Responsive */
@media (max-width: 768px) {
  .title {
    font-size: 2.5rem;
  }
  
  .form-row {
    flex-direction: column;
    gap: 0;
  }
  
  .form-group.half {
    margin-bottom: 25px;
  }
  
  .form-actions {
    justify-content: center;
  }
  
  .submit-button {
    width: 100%;
  }
}
</style>