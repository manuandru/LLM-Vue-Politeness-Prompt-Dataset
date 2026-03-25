<template>
  <div class="page">
    <h1>Come posso aiutarti?</h1>
    <p class="subtitle">
      Avete una domanda o siete interessati a lavorare con me e il mio team?<br />
      Compilate i campi del modulo sottostante.
    </p>

    <form @submit.prevent="submitForm" class="form">
      <!-- Select -->
      <select v-model="form.topic" required>
        <option disabled value="">Vorrei informazioni che riguardano...</option>
        <option>Ubersuggest</option>
        <option>Invitarti come speaker</option>
        <option>Richiedere una consulenza</option>
        <option>Fare una domanda generale</option>
      </select>

      <!-- Nome / Cognome -->
      <div class="row">
        <input
          type="text"
          placeholder="Nome"
          v-model="form.nome"
          required
        />
        <input
          type="text"
          placeholder="Cognome"
          v-model="form.cognome"
          required
        />
      </div>

      <!-- Email -->
      <input
        type="email"
        placeholder="Email"
        v-model="form.email"
        required
      />

      <!-- Messaggio -->
      <textarea
        placeholder="Messaggio (Breve e dolce per cortesia)"
        v-model="form.messaggio"
        required
      ></textarea>

      <!-- Privacy text -->
      <p class="privacy">
        Facendo clic sul pulsante sottostante, l'utente acconsente all'utilizzo
        da parte di NP Digital e dei suoi partner di tecnologie automatizzate,
        inclusi messaggi preregistrati, cellulari, sms ed e-mail, per contattare
        l'utente al numero e all'indirizzo e-mail forniti. Questo include anche
        il caso in cui il numero sia attualmente inserito in liste di non
        chiamata. Il consenso non è necessario per effettuare un acquisto.
        Informativa sulla privacy.
      </p>

      <!-- Submit -->
      <button type="submit">INVIA</button>
    </form>
  </div>
</template>

<script>
export default {
  name: "ContactForm",
  data() {
    return {
      form: {
        topic: "",
        nome: "",
        cognome: "",
        email: "",
        messaggio: ""
      }
    };
  },
  methods: {
    submitForm() {
      // Qui puoi collegare API / fetch / axios
      console.log("Form inviato:", this.form);

      // Reset base
      this.form = {
        topic: "",
        nome: "",
        cognome: "",
        email: "",
        messaggio: ""
      };
    }
  }
};
</script>

<style scoped>
.page {
  min-height: 100vh;
  background-color: #f26430;
  color: white;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 60px 20px;
  box-sizing: border-box;
}

h1 {
  font-size: 48px;
  margin-bottom: 20px;
}

.subtitle {
  text-align: center;
  margin-bottom: 50px;
  line-height: 1.5;
}

.form {
  width: 100%;
  max-width: 900px;
  display: flex;
  flex-direction: column;
  gap: 25px;
}

select,
input,
textarea {
  background: transparent;
  border: none;
  border-bottom: 2px solid white;
  color: white;
  padding: 12px 8px;
  font-size: 16px;
  outline: none;
}

select option {
  color: black;
}

.row {
  display: flex;
  gap: 40px;
}

.row input {
  flex: 1;
}

textarea {
  border: none;
  background-color: rgba(255, 255, 255, 0.2);
  min-height: 150px;
  resize: vertical;
}

textarea::placeholder,
input::placeholder {
  color: rgba(255, 255, 255, 0.8);
}

.privacy {
  font-size: 12px;
  line-height: 1.4;
  opacity: 0.9;
}

button {
  align-self: flex-end;
  background-color: white;
  color: #f26430;
  border: none;
  padding: 12px 40px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}
</style>
