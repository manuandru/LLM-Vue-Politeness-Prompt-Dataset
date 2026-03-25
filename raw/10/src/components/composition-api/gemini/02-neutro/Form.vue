<template>
  <div class="form-container">
    <header class="form-header">
      <h1>Come posso aiutarti?</h1>
      <p>Avete una domanda o siete interessati a lavorare con me e il mio team?</p>
      <p>Compilate i campi del modulo sottostante.</p>
    </header>

    <form @submit.prevent="handleSubmit" class="contact-form">
      <div class="form-group">
        <select v-model="formData.category" required>
          <option value="" disabled selected>Vorrei informazioni che riguardano...</option>
          <option value="domanda-generale">Fare una domanda generale</option>
          <option value="ubersuggest">Ubersuggest</option>
          <option value="speaker">Invitarti come speaker</option>
          <option value="consulenza">Richiedere una consulenza</option>
        </select>
      </div>

      <div class="row">
        <div class="form-group">
          <label for="nome">Nome</label>
          <input type="text" id="nome" v-model="formData.nome" required />
        </div>
        <div class="form-group">
          <label for="cognome">Cognome</label>
          <input type="text" id="cognome" v-model="formData.cognome" required />
        </div>
      </div>

      <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email" v-model="formData.email" required />
      </div>

      <div class="form-group">
        <textarea 
          id="messaggio" 
          v-model="formData.messaggio" 
          placeholder="Messaggio [Breve e dolce per cortesia]"
          rows="4"
          required
        ></textarea>
      </div>

      <p class="privacy-text">
        Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate...
        Il consenso non è necessario per effettuare un acquisto. Informativa sulla privacy.
      </p>

      <div class="button-container">
        <button type="submit" class="submit-btn">INVIA</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

// Stato del modulo
const formData = reactive({
  category: '',
  nome: '',
  cognome: '',
  email: '',
  messaggio: ''
});

// Funzione di invio
const handleSubmit = () => {
  console.log('Dati inviati:', { ...formData });
  alert('Grazie! Il modulo è stato inviato correttamente.');
  
  // Reset del form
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
/* Reset e Stili Base */
.form-container {
  background-color: #f26532; /* Arancione simile all'immagine */
  color: white;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  padding: 20px;
}

.form-header {
  text-align: center;
  margin-bottom: 40px;
}

.form-header h1 {
  font-size: 3rem;
  margin-bottom: 10px;
  font-weight: 700;
}

.contact-form {
  width: 100%;
  max-width: 800px;
}

/* Griglia e Input */
.row {
  display: flex;
  gap: 20px;
}

.form-group {
  margin-bottom: 25px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

label {
  font-size: 0.9rem;
  margin-bottom: 5px;
}

input, select, textarea {
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(255, 255, 255, 0.7);
  color: white;
  padding: 10px 0;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

input:focus, select:focus, textarea:focus {
  border-bottom: 1px solid white;
}

/* Stile specifico per select e textarea */
select {
  cursor: pointer;
  appearance: none; /* Rimuove lo stile di default del browser */
  background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%2224%22%20height%3D%2224%22%20viewBox%3D%220%200%2024%2024%22%20fill%3D%22none%22%20stroke%3D%22white%22%20stroke-width%3D%222%22%20stroke-linecap%3D%22round%22%20stroke-linejoin%3D%22round%22%3E%3Cpolyline%20points%3D%226%209%2012%2015%2018%209%22%3E%3C%22%2Fpolyline%3E%3C%2Fsvg%3E");
  background-repeat: no-repeat;
  background-position: right center;
}

option {
  background-color: #f26532;
  color: white;
}

textarea {
  background-color: rgba(255, 255, 255, 0.1);
  border: none;
  padding: 15px;
  margin-top: 10px;
  resize: vertical;
}

/* Privacy e Bottone */
.privacy-text {
  font-size: 0.7rem;
  line-height: 1.4;
  opacity: 0.9;
  margin-top: 20px;
}

.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

.submit-btn {
  background-color: white;
  color: #f26532;
  border: none;
  padding: 15px 60px;
  font-weight: bold;
  cursor: pointer;
  transition: opacity 0.3s;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.submit-btn:hover {
  opacity: 0.9;
}

/* Responsive */
@media (max-width: 600px) {
  .row {
    flex-direction: column;
    gap: 0;
  }
  .form-header h1 {
    font-size: 2rem;
  }
}
</style>