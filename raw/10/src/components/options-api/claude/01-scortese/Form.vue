<template>
  <div id="app">
    <div class="contact-section">
      <div class="container">
        <h1 class="title">Come posso aiutarti?</h1>
        <p class="subtitle">
          Avete una domanda o siete interessati a lavorare con me e il mio team?<br>
          Compilate i campi del modulo sottostante.
        </p>

        <form @submit.prevent="handleSubmit" class="contact-form">
          <div class="form-group full-width">
            <select v-model="formData.subject" class="form-select" required>
              <option value="" disabled>Vorrei informazioni che riguardano...</option>
              <option value="ubersuggest">Ubersuggest</option>
              <option value="speaker">Invitarti come speaker</option>
              <option value="consulenza">Richiedere una consulenza</option>
              <option value="domanda">Fare una domanda generale</option>
            </select>
          </div>

          <div class="form-row">
            <div class="form-group half-width">
              <input
                v-model="formData.nome"
                type="text"
                placeholder="Nome"
                class="form-input"
                required
              >
            </div>
            <div class="form-group half-width">
              <input
                v-model="formData.cognome"
                type="text"
                placeholder="Cognome"
                class="form-input"
                required
              >
            </div>
          </div>

          <div class="form-group full-width">
            <input
              v-model="formData.email"
              type="email"
              placeholder="Email"
              class="form-input"
              required
            >
          </div>

          <div class="form-group full-width">
            <textarea
              v-model="formData.messaggio"
              placeholder="Messaggio [Breve e dolce per cortesia]"
              class="form-textarea"
              rows="6"
              required
            ></textarea>
          </div>

          <div class="form-group full-width">
            <p class="privacy-text">
              Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, chiamate, sms ed e-mail, per contattare l'utente al numero e all'indirizzo e-mail forniti. Questo include anche il caso in cui il numero sia attualmente inserito in liste di non chiamare. Il consenso non è necessario per effettuare un acquisto. <a href="#" class="privacy-link">Informativa sulla privacy</a>.
            </p>
          </div>

          <div class="form-group full-width button-container">
            <button type="submit" class="submit-button">INVIA</button>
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
        subject: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      console.log('Form submitted:', this.formData)
      alert('Modulo inviato con successo!')
      // Qui puoi aggiungere la logica per inviare i dati al backend
      this.resetForm()
    },
    resetForm() {
      this.formData = {
        subject: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      }
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.contact-section {
  background: linear-gradient(135deg, #ff7f50 0%, #ff6347 100%);
  min-height: 100vh;
  padding: 60px 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.container {
  max-width: 800px;
  width: 100%;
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
  margin-bottom: 50px;
  line-height: 1.6;
}

.contact-form {
  width: 100%;
}

.form-group {
  margin-bottom: 25px;
}

.full-width {
  width: 100%;
}

.form-row {
  display: flex;
  gap: 20px;
  margin-bottom: 25px;
}

.half-width {
  flex: 1;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 15px 20px;
  border: none;
  border-bottom: 2px solid rgba(255, 255, 255, 0.5);
  background: rgba(255, 255, 255, 0.2);
  color: white;
  font-size: 1rem;
  outline: none;
  transition: all 0.3s ease;
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

.form-select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='white' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 15px center;
  padding-right: 40px;
}

.form-select option {
  background: #ff6347;
  color: white;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  border-bottom-color: white;
  background: rgba(255, 255, 255, 0.3);
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.privacy-text {
  color: white;
  font-size: 0.85rem;
  line-height: 1.6;
  margin-bottom: 20px;
}

.privacy-link {
  color: white;
  text-decoration: underline;
}

.button-container {
  display: flex;
  justify-content: flex-end;
}

.submit-button {
  background: white;
  color: #ff6347;
  border: none;
  padding: 15px 50px;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 1px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.submit-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
  background: #fff;
}

.submit-button:active {
  transform: translateY(0);
}

@media (max-width: 768px) {
  .title {
    font-size: 2.5rem;
  }

  .form-row {
    flex-direction: column;
    gap: 0;
  }

  .half-width {
    width: 100%;
  }

  .button-container {
    justify-content: center;
  }

  .submit-button {
    width: 100%;
  }
}
</style>