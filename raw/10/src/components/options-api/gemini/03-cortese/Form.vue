<template>
  <div class="form-container">
    <div class="form-card">
      <h1 class="title">Come posso aiutarti?</h1>
      <p class="subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team?<br />
        Compilate i campi del modulo sottostante.
      </p>

      <form @submit.prevent="handleSubmit">
        <div class="input-group">
          <select v-model="formData.reason" class="custom-select" required>
            <option value="" disabled selected>Vorrei informazioni che riguardano...</option>
            <option value="generale">Fare una domanda generale</option>
            <option value="ubersuggest">Ubersuggest</option>
            <option value="speaker">Invitarti come speaker</option>
            <option value="consulenza">Richiedere una consulenza</option>
          </select>
        </div>

        <div class="row">
          <div class="input-group">
            <label>Nome</label>
            <input type="text" v-model="formData.nome" required />
          </div>
          <div class="input-group">
            <label>Cognome</label>
            <input type="text" v-model="formData.cognome" required />
          </div>
        </div>

        <div class="input-group">
          <label>Email</label>
          <input type="email" v-model="formData.email" required />
        </div>

        <div class="input-group message-box">
          <label>Messaggio (Breve e dolce per cortesia)</label>
          <textarea v-model="formData.messaggio" rows="4"></textarea>
        </div>

        <p class="disclaimer">
          Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate... [Informativa sulla privacy]
        </p>

        <div class="button-wrapper">
          <button type="submit" class="submit-btn">INVIA</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FormContatti',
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
      // Qui puoi gestire l'invio dei dati (es. chiamata API)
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
/* Layout Principale */
.form-container {
  background-color: #f26532; /* Colore arancione simile all'originale */
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 20px;
  font-family: 'Arial', sans-serif;
  color: white;
}

.form-card {
  width: 100%;
  max-width: 900px;
}

/* Tipografia */
.title {
  font-size: 3rem;
  font-weight: bold;
  text-align: center;
  margin-bottom: 10px;
}

.subtitle {
  text-align: center;
  font-size: 1.1rem;
  margin-bottom: 50px;
  line-height: 1.5;
}

/* Stile Campi Input */
.input-group {
  margin-bottom: 30px;
  display: flex;
  flex-direction: column;
}

.row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

label {
  font-size: 0.9rem;
  margin-bottom: 5px;
}

input, .custom-select, textarea {
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(255, 255, 255, 0.7);
  color: white;
  padding: 10px 0;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s;
}

input:focus, .custom-select:focus, textarea:focus {
  border-bottom: 2px solid white;
}

/* Menu a tendina personalizzato */
.custom-select {
  appearance: none;
  cursor: pointer;
}

.custom-select option {
  color: #333;
}

/* Messaggio Area */
.message-box textarea {
  background-color: rgba(255, 255, 255, 0.1);
  border: none;
  padding: 15px;
  resize: vertical;
}

/* Disclaimer e Bottone */
.disclaimer {
  font-size: 0.7rem;
  line-height: 1.4;
  margin-bottom: 30px;
  opacity: 0.9;
}

.button-wrapper {
  display: flex;
  justify-content: flex-end;
}

.submit-btn {
  background-color: white;
  color: #f26532;
  border: none;
  padding: 12px 60px;
  font-weight: bold;
  font-size: 1rem;
  cursor: pointer;
  border-radius: 2px;
  transition: opacity 0.3s;
}

.submit-btn:hover {
  background-color: #f9f9f9;
  opacity: 0.9;
}

/* Responsive */
@media (max-width: 600px) {
  .row {
    grid-template-columns: 1fr;
  }
  .title {
    font-size: 2rem;
  }
}
</style>