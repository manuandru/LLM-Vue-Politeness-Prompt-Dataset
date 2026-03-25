<template>
  <div class="container">
    <h1 class="title">Richiesta assistenza</h1>
    
    <form @submit.prevent="handleSubmit">
      <!-- Sezione Richiedente -->
      <div class="section">
        <h2 class="section-title">Richiedente</h2>
        <div class="section-content">
          <div class="form-group">
            <label for="nome">Nome *</label>
            <input
              id="nome"
              v-model="form.nome"
              type="text"
              placeholder="Inserisci il tuo nome"
              required
            />
          </div>

          <div class="form-group">
            <label for="cognome">Cognome *</label>
            <input
              id="cognome"
              v-model="form.cognome"
              type="text"
              placeholder="Inserisci il tuo cognome"
              required
            />
          </div>

          <div class="form-group">
            <label for="email">Email *</label>
            <input
              id="email"
              v-model="form.email"
              type="email"
              placeholder="Inserisci la tua email"
              required
            />
          </div>
        </div>
      </div>

      <!-- Sezione Richiesta -->
      <div class="section">
        <h2 class="section-title">Richiesta</h2>
        <div class="section-content">
          <div class="form-group">
            <label for="categoria">Categoria di servizio *</label>
            <select
              id="categoria"
              v-model="form.categoria"
              @change="resetServizio"
              required
            >
              <option value="" disabled>Seleziona una categoria</option>
              <option value="ambiente">Ambiente</option>
              <option value="autorizzazioni">Autorizzazioni</option>
            </select>
          </div>

          <div class="form-group">
            <label for="servizio">Servizio *</label>
            <select
              id="servizio"
              v-model="form.servizio"
              :disabled="!form.categoria"
              required
            >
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

          <div class="form-group">
            <label for="dettagli">Dettagli *</label>
            <textarea
              id="dettagli"
              v-model="form.dettagli"
              placeholder="Inserisci i dettagli della richiesta"
              maxlength="600"
              rows="5"
              required
            ></textarea>
            <div class="char-counter">{{ form.dettagli.length }}/600 caratteri</div>
          </div>
        </div>
      </div>

      <!-- Privacy -->
      <div class="privacy-section">
        <p class="privacy-text">
          Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.
        </p>
        <div class="checkbox-group">
          <input
            id="privacy"
            v-model="form.privacyAccettata"
            type="checkbox"
            required
          />
          <label for="privacy">Ho letto e compreso l'informativa sulla privacy *</label>
        </div>
      </div>

      <!-- Pulsante Invia -->
      <div class="button-container">
        <button type="submit" class="submit-button">Invia</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Definizione dei servizi per categoria
const servizi = {
  ambiente: [
    'Istituzione colonia felina',
    'Autorizzazione paesaggistica semplificata'
  ],
  autorizzazioni: [
    'Accesso agli atti',
    'Valutazione preventiva',
    'Permesso di costruire'
  ]
};

// Stato del form
const form = ref({
  nome: '',
  cognome: '',
  email: '',
  categoria: '',
  servizio: '',
  dettagli: '',
  privacyAccettata: false
});

// Calcola i servizi disponibili in base alla categoria selezionata
const serviziDisponibili = computed(() => {
  return form.value.categoria ? servizi[form.value.categoria] : [];
});

// Reset del campo servizio quando cambia la categoria
const resetServizio = () => {
  form.value.servizio = '';
};

// Gestione invio form
const handleSubmit = () => {
  console.log('Form inviato:', form.value);
  alert('Richiesta inviata con successo!');
  
  // Reset del form dopo l'invio
  form.value = {
    nome: '',
    cognome: '',
    email: '',
    categoria: '',
    servizio: '',
    dettagli: '',
    privacyAccettata: false
  };
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.title {
  font-size: 32px;
  font-weight: 600;
  color: #333;
  margin-bottom: 30px;
  text-align: center;
}

.section {
  background-color: #f5f5f5;
  border: 1px solid #d0d0d0;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 25px;
}

.section-title {
  font-size: 20px;
  font-weight: 600;
  color: #333;
  margin: 0 0 15px 0;
}

.section-content {
  background-color: white;
  border-radius: 6px;
  padding: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group:last-child {
  margin-bottom: 0;
}

label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  color: #333;
  margin-bottom: 8px;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
  font-family: inherit;
  transition: border-color 0.2s;
}

input[type="text"]:focus,
input[type="email"]:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #999;
}

select:disabled {
  background-color: #f0f0f0;
  cursor: not-allowed;
}

textarea {
  resize: vertical;
  min-height: 100px;
}

.char-counter {
  text-align: right;
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}

.privacy-section {
  margin-bottom: 25px;
}

.privacy-text {
  font-size: 14px;
  color: #333;
  margin-bottom: 12px;
  line-height: 1.5;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

.checkbox-group input[type="checkbox"] {
  width: auto;
  margin: 0;
  cursor: pointer;
}

.checkbox-group label {
  margin: 0;
  cursor: pointer;
  font-size: 14px;
  font-weight: 400;
}

.button-container {
  display: flex;
  justify-content: flex-end;
}

.submit-button {
  background-color: #a67c52;
  color: white;
  padding: 12px 40px;
  font-size: 16px;
  font-weight: 500;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #8d6a44;
}

.submit-button:active {
  background-color: #7a5a39;
}
</style>