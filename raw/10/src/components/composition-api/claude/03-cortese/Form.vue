<template>
  <div class="contact-form-container">
    <div class="form-wrapper">
      <h1 class="title">Come posso aiutarti?</h1>
      
      <p class="subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team?<br>
        Compilate i campi del modulo sottostante.
      </p>

      <form @submit.prevent="handleSubmit" class="contact-form">
        <!-- Dropdown menu -->
        <div class="form-group">
          <select 
            v-model="formData.topic" 
            class="form-select"
            :class="{ 'has-value': formData.topic }"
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
          <div class="form-group">
            <input 
              v-model="formData.nome" 
              type="text" 
              placeholder="Nome"
              class="form-input"
              required
            >
          </div>
          
          <div class="form-group">
            <input 
              v-model="formData.cognome" 
              type="text" 
              placeholder="Cognome"
              class="form-input"
              required
            >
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
          >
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

        <!-- Privacy notice -->
        <p class="privacy-notice">
          Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, 
          cellulari, SMS ed e-mail, per contattare l'utente al numero e all'indirizzo e-mail forniti. Questo include anche il caso in cui il numero sia attualmente inserito in liste di non chiamate. 
          Il consenso non è necessario per effettuare un acquisto. <a href="#" class="privacy-link">Informativa sulla privacy</a>.
        </p>

        <!-- Submit button -->
        <button 
          type="submit" 
          class="submit-button"
          :disabled="isSubmitting"
        >
          {{ isSubmitting ? 'INVIO...' : 'INVIA' }}
        </button>
      </form>

      <!-- Success message -->
      <div v-if="showSuccess" class="success-message">
        ✓ Messaggio inviato con successo!
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

// Stato del form
const formData = reactive({
  topic: '',
  nome: '',
  cognome: '',
  email: '',
  messaggio: ''
})

// Stato di invio
const isSubmitting = ref(false)
const showSuccess = ref(false)

// Funzione per gestire l'invio del form
const handleSubmit = async () => {
  isSubmitting.value = true
  
  try {
    // Qui puoi aggiungere la logica per inviare i dati al backend
    console.log('Dati del form:', formData)
    
    // Simulazione invio (rimuovi questo timeout in produzione)
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    // Mostra messaggio di successo
    showSuccess.value = true
    
    // Reset del form dopo 3 secondi
    setTimeout(() => {
      resetForm()
      showSuccess.value = false
    }, 3000)
    
  } catch (error) {
    console.error('Errore nell\'invio del form:', error)
    alert('Si è verificato un errore. Riprova più tardi.')
  } finally {
    isSubmitting.value = false
  }
}

// Funzione per resettare il form
const resetForm = () => {
  formData.topic = ''
  formData.nome = ''
  formData.cognome = ''
  formData.email = ''
  formData.messaggio = ''
}
</script>

<style scoped>
.contact-form-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #ff7e5f 0%, #ff6b47 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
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
  font-size: 1.1rem;
  text-align: center;
  margin-bottom: 50px;
  line-height: 1.6;
}

.contact-form {
  background: transparent;
}

.form-group {
  margin-bottom: 25px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 25px;
}

.form-select,
.form-input,
.form-textarea {
  width: 100%;
  padding: 15px 20px;
  border: none;
  border-bottom: 2px solid rgba(255, 255, 255, 0.5);
  background: transparent;
  color: white;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s ease;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='white' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
  padding-right: 35px;
  cursor: pointer;
}

.form-select option {
  background: #ff6b47;
  color: white;
}

.form-select:not(.has-value) {
  color: rgba(255, 255, 255, 0.7);
}

.form-input::placeholder,
.form-textarea::placeholder,
.form-select option[value=""] {
  color: rgba(255, 255, 255, 0.7);
}

.form-input:focus,
.form-textarea:focus,
.form-select:focus {
  border-bottom-color: white;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  font-family: inherit;
}

.privacy-notice {
  color: white;
  font-size: 0.75rem;
  line-height: 1.5;
  margin: 30px 0;
  opacity: 0.9;
}

.privacy-link {
  color: white;
  text-decoration: underline;
}

.submit-button {
  background: white;
  color: #ff6b47;
  border: none;
  padding: 15px 50px;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: block;
  margin: 0 auto;
  border-radius: 4px;
}

.submit-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.2);
}

.submit-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.success-message {
  background: white;
  color: #ff6b47;
  padding: 20px;
  text-align: center;
  border-radius: 4px;
  margin-top: 20px;
  font-weight: 600;
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 768px) {
  .title {
    font-size: 2.5rem;
  }
  
  .form-row {
    grid-template-columns: 1fr;
    gap: 25px;
  }
  
  .subtitle {
    font-size: 1rem;
  }
}
</style>