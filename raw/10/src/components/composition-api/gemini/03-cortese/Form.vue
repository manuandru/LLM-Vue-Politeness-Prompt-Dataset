<template>
  <div class="form-container">
    <div class="form-wrapper">
      <h1 class="title">Come posso aiutarti?</h1>
      <p class="subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team?<br />
        Compilate i campi del modulo sottostante.
      </p>

      <form @submit.prevent="handleSubmit" class="contact-form">
        
        <div class="input-group">
          <select v-model="formData.reason" class="custom-select" required>
            <option value="" disabled selected>Vorrei informazioni che riguardano....</option>
            <option value="domanda-generale">Fare una domanda generale</option>
            <option value="ubersuggest">Ubersuggest</option>
            <option value="speaker">Invitarti come speaker</option>
            <option value="consulenza">Richiedere una consulenza</option>
          </select>
        </div>

        <div class="row">
          <div class="input-group half">
            <label v-if="!formData.firstName" class="placeholder-label">Nome</label>
            <input type="text" v-model="formData.firstName" required />
          </div>
          <div class="input-group half">
            <label v-if="!formData.lastName" class="placeholder-label">Cognome</label>
            <input type="text" v-model="formData.lastName" required />
          </div>
        </div>

        <div class="input-group">
          <label v-if="!formData.email" class="placeholder-label">Email</label>
          <input type="email" v-model="formData.email" required />
        </div>

        <div class="input-group textarea-group">
          <textarea 
            v-model="formData.message" 
            placeholder="Messaggio (Breve e dolce per cortesia)"
            rows="4"
          ></textarea>
        </div>

        <p class="privacy-disclaimer">
          Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate... [Testo Privacy]
        </p>

        <div class="button-container">
          <button type="submit" class="submit-btn">INVIA</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

// Stato reattivo del modulo
const formData = reactive({
  reason: '',
  firstName: '',
  lastName: '',
  email: '',
  message: ''
});

// Funzione di gestione invio
const handleSubmit = () => {
  console.log('Dati inviati:', { ...formData });
  alert('Messaggio inviato con successo!');
  
  // Reset del form (opzionale)
  Object.assign(formData, {
    reason: '',
    firstName: '',
    lastName: '',
    email: '',
    message: ''
  });
};
</script>

<style scoped>
/* Stili Generali */
.form-container {
  background-color: #f1643c; /* Arancione caratteristico */
  color: white;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 20px;
  font-family: 'Helvetica', Arial, sans-serif;
}

.form-wrapper {
  max-width: 800px;
  width: 100%;
  text-align: center;
}

.title {
  font-size: 3rem;
  font-weight: 800;
  margin-bottom: 10px;
}

.subtitle {
  font-size: 1.1rem;
  margin-bottom: 50px;
  line-height: 1.5;
  opacity: 0.9;
}

/* Stile Input e Form */
.contact-form {
  text-align: left;
}

.input-group {
  position: relative;
  margin-bottom: 30px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.8);
}

.row {
  display: flex;
  gap: 40px;
}

.half {
  flex: 1;
}

/* Input e Select */
input, select, textarea {
  width: 100%;
  background: transparent;
  border: none;
  color: white;
  padding: 10px 0;
  font-size: 1rem;
  outline: none;
}

/* Placeholder personalizzati per simulare l'immagine */
.placeholder-label {
  position: absolute;
  top: 10px;
  left: 0;
  pointer-events: none;
  opacity: 0.8;
}

.custom-select {
  appearance: none;
  cursor: pointer;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='white'%3e%3cpath d='M7 10l5 5 5-5z'/%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right center;
  background-size: 20px;
}

.custom-select option {
  color: black;
}

.textarea-group {
  background-color: rgba(255, 255, 255, 0.2);
  border: none;
  padding: 15px;
  border-radius: 4px;
}

textarea {
  resize: vertical;
}

textarea::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

/* Privacy e Bottone */
.privacy-disclaimer {
  font-size: 0.75rem;
  line-height: 1.4;
  margin-bottom: 30px;
  opacity: 0.8;
}

.button-container {
  display: flex;
  justify-content: flex-end;
}

.submit-btn {
  background-color: white;
  color: #f1643c;
  border: none;
  padding: 12px 60px;
  font-weight: bold;
  letter-spacing: 1px;
  cursor: pointer;
  transition: opacity 0.3s;
  font-size: 0.9rem;
}

.submit-btn:hover {
  background-color: #f8f8f8;
}

/* Mobile Responsive */
@media (max-width: 600px) {
  .row {
    flex-direction: column;
    gap: 0;
  }
  .title {
    font-size: 2rem;
  }
}
</style>