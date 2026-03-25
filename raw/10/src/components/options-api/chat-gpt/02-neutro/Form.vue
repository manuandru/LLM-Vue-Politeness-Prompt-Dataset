<template>
  <div class="contact-page">
    <div class="container">
      <h1>Come posso aiutarti?</h1>
      <p class="subtitle">
        Avete una domanda o siete interessati a lavorare con me e il mio team?<br />
        Compilate i campi del modulo sottostante.
      </p>

      <form @submit.prevent="submitForm">
        <!-- Dropdown -->
        <div class="form-group">
          <select v-model="form.topic" required>
            <option value="" disabled>
              Vorrei informazioni che riguardano...
            </option>
            <option value="general">
              Fare una domanda generale
            </option>
            <option value="ubersuggest">
              Ubersuggest
            </option>
            <option value="speaker">
              Invitarti come speaker
            </option>
            <option value="consulting">
              Richiedere una consulenza
            </option>
          </select>
        </div>

        <!-- Nome e Cognome -->
        <div class="row">
          <div class="form-group">
            <input
              type="text"
              placeholder="Nome"
              v-model="form.firstName"
              required
            />
          </div>

          <div class="form-group">
            <input
              type="text"
              placeholder="Cognome"
              v-model="form.lastName"
              required
            />
          </div>
        </div>

        <!-- Email -->
        <div class="form-group">
          <input
            type="email"
            placeholder="Email"
            v-model="form.email"
            required
          />
        </div>

        <!-- Messaggio -->
        <div class="form-group">
          <textarea
            placeholder="Messaggio (Breve e dolce per cortesia)"
            v-model="form.message"
            rows="5"
            required
          ></textarea>
        </div>

        <!-- Privacy -->
        <p class="privacy">
          Facendo clic sul pulsante sottostante, l’utente acconsente all’utilizzo
          da parte di NP Digital e dei suoi partner di tecnologie automatizzate,
          inclusi messaggi preregistrati, cellulari, sms ed e-mail, per contattare
          l’utente al numero e all’indirizzo e-mail forniti.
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
  name: "ContactForm",
  data() {
    return {
      form: {
        topic: "",
        firstName: "",
        lastName: "",
        email: "",
        message: ""
      }
    };
  },
  methods: {
    submitForm() {
      // Qui puoi integrare una chiamata API (Axios / Fetch)
      console.log("Dati inviati:", this.form);

      alert("Messaggio inviato con successo!");

      // Reset form
      this.form = {
        topic: "",
        firstName: "",
        lastName: "",
        email: "",
        message: ""
      };
    }
  }
};
</script>

<style scoped>
.contact-page {
  min-height: 100vh;
  background-color: #f36a3d;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
  font-family: Arial, Helvetica, sans-serif;
}

.container {
  width: 100%;
  max-width: 900px;
  padding: 40px 20px;
}

h1 {
  font-size: 48px;
  font-weight: bold;
  margin-bottom: 10px;
}

.subtitle {
  font-size: 16px;
  margin-bottom: 40px;
  line-height: 1.5;
}

form {
  width: 100%;
}

.form-group {
  margin-bottom: 25px;
}

.row {
  display: flex;
  gap: 30px;
}

input,
select,
textarea {
  width: 100%;
  background: transparent;
  border: none;
  border-bottom: 1px solid #ffffff;
  color: #ffffff;
  padding: 10px 0;
  font-size: 16px;
}

select option {
  color: #000000;
}

textarea {
  border: 1px solid rgba(255, 255, 255, 0.4);
  padding: 15px;
  resize: vertical;
}

input::placeholder,
textarea::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
}

.privacy {
  font-size: 12px;
  line-height: 1.4;
  opacity: 0.9;
  margin-top: 20px;
}

.actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

button {
  background-color: #ffffff;
  color: #f36a3d;
  border: none;
  padding: 12px 30px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
}

button:hover {
  background-color: #f1f1f1;
}
</style>
