<template>
  <form class="container" @submit.prevent="submitForm">
    <h1>Richiesta assistenza</h1>

    <!-- RICHIEDENTE -->
    <section class="section">
      <h2>Richiedente</h2>
      <div class="box">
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
      <h2>Richiesta</h2>
      <div class="box">
        <div class="field">
          <label>Categoria di servizio *</label>
          <select v-model="form.categoria" required>
            <option disabled value="">Seleziona una categoria</option>
            <option value="Ambiente">Ambiente</option>
            <option value="Autorizzazioni">Autorizzazioni</option>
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
          <small>{{ caratteriRimanenti }} / 600 caratteri</small>
        </div>
      </div>
    </section>

    <!-- PRIVACY -->
    <p class="privacy-text">
      Per i dettagli sul trattamento dei dati personali consulta l'informativa
      sulla privacy.
    </p>

    <div class="privacy-check">
      <input type="checkbox" v-model="form.privacy" required />
      <label>Ho letto e compreso l'informativa sulla privacy *</label>
    </div>

    <!-- SUBMIT -->
    <div class="actions">
      <button type="submit" :disabled="!formValido">Invia</button>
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
  Ambiente: [
    "Istituzione colonia felina",
    "Autorizzazione paesaggistica semplificata",
  ],
  Autorizzazioni: [
    "Accesso agli atti",
    "Valutazione preventiva",
    "Permesso di costruire",
  ],
};

const serviziDisponibili = computed(() =>
  form.categoria ? servizi[form.categoria] : []
);

watch(
  () => form.categoria,
  () => {
    form.servizio = "";
  }
);

const caratteriRimanenti = computed(() => form.dettagli.length);

const formValido = computed(() =>
  form.nome &&
  form.cognome &&
  form.email &&
  form.categoria &&
  form.servizio &&
  form.dettagli &&
  form.privacy
);

const submitForm = () => {
  alert("Modulo inviato correttamente!");
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: auto;
  font-family: Arial, sans-serif;
}

h1 {
  margin-bottom: 24px;
}

.section {
  background: #e0e0e0;
  border: 1px solid #bdbdbd;
  padding: 16px;
  margin-bottom: 20px;
}

.section h2 {
  margin-bottom: 12px;
}

.box {
  background: #ffffff;
  padding: 16px;
  border: 1px solid #ccc;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 12px;
}

label {
  font-weight: bold;
  margin-bottom: 4px;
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
  align-self: flex-end;
  color: #666;
}

.privacy-text {
  margin-top: 20px;
}

.privacy-check {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
}

.actions {
  display: flex;
  justify-content: flex-end;
}

button {
  background-color: #c4a484;
  color: #fff;
  border: none;
  padding: 10px 24px;
  border-radius: 4px;
  cursor: pointer;
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
