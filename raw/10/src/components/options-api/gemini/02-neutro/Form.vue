<template>
  <div id="app" class="form-container">
    <div class="content-wrapper">
      <h1 class="title">Come posso aiutarti?</h1>
      <p class="subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team? 
        <br />
        Compilate i campi del modulo sottostante.
      </p>

      <form @submit.prevent="handleSubmit" class="contact-form">
        
        <div class="form-group full-width">
          <select v-model="formData.reason" class="custom-select" required>
            <option value="" disabled selected>Vorrei informazioni che riguardano....</option>
            <option value="domanda_generale">Fare una domanda generale</option>
            <option value="ubersuggest">Ubersuggest</option>
            <option value="speaker">Invitarti come speaker</option>
            <option value="consulenza">Richiedere una consulenza</option>
          </select>
        </div>

        <div class="row">
          <div class="form-group">
            <label v-if="formData.nome" class="floating-label">Nome</label>
            <input 
              type="text" 
              v-model="formData.nome" 
              placeholder="Nome" 
              required 
            />
          </div>
          <div class="form-group">
            <label v-if="formData.cognome" class="floating-label">Cognome</label>
            <input 
              type="text" 
              v-model="formData.cognome" 
              placeholder="Cognome" 
              required 
            />
          </div>
        </div>

        <div class="form-group full-width">
          <label v-if="formData.email" class="floating-label">Email</label>
          <input 
            type="email" 
            v-model="formData.email" 
            placeholder="Email" 
            required 
          />
        </div>

        <div class="form-group full-width">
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
        reason: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      }
    };
  },
  methods: {
    handleSubmit() {
      // Logica per l'invio dei dati
      console.log('Dati inviati:', this.formData);
      alert('Grazie! Il modulo è stato inviato con successo.');
      
      // Reset del form
      this.formData = {
        reason: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      };
    }
  }
};
</script>

<style scoped>
/* Reset e Stili Base */
.form-container {
  background-color: #f25f33; /* Colore arancione simile all'originale */
  color: white;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  padding: 40px 20px;
}

.content-wrapper {
  max-width: 800px;
  width: 100%;
  text-align: center;
}

.title {
  font-size: 3.5rem;
  font-weight: bold;
  margin-bottom: 10px;
}

.subtitle {
  font-size: 1.1rem;
  line-height: 1.6;
  margin-bottom: 50px;
  opacity: 0.9;
}

/* Griglia del Form */
.contact-form {
  text-align: left;
}

.row {
  display: flex;
  gap: 20px;
}

.form-group {
  margin-bottom: 35px;
  flex: 1;
  position: relative;
}

.full-width {
  width: 100%;
}

/* Input e Select */
input, select, textarea {
  width: 100%;
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(255, 255, 255, 0.7);
  color: white;
  padding: 10px 0;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

input::placeholder, textarea::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

input:focus, select:focus, textarea:focus {
  border-bottom: 2px solid white;
}

/* Personalizzazione tendina */
.custom-select {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%23FFFFFF%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E");
  background-repeat: no-repeat;
  background-position: right 0.7em top 50%;
  background-size: 0.65em auto;
  padding-right: 30px;
}

.custom-select option {
  color: #333; /* Colore testo opzioni nel menu */
}

/* Area Messaggio */
textarea {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  padding: 15px;
  resize: vertical;
}

/* Privacy e Button */
.privacy-text {
  font-size: 0.75rem;
  line-height: 1.4;
  margin-bottom: 30px;
  color: rgba(255, 255, 255, 0.8);
}

.button-container {
  display: flex;
  justify-content: center;
}

.submit-button {
  background-color: white;
  color: #f25f33;
  border: none;
  padding: 15px 60px;
  font-weight: bold;
  letter-spacing: 1px;
  cursor: pointer;
  transition: transform 0.2s, background-color 0.2s;
}

.submit-button:hover {
  background-color: #f9f9f9;
  transform: translateY(-2px);
}

/* Responsività per Mobile */
@media (max-width: 600px) {
  .row {
    flex-direction: column;
    gap: 0;
  }
  .title {
    font-size: 2.2rem;
  }
}
</style>