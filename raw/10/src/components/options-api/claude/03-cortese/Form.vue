<template>
  <div class="form-container">
    <div class="form-content">
      <h1 class="form-title">Come posso aiutarti?</h1>
      
      <p class="form-subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team?
      </p>
      <p class="form-subtitle-secondary">
        Compilate i campi del modulo sottostante.
      </p>

      <form @submit.prevent="handleSubmit" class="contact-form">
        <!-- Dropdown per il tipo di richiesta -->
        <div class="form-group">
          <select 
            v-model="formData.requestType" 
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
              v-model="formData.firstName"
              type="text"
              placeholder="Nome"
              class="form-input"
              required
            />
          </div>
          <div class="form-group half">
            <input
              v-model="formData.lastName"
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
            v-model="formData.message"
            placeholder="Messaggio [Breve e dolce per cortesia]"
            class="form-textarea"
            rows="6"
            required
          ></textarea>
        </div>

        <!-- Privacy notice -->
        <p class="privacy-text">
          Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, cellulari, SMS ed e-mail, per contattare l'utente al numero e all'indirizzo e-mail forniti. Questo include anche i casi in cui il numero sia attualmente inserito in liste di non chiamare. Il consenso non è necessario per effettuare un acquisto. 
          <a href="#" class="privacy-link">Informativa sulla privacy</a>.
        </p>

        <!-- Pulsante Invia -->
        <div class="form-group">
          <button type="submit" class="submit-button">
            INVIA
          </button>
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
        requestType: '',
        firstName: '',
        lastName: '',
        email: '',
        message: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      // Validazione form
      if (this.validateForm()) {
        console.log('Form inviato:', this.formData);
        
        // Qui puoi aggiungere la logica per inviare i dati al server
        // ad esempio con axios o fetch
        
        alert('Form inviato con successo!');
        this.resetForm();
      }
    },
    validateForm() {
      // Validazione base - puoi aggiungere controlli più specifici
      if (!this.formData.requestType) {
        alert('Seleziona un tipo di richiesta');
        return false;
      }
      if (!this.formData.firstName || !this.formData.lastName) {
        alert('Inserisci nome e cognome');
        return false;
      }
      if (!this.formData.email || !this.isValidEmail(this.formData.email)) {
        alert('Inserisci un indirizzo email valido');
        return false;
      }
      if (!this.formData.message) {
        alert('Inserisci un messaggio');
        return false;
      }
      return true;
    },
    isValidEmail(email) {
      // Regex per validare email
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return emailRegex.test(email);
    },
    resetForm() {
      // Reset del form dopo l'invio
      this.formData = {
        requestType: '',
        firstName: '',
        lastName: '',
        email: '',
        message: ''
      };
    }
  }
}
</script>

<style scoped>
.form-container {
  background: linear-gradient(135deg, #ff7b54 0%, #ff6b47 100%);
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.form-content {
  max-width: 800px;
  width: 100%;
}

.form-title {
  color: white;
  font-size: 3.5rem;
  font-weight: 700;
  text-align: center;
  margin-bottom: 30px;
  letter-spacing: -1px;
}

.form-subtitle {
  color: white;
  text-align: center;
  font-size: 1.1rem;
  margin-bottom: 8px;
  font-weight: 400;
}

.form-subtitle-secondary {
  color: white;
  text-align: center;
  font-size: 1.1rem;
  margin-bottom: 50px;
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

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 15px 20px;
  background: transparent;
  border: none;
  border-bottom: 2px solid rgba(255, 255, 255, 0.5);
  color: white;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.3s ease;
}

.form-input::placeholder,
.form-select option:first-child,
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
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='white' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
  padding-right: 35px;
}

.form-select option {
  background-color: #ff7b54;
  color: white;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
  font-family: inherit;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.3);
  padding: 20px;
}

.privacy-text {
  color: white;
  font-size: 0.85rem;
  line-height: 1.6;
  margin-bottom: 30px;
  text-align: justify;
}

.privacy-link {
  color: white;
  text-decoration: underline;
}

.submit-button {
  background-color: white;
  color: #ff7b54;
  border: none;
  padding: 18px 60px;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 4px;
  display: block;
  margin-left: auto;
}

.submit-button:hover {
  background-color: #f0f0f0;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.submit-button:active {
  transform: translateY(0);
}

/* Responsive */
@media (max-width: 768px) {
  .form-title {
    font-size: 2.5rem;
  }
  
  .form-row {
    flex-direction: column;
    gap: 0;
  }
  
  .form-group.half {
    margin-bottom: 25px;
  }
  
  .submit-button {
    width: 100%;
  }
}
</style>