<template>
  <div class="page">
    <div class="container">
      <h1>Come posso aiutarti?</h1>
      <p class="subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team?<br />
        Compilate i campi del modulo sottostante.
      </p>

      <form @submit.prevent="submitForm">
        <!-- Select -->
        <div class="field">
          <select v-model="form.reason" required>
            <option value="" disabled>Vorrei informazioni che riguardano...</option>
            <option>Ubersuggest</option>
            <option>Invitarti come speaker</option>
            <option>Richiedere una consulenza</option>
            <option>Fare una domanda generale</option>
          </select>
        </div>

        <!-- Name / Surname -->
        <div class="row">
          <div class="field">
            <input type="text" v-model="form.name" placeholder="Nome" required />
          </div>
          <div class="field">
            <input type="text" v-model="form.surname" placeholder="Cognome" required />
          </div>
        </div>

        <!-- Email -->
        <div class="field">
          <input type="email" v-model="form.email" placeholder="Email" required />
        </div>

        <!-- Message -->
        <div class="field">
          <textarea
            v-model="form.message"
            placeholder="Messaggio (Breve e dolce per cortesia)"
            rows="4"
            required
          ></textarea>
        </div>

        <!-- Privacy -->
        <p class="privacy">
          Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo da parte di NP Digital e dei suoi partner di tecnologie automatizzate, inclusi messaggi preregistrati, cellulari, sms ed e-mail, per contattare l'utente al numero o all'indirizzo e-mail forniti. Questo include anche il caso in cui il numero sia attualmente inserito in liste di non chiamata. Il consenso non è necessario per effettuare un acquisto. Informativa sulla privacy.
        </p>

        <!-- Submit -->
        <div class="actions">
          <button type="submit">INVIA</button>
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
      form: {
        reason: '',
        name: '',
        surname: '',
        email: '',
        message: ''
      }
    }
  },
  methods: {
    submitForm() {
      // placeholder submit logic
      console.log('Form inviato:', this.form)
      alert('Modulo inviato correttamente')
      this.resetForm()
    },
    resetForm() {
      this.form = {
        reason: '',
        name: '',
        surname: '',
        email: '',
        message: ''
      }
    }
  }
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background-color: #f2642e;
  display: flex;
  justify-content: center;
  align-items: center;
  color: #ffffff;
}

.container {
  width: 100%;
  max-width: 700px;
  padding: 40px 20px;
}

h1 {
  text-align: center;
  font-size: 42px;
  margin-bottom: 10px;
}

.subtitle {
  text-align: center;
  font-size: 16px;
  margin-bottom: 40px;
}

.field {
  margin-bottom: 25px;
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
  border-bottom: 2px solid rgba(255, 255, 255, 0.6);
  padding: 10px 5px;
  color: #ffffff;
  font-size: 14px;
}

input::placeholder,
textarea::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

select option {
  color: #000000;
}

textarea {
  resize: vertical;
  background: rgba(255, 255, 255, 0.15);
  border: none;
  padding: 15px;
}

.privacy {
  font-size: 11px;
  line-height: 1.5;
  margin-top: 30px;
}

.actions {
  margin-top: 30px;
  text-align: right;
}

button {
  background: #ffffff;
  color: #f2642e;
  border: none;
  padding: 12px 30px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}
</style>