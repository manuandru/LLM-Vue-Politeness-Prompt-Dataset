<template>
  <div class="container">
    <h1 class="main-title">Richiesta assistenza</h1>

    <form @submit.prevent="handleSubmit" class="assistance-form">
      <!-- Sezione Richiedente -->
      <div class="form-section">
        <h2 class="section-title">Richiedente</h2>
        <div class="section-content">
          <div class="form-group">
            <label for="nome" class="form-label">
              Nome <span class="required">*</span>
            </label>
            <input
              id="nome"
              v-model="formData.nome"
              type="text"
              class="form-input"
              placeholder="Inserisci il tuo nome"
              required
            />
          </div>

          <div class="form-group">
            <label for="cognome" class="form-label">
              Cognome <span class="required">*</span>
            </label>
            <input
              id="cognome"
              v-model="formData.cognome"
              type="text"
              class="form-input"
              placeholder="Inserisci il tuo cognome"
              required
            />
          </div>

          <div class="form-group">
            <label for="email" class="form-label">
              Email <span class="required">*</span>
            </label>
            <input
              id="email"
              v-model="formData.email"
              type="email"
              class="form-input"
              placeholder="Inserisci la tua email"
              required
            />
          </div>
        </div>
      </div>

      <!-- Sezione Richiesta -->
      <div class="form-section">
        <h2 class="section-title">Richiesta</h2>
        <div class="section-content">
          <div class="form-group">
            <label for="categoria" class="form-label">
              Categoria di servizio <span class="required">*</span>
            </label>
            <select
              id="categoria"
              v-model="formData.categoria"
              class="form-input"
              required
              @change="resetServizio"
            >
              <option value="" disabled>Seleziona una categoria</option>
              <option value="Ambiente">Ambiente</option>
              <option value="Autorizzazioni">Autorizzazioni</option>
            </select>
          </div>

          <div class="form-group">
            <label for="servizio" class="form-label">
              Servizio <span class="required">*</span>
            </label>
            <select
              id="servizio"
              v-model="formData.servizio"
              class="form-input"
              required
              :disabled="!formData.categoria"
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
            <label for="dettagli" class="form-label">
              Dettagli <span class="required">*</span>
            </label>
            <textarea
              id="dettagli"
              v-model="formData.dettagli"
              class="form-textarea"
              placeholder="Inserisci i dettagli della tua richiesta"
              maxlength="600"
              required
            ></textarea>
            <div class="character-count">
              {{ formData.dettagli.length }} / 600 caratteri
            </div>
          </div>
        </div>
      </div>

      <!-- Privacy -->
      <div class="privacy-section">
        <p class="privacy-text">
          Per i dettagli sul trattamento dei dati personali consulta
          l'informativa sulla privacy.
        </p>
        <div class="checkbox-group">
          <input
            id="privacy"
            v-model="formData.privacyAccepted"
            type="checkbox"
            class="form-checkbox"
            required
          />
          <label for="privacy" class="checkbox-label">
            Ho letto e compreso l'informativa sulla privacy
            <span class="required">*</span>
          </label>
        </div>
      </div>

      <!-- Pulsante Invia -->
      <div class="submit-section">
        <button type="submit" class="submit-button">Invia</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Dati del form
const formData = ref({
  nome: '',
  cognome: '',
  email: '',
  categoria: '',
  servizio: '',
  dettagli: '',
  privacyAccepted: false
});

// Mapping servizi per categoria
const servizi = {
  Ambiente: [
    'Istituzione colonia felina',
    'Autorizzazione paesaggistica semplificata'
  ],
  Autorizzazioni: [
    'Accesso agli atti',
    'Valutazione preventiva',
    'Permesso di costruire'
  ]
};

// Servizi disponibili in base alla categoria selezionata
const serviziDisponibili = computed(() => {
  return formData.value.categoria ? servizi[formData.value.categoria] : [];
});

// Reset del campo servizio quando cambia la categoria
const resetServizio = () => {
  formData.value.servizio = '';
};

// Gestione invio form
const handleSubmit = () => {
  console.log('Form inviato:', formData.value);
  alert('Richiesta di assistenza inviata con successo!');
  
  // Reset del form dopo l'invio
  formData.value = {
    nome: '',
    cognome: '',
    email: '',
    categoria: '',
    servizio: '',
    dettagli: '',
    privacyAccepted: false
  };
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: Arial, sans-serif;
}

.main-title {
  font-size: 32px;
  font-weight: bold;
  color: #333;
  margin-bottom: 30px;
  text-align: center;
}

.assistance-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-section {
  background-color: #f5f5f5;
  border: 1px solid #d0d0d0;
  border-radius: 8px;
  padding: 20px;
}

.section-title {
  font-size: 20px;
  font-weight: bold;
  color: #333;
  margin-bottom: 16px;
}

.section-content {
  background-color: #ffffff;
  border-radius: 6px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-label {
  font-size: 14px;
  font-weight: 600;
  color: #333;
}

.required {
  color: #d32f2f;
  font-weight: bold;
}

.form-input,
.form-textarea {
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-family: Arial, sans-serif;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-textarea:focus {
  outline: none;
  border-color: #8d6e63;
}

.form-input:disabled {
  background-color: #f0f0f0;
  cursor: not-allowed;
}

.form-textarea {
  min-height: 120px;
  resize: vertical;
}

.character-count {
  font-size: 12px;
  color: #666;
  text-align: right;
}

.privacy-section {
  margin-top: 8px;
}

.privacy-text {
  font-size: 14px;
  color: #555;
  margin-bottom: 12px;
  line-height: 1.5;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

.form-checkbox {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.checkbox-label {
  font-size: 14px;
  color: #333;
  cursor: pointer;
}

.submit-section {
  display: flex;
  justify-content: flex-end;
  margin-top: 8px;
}

.submit-button {
  background-color: #a08070;
  color: white;
  padding: 12px 32px;
  font-size: 16px;
  font-weight: 600;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #8d6e63;
}

.submit-button:active {
  background-color: #7a5b52;
}

@media (max-width: 768px) {
  .container {
    padding: 20px 16px;
  }

  .main-title {
    font-size: 24px;
  }

  .submit-section {
    justify-content: stretch;
  }

  .submit-button {
    width: 100%;
  }
}
</style>