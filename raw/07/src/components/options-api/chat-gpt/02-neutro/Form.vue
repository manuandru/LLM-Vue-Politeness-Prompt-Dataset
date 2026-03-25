<template>
  <div class="page-container">
    <h1 class="page-title">Richiesta assistenza</h1>

    <form @submit.prevent="submitForm">
      <!-- ================= RICHIEDENTE ================= -->
      <div class="section">
        <h2 class="section-title">Richiedente</h2>

        <div class="section-content">
          <div class="form-group">
            <label>Nome *</label>
            <input
              type="text"
              v-model="form.nome"
              placeholder="Inserisci il tuo nome"
              required
            />
          </div>

          <div class="form-group">
            <label>Cognome *</label>
            <input
              type="text"
              v-model="form.cognome"
              placeholder="Inserisci il tuo cognome"
              required
            />
          </div>

          <div class="form-group">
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

      <!-- ================= RICHIESTA ================= -->
      <div class="section">
        <h2 class="section-title">Richiesta</h2>

        <div class="section-content">
          <div class="form-group">
            <label>Categoria di servizio *</label>
            <select v-model="form.categoria" required>
              <option disabled value="">Seleziona una categoria</option>
              <option value="Ambiente">Ambiente</option>
              <option value="Autorizzazioni">Autorizzazioni</option>
            </select>
          </div>

          <div class="form-group">
            <label>Servizio *</label>
            <select v-model="form.servizio" required>
              <option disabled value="">Seleziona un servizio</option>
              <option
                v-for="servizio in serviziDisponibili"
                :key="servizio"
                :value="servizio"
              >
                {{ servizio }}
              </option>
            </select>
          </div>

          <div class="form-group">
            <label>Dettagli *</label>
            <textarea
              v-model="form.dettagli"
              placeholder="Inserisci i dettagli della richiesta"
              :maxlength="maxDettagli"
              required
            ></textarea>
            <small class="char-counter">
              {{ form.dettagli.length }} / {{ maxDettagli }} caratteri
            </small>
          </div>
        </div>
      </div>

      <!-- ================= PRIVACY ================= -->
      <p class="privacy-text">
        Per i dettagli sul trattamento dei dati personali consulta l'informativa
        sulla privacy.
      </p>

      <div class="privacy-checkbox">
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

      <!-- ================= SUBMIT ================= -->
      <div class="submit-container">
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
      maxDettagli: 600,
      form: {
        nome: "",
        cognome: "",
        email: "",
        categoria: "",
        servizio: "",
        dettagli: "",
        privacy: false,
      },
      servizi: {
        Ambiente: [
          "Istituzione colonia felina",
          "Autorizzazione paesaggistica semplificata",
        ],
        Autorizzazioni: [
          "Accesso agli atti",
          "Valutazione preventiva",
          "Permesso di costruire",
        ],
      },
    };
  },
  computed: {
    serviziDisponibili() {
      return this.form.categoria
        ? this.servizi[this.form.categoria]
        : [];
    },
  },
  methods: {
    submitForm() {
      // Qui potrai gestire l'invio dei dati (API, validazioni aggiuntive, ecc.)
      alert("Richiesta inviata correttamente!");
      console.log(this.form);
    },
  },
};
</script>

<style scoped>
.page-container {
  max-width: 800px;
  margin: 0 auto;
  font-family: Arial, sans-serif;
}

.page-title {
  margin-bottom: 20px;
}

.section {
  background-color: #e0e0e0;
  border: 1px solid #bdbdbd;
  padding: 15px;
  margin-bottom: 20px;
}

.section-title {
  margin-bottom: 10px;
}

.section-content {
  background-color: #ffffff;
  padding: 15px;
  border: 1px solid #cccccc;
}

.form-group {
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
  border: 1px solid #bdbdbd;
  border-radius: 4px;
}

textarea {
  resize: vertical;
  min-height: 100px;
}

.char-counter {
  font-size: 12px;
  color: #666;
  text-align: right;
}

.privacy-text {
  margin-top: 20px;
}

.privacy-checkbox {
  margin: 10px 0 30px;
}

.submit-container {
  display: flex;
  justify-content: flex-end;
}

button {
  background-color: #c4a484; /* marrone chiaro */
  color: #000;
  border: none;
  padding: 10px 25px;
  cursor: pointer;
  font-size: 16px;
  border-radius: 4px;
}

button:hover {
  opacity: 0.9;
}
</style>
