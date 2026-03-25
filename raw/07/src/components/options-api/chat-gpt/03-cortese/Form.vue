<template>
  <div class="form-container">
    <h1>Richiesta assistenza</h1>

    <!-- RICHIEDENTE -->
    <div class="section">
      <div class="section-header">Richiedente</div>
      <div class="section-body">
        <div class="field">
          <label>Nome *</label>
          <input
            type="text"
            placeholder="Inserisci il tuo nome"
            v-model="form.nome"
            required
          />
        </div>

        <div class="field">
          <label>Cognome *</label>
          <input
            type="text"
            placeholder="Inserisci il tuo cognome"
            v-model="form.cognome"
            required
          />
        </div>

        <div class="field">
          <label>Email *</label>
          <input
            type="email"
            placeholder="Inserisci la tua email"
            v-model="form.email"
            required
          />
        </div>
      </div>
    </div>

    <!-- RICHIESTA -->
    <div class="section">
      <div class="section-header">Richiesta</div>
      <div class="section-body">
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
            placeholder="Inserisci i dettagli della richiesta"
            v-model="form.dettagli"
            :maxlength="maxDettagli"
            required
          ></textarea>
          <small>
            {{ form.dettagli.length }} / {{ maxDettagli }} caratteri
          </small>
        </div>
      </div>
    </div>

    <!-- PRIVACY -->
    <p class="privacy-text">
      Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.
    </p>

    <div class="privacy-checkbox">
      <input type="checkbox" id="privacy" v-model="form.privacy" required />
      <label for="privacy">
        Ho letto e compreso l'informativa sulla privacy *
      </label>
    </div>

    <!-- INVIO -->
    <div class="actions">
      <button @click="submitForm">Invia</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    return {
      maxDettagli: 600,
      form: {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacy: false
      },
      servizi: {
        Ambiente: [
          'Istituzione colonia felina',
          'Autorizzazione paesaggistica semplificata'
        ],
        Autorizzazioni: [
          'Accesso agli atti',
          'Valutazione preventiva',
          'Permesso di costruire'
        ]
      }
    }
  },
  computed: {
    serviziDisponibili() {
      return this.form.categoria
        ? this.servizi[this.form.categoria]
        : []
    }
  },
  methods: {
    submitForm() {
      if (!this.form.privacy) {
        alert('Devi accettare l\'informativa sulla privacy')
        return
      }

      alert('Richiesta inviata con successo!')
      console.log(this.form)
    }
  }
}
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 0 auto;
  background-color: #ffffff;
  padding: 20px;
  border-radius: 4px;
}

h1 {
  margin-bottom: 20px;
}

.section {
  border: 1px solid #ccc;
  background-color: #eaeaea;
  margin-bottom: 20px;
}

.section-header {
  padding: 10px;
  font-weight: bold;
}

.section-body {
  background-color: #ffffff;
  padding: 15px;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
}

label {
  margin-bottom: 5px;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 3px;
}

textarea {
  min-height: 100px;
  resize: vertical;
}

small {
  margin-top: 5px;
  color: #666;
}

.privacy-text {
  margin-top: 20px;
}

.privacy-checkbox {
  margin-top: 10px;
}

.actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

button {
  background-color: #c49a6c;
  border: none;
  color: #fff;
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 3px;
}

button:hover {
  background-color: #b0895b;
}
</style>
