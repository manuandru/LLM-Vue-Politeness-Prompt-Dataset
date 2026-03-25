<template>
  <form class="form-container" @submit.prevent="submitForm">
    <h1 class="page-title">Richiesta assistenza</h1>

    <!-- RICHIEDENTE -->
    <section class="section">
      <div class="section-header">Richiedente</div>
      <div class="section-body">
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
    </section>

    <!-- RICHIESTA -->
    <section class="section">
      <div class="section-header">Richiesta</div>
      <div class="section-body">
        <div class="field">
          <label>Categoria di servizio *</label>
          <select v-model="form.categoria" required>
            <option disabled value="">Seleziona una categoria</option>
            <option value="ambiente">Ambiente</option>
            <option value="autorizzazioni">Autorizzazioni</option>
          </select>
        </div>

        <div class="field">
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

        <div class="field">
          <label>Dettagli *</label>
          <textarea
            v-model="form.dettagli"
            placeholder="Inserisci i dettagli della richiesta"
            maxlength="600"
            required
          ></textarea>
          <div class="char-counter">
            {{ form.dettagli.length }} / 600 caratteri
          </div>
        </div>
      </div>
    </section>

    <!-- PRIVACY -->
    <div class="privacy">
      <p>
        Per i dettagli sul trattamento dei dati personali consulta
        l'informativa sulla privacy.
      </p>

      <label class="checkbox">
        <input type="checkbox" v-model="form.privacy" required />
        Ho letto e compreso l'informativa sulla privacy *
      </label>
    </div>

    <!-- SUBMIT -->
    <div class="actions">
      <button type="submit" :disabled="!formValido">
        Invia
      </button>
    </div>
  </form>
</template>

<script setup>
import { reactive, computed, watch } from "vue";

const form = reactive({
  nome: "",
  cognome: "",
  email: "",
  categoria: "",
  servizio: "",
  dettagli: "",
  privacy: false,
});

const servizi = {
  ambiente: [
    "Istituzione colonia felina",
    "Autorizzazione paesaggistica semplificata",
  ],
  autorizzazioni: [
    "Accesso agli atti",
    "Valutazione preventiva",
    "Permesso di costruire",
  ],
};

const serviziDisponibili = computed(() => {
  return servizi[form.categoria] || [];
});

// reset servizio se cambia categoria
watch(() => form.categoria, () => {
  form.servizio = "";
});

const formValido = computed(() => {
  return (
    form.nome &&
    form.cognome &&
    form.email &&
    form.categoria &&
    form.servizio &&
    form.dettagli &&
    form.privacy
  );
});

const submitForm = () => {
  alert("Richiesta inviata correttamente!");
  console.log({ ...form });
};
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
  color: #333;
}

.page-title {
  margin-bottom: 30px;
}

.section {
  border: 1px solid #ccc;
  background-color: #e6e6e6;
  margin-bottom: 25px;
}

.section-header {
  font-weight: bold;
  padding: 10px;
}

.section-body {
  background-color: #fff;
  padding: 20px;
}

.field {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 5px;
  font-weight: 600;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

textarea {
  resize: vertical;
  min-height: 100px;
}

.char-counter {
  font-size: 12px;
  text-align: right;
  color: #666;
}

.privacy {
  margin-top: 20px;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
}

.actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

button {
  background-color: #c4a484;
  color: #fff;
  border: none;
  padding: 10px 25px;
  font-size: 16px;
  cursor: pointer;
  border-radius: 4px;
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
