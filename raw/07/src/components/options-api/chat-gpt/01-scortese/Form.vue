<template>
  <div class="container">
    <h1>Richiesta assistenza</h1>

    <form @submit.prevent="submitForm">
      <!-- BOX RICHIEDENTE -->
      <div class="section">
        <h2>Richiedente</h2>
        <div class="section-content">
          <div class="field">
            <label>Nome *</label>
            <input
              type="text"
              v-model="form.nome"
              placeholder="Inserisci il tuo nome"
              required
            />
          </div>

          <div class="field">
            <label>Cognome *</label>
            <input
              type="text"
              v-model="form.cognome"
              placeholder="Inserisci il tuo cognome"
              required
            />
          </div>

          <div class="field">
            <label>Email *</label>
            <input
              type="email"
              v-model="form.email"
              placeholder="Inserisci la tua email"
              required
            />
          </div>
        </div>
      </div>

      <!-- BOX RICHIESTA -->
      <div class="section">
        <h2>Richiesta</h2>
        <div class="section-content">
          <div class="field">
            <label>Categoria di servizio *</label>
            <select v-model="form.categoria" required>
              <option disabled value="">Seleziona una categoria</option>
              <option>Ambiente</option>
              <option>Autorizzazioni</option>
            </select>
          </div>

          <div class="field">
            <label>Servizio *</label>
            <select v-model="form.servizio" required>
              <option disabled value="">Seleziona un servizio</option>
              <option
                v-for="servizio in serviziDisponibili"
                :key="servizio"
              >
                {{ servizio }}
              </option>
            </select>
          </div>

          <div class="field">
            <label>Dettagli *</label>
            <textarea
              v-model="form.dettagli"
              placeholder="Inserisci i dettagli della richiesta"
              maxlength="600"
              required
            ></textarea>
            <small>{{ form.dettagli.length }} / 600 caratteri</small>
          </div>
        </div>
      </div>

      <!-- PRIVACY -->
      <p class="privacy-text">
        Per i dettagli sul trattamento dei dati personali consulta l'informativa
        sulla privacy.
      </p>

      <div class="privacy-check">
        <input
          type="checkbox"
          id="privacy"
          v-model="form.privacy"
          required
        />
        <label for="privacy">
          Ho letto e compreso l'informativa sulla privacy *
        </label>
      </div>

      <!-- SUBMIT -->
      <div class="actions">
        <button type="submit">Invia</button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {
      form: {
        nome: "",
        cognome: "",
        email: "",
        categoria: "",
        servizio: "",
        dettagli: "",
        privacy: false,
      },
    };
  },
  computed: {
    serviziDisponibili() {
      if (this.form.categoria === "Ambiente") {
        return [
          "Istituzione colonia felina",
          "Autorizzazione paesaggistica semplificata",
        ];
      }
      if (this.form.categoria === "Autorizzazioni") {
        return [
          "Accesso agli atti",
          "Valutazione preventiva",
          "Permesso di costruire",
        ];
      }
      return [];
    },
  },
  watch: {
    // Reset servizio quando cambia categoria
    "form.categoria"() {
      this.form.servizio = "";
    },
  },
  methods: {
    submitForm() {
      alert("Richiesta inviata con successo!");
      console.log(this.form);
    },
  },
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

h1 {
  margin-bottom: 30px;
}

.section {
  background-color: #e0e0e0;
  border: 1px solid #bdbdbd;
  margin-bottom: 25px;
  padding: 15px;
}

.section h2 {
  margin-bottom: 15px;
}

.section-content {
  background-color: #ffffff;
  padding: 20px;
  border: 1px solid #ccc;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
}

label {
  font-weight: bold;
  margin-bottom: 5px;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #bbb;
  border-radius: 4px;
}

textarea {
  resize: vertical;
  min-height: 100px;
}

small {
  margin-top: 5px;
  color: #555;
}

.privacy-text {
  margin-top: 20px;
}

.privacy-check {
  margin: 15px 0;
}

.actions {
  display: flex;
  justify-content: flex-end;
}

button {
  background-color: #c49a6c;
  color: #fff;
  border: none;
  padding: 10px 25px;
  font-size: 16px;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #b0895b;
}
</style>
