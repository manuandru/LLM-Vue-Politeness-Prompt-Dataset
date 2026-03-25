<template>
  <div class="form-wrapper">
    <h1>Come posso aiutarti?</h1>
    <p class="subtitle">
      Avete una domanda o siete interessati a lavorare con me e il mio team?<br />
      Compilate i campi del modulo sottostante.
    </p>

    <form @submit.prevent="handleSubmit">
      <!-- Select -->
      <div class="field">
        <select v-model="form.topic" required>
          <option disabled value="">Vorrei informazioni che riguardano...</option>
          <option>Fare una domanda generale</option>
          <option>Ubersuggest</option>
          <option>Invitarti come speaker</option>
          <option>Richiedere una consulenza</option>
        </select>
      </div>

      <!-- Nome e Cognome -->
      <div class="row">
        <div class="field">
          <input
            type="text"
            v-model="form.nome"
            placeholder="Nome"
            required
          />
        </div>
        <div class="field">
          <input
            type="text"
            v-model="form.cognome"
            placeholder="Cognome"
            required
          />
        </div>
      </div>

      <!-- Email -->
      <div class="field">
        <input
          type="email"
          v-model="form.email"
          placeholder="Email"
          required
        />
      </div>

      <!-- Messaggio -->
      <div class="field">
        <textarea
          v-model="form.messaggio"
          placeholder="Messaggio (Breve e dolce per cortesia)"
          rows="5"
          required
        ></textarea>
      </div>

      <!-- Privacy -->
      <p class="privacy">
        Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo
        dei dati forniti per essere ricontattato. Informativa sulla privacy.
      </p>

      <!-- Submit -->
      <button type="submit">INVIA</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'ContactForm',
  data() {
    return {
      form: {
        topic: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      // Qui potrai collegare una chiamata API o un servizio di invio email
      console.log('Dati inviati:', this.form)

      // Reset del form
      this.form = {
        topic: '',
        nome: '',
        cognome: '',
        email: '',
        messaggio: ''
      }

      alert('Messaggio inviato con successo!')
    }
  }
}
</script>

<style scoped>
.form-wrapper {
  min-height: 100vh;
  background-color: #f26432;
  color: white;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  box-sizing: border-box;
}

h1 {
  font-size: 48px;
  margin-bottom: 16px;
}

.subtitle {
  text-align: center;
  margin-bottom: 40px;
  font-size: 16px;
}

form {
  width: 100%;
  max-width: 700px;
}

.field {
  margin-bottom: 24px;
}

.row {
  display: flex;
  gap: 20px;
}

input,
select,
textarea {
  width: 100%;
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(255, 255, 255, 0.6);
  color: white;
  padding: 10px 5px;
  font-size: 14px;
  outline: none;
}

input::placeholder,
textarea::placeholder {
  color: rgba(255, 255, 255, 0.7);
}

select option {
  color: black;
}

textarea {
  background-color: rgba(255, 255, 255, 0.2);
  border: none;
  padding: 15px;
}

.privacy {
  font-size: 11px;
  line-height: 1.4;
  margin-bottom: 30px;
}

button {
  background-color: white;
  color: #f26432;
  border: none;
  padding: 12px 30px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}

@media (max-width: 600px) {
  .row {
    flex-direction: column;
  }

  h1 {
    font-size: 36px;
  }
}
</style>
