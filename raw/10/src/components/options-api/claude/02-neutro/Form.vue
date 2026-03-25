<template>
  <div id="app">
    <div class="contact-section">
      <div class="container">
        <h1 class="title">Come posso aiutarti?</h1>
        <p class="subtitle">
          Avete una domanda o siete interessati a lavorare con me e il mio team?
        </p>
        <p class="subtitle">Compilate i campi del modulo sottostante.</p>

        <form @submit.prevent="handleSubmit" class="contact-form">
          <!-- Dropdown -->
          <div class="form-group">
            <select 
              v-model="formData.topic" 
              class="form-select"
              required
            >
              <option value="" disabled>
                Vorrei informazioni che riguardano...
              </option>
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

          <!-- Privacy -->
          <div class="privacy-text">
            <p>
              Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, cellulare, sms ed e-mail, per contattare l'utente al numero e all'indirizzo e-mail forniti. Questo include anche i casi in cui il numero sia attualmente inserito in liste di non chiamare. Il consenso non è necessario per effettuare un acquisto. Informativa sulla privacy.
            </p>
          </div>

          <!-- Submit Button -->
          <div class="form-group">
            <button type="submit" class="submit-button">
              INVIA
            </button>
          </div>

          <!-- Messaggio di conferma -->
          <div v-if="showSuccess" class="success-message">
            <p>✓ Messaggio inviato con successo!</p>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      formData: {
        topic: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      },
      showSuccess: false
    };
  },
  methods: {
    handleSubmit() {
      // Validazione del form
      if (this.isFormValid()) {
        console.log('Dati del form:', this.formData);
        
        // Mostra messaggio di successo
        this.showSuccess = true;
        
        // Resetta il form dopo 3 secondi
        setTimeout(() => {
          this.resetForm();
        }, 3000);
      }
    },
    isFormValid() {
      return (
        this.formData.topic &&
        this.formData.nome &&
        this.formData.cognome &&
        this.formData.email &&
        this.formData.messaggio
      );
    },
    resetForm() {
      this.formData = {
        topic: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      };
      this.showSuccess = false;
    }
  }
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.contact-section {
  background: linear-gradient(135deg, #ff7e5f 0%, #ff6b4a 100%);
  min-height: 100vh;
  padding: 60px 20px;
}

.container {
  max-width: 800px;
  margin: 0 auto;
}

.title {
  color: white;
  font-size: 3.5rem;
  font-weight: 700;
  text-align: center;
  margin-bottom: 30px;
}

.subtitle {
  color: white;
  font-size: 1.1rem;
  text-align: center;
  margin-bottom: 10px;
}

.contact-form {
  margin-top: 60px;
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

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 15px 0;
  background: transparent;
  border: none;
  border-bottom: 2px solid rgba(255, 255, 255, 0.5);
  color: white;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s ease;
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  border-bottom-color: white;
}

.form-select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath fill='white' d='M1 1l5 5 5-5'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
  padding-right: 30px;
}

.form-select option {
  background-color: #ff6b4a;
  color: white;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  font-family: inherit;
}

.privacy-text {
  margin: 30px 0;
}

.privacy-text p {
  color: white;
  font-size: 0.85rem;
  line-height: 1.6;
}

.submit-button {
  background-color: white;
  color: #ff6b4a;
  border: none;
  padding: 15px 50px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  letter-spacing: 1px;
}

.submit-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.submit-button:active {
  transform: translateY(0);
}

.success-message {
  margin-top: 20px;
  padding: 15px;
  background-color: rgba(255, 255, 255, 0.2);
  border-radius: 5px;
  text-align: center;
}

.success-message p {
  color: white;
  font-size: 1.1rem;
  font-weight: 600;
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
}
</style>