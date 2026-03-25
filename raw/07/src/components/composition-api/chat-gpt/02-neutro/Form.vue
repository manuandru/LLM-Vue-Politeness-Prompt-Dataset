<template>
  <div class="page">
    <h1>Richiesta assistenza</h1>

    <form class="form" @submit.prevent="submitForm">
      <!-- RICHIEDENTE -->
      <section class="section">
        <h2 class="section-title">Richiedente</h2>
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
      </section>

      <!-- RICHIESTA -->
      <section class="section">
        <h2 class="section-title">Richiesta</h2>
        <div class="section-content">
          <div class="field">
            <label>Categoria di servizio *</label>
            <select v-model="form.categoria" required>
              <option value="" disabled>Seleziona una categoria</option>
              <option value="ambiente">Ambiente</option>
              <option value="autorizzazioni">Autorizzazioni</option>
            </select>
          </div>

          <div class="field">
            <label>Servizio *</label>
            <select v-model="form.servizio" required>
              <option value="" disabled>Seleziona un servizio</option>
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
            <small>{{ form.dettagli.length }}/600 caratteri</small>
          </div>
        </div>
      </section>

      <!-- PRIVACY -->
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

      <!-- SUBMIT -->
      <div class="actions">
        <button type="submit">Invia</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { reactive, computed, watch } from 'vue'

const form = reactive({
  nome: '',
  cognome: '',
  email: '',
  categoria: '',
  servizio: '',
  dettagli: '',
  privacy: false
})

const serviziPerCategoria = {
  ambiente: [
    'Istituzione colonia felina',
    'Autorizzazione paesaggistica semplificata'
  ],
  autorizzazioni: [
    'Accesso agli atti',
    'Valutazione preventiva',
    'Permesso di costruire'
  ]
}

const serviziDisponibili = computed(() => {
  return serviziPerCategoria[form.categoria] || []
})

watch(() => form.categoria, () => {
  form.servizio = ''
})

function submitForm() {
  alert('Richiesta inviata correttamente')
}
</script>

<style scoped>
.page {
  max-width: 800px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

h1 {
  margin-bottom: 24px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.section {
  background-color: #f0f0f0;
  border: 1px solid #ccc;
}

.section-title {
  padding: 12px;
  margin: 0;
  font-size: 18px;
}

.section-content {
  background-color: #ffffff;
  padding: 16px;
  display: grid;
  gap: 16px;
}

.field {
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 4px;
  font-weight: bold;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #ccc;
  font-size: 14px;
}

textarea {
  resize: vertical;
  min-height: 100px;
}

small {
  margin-top: 4px;
  color: #666;
}

.privacy-text {
  font-size: 14px;
}

.privacy-checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
}

.actions {
  display: flex;
  justify-content: flex-end;
}

button {
  background-color: #c8a165;
  color: #ffffff;
  border: none;
  padding: 10px 24px;
  cursor: pointer;
  font-size: 14px;
}

button:hover {
  background-color: #b38c52;
}
</style>
