<template>
  <div class="container">
    <h1 class="title">Richiesta assistenza</h1>

    <div class="form">
      <!-- Sezione Richiedente -->
      <div class="section">
        <h2 class="section-title">Richiedente</h2>
        
        <div class="section-content">
          <!-- Nome -->
          <div class="field">
            <label class="label">
              Nome <span class="required">*</span>
            </label>
            <input
              type="text"
              v-model="formData.nome"
              placeholder="Inserisci il tuo nome"
              class="input"
              :class="{ 'input-error': errors.nome }"
            />
            <span v-if="errors.nome" class="error-message">{{ errors.nome }}</span>
          </div>

          <!-- Cognome -->
          <div class="field">
            <label class="label">
              Cognome <span class="required">*</span>
            </label>
            <input
              type="text"
              v-model="formData.cognome"
              placeholder="Inserisci il tuo cognome"
              class="input"
              :class="{ 'input-error': errors.cognome }"
            />
            <span v-if="errors.cognome" class="error-message">{{ errors.cognome }}</span>
          </div>

          <!-- Email -->
          <div class="field">
            <label class="label">
              Email <span class="required">*</span>
            </label>
            <input
              type="email"
              v-model="formData.email"
              placeholder="Inserisci la tua email"
              class="input"
              :class="{ 'input-error': errors.email }"
            />
            <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
          </div>
        </div>
      </div>

      <!-- Sezione Richiesta -->
      <div class="section">
        <h2 class="section-title">Richiesta</h2>
        
        <div class="section-content">
          <!-- Categoria di servizio -->
          <div class="field">
            <label class="label">
              Categoria di servizio <span class="required">*</span>
            </label>
            <select
              v-model="formData.categoria"
              @change="resetServizio"
              class="input"
              :class="{ 'input-error': errors.categoria }"
            >
              <option value="">Seleziona una categoria</option>
              <option value="Ambiente">Ambiente</option>
              <option value="Autorizzazioni">Autorizzazioni</option>
            </select>
            <span v-if="errors.categoria" class="error-message">{{ errors.categoria }}</span>
          </div>

          <!-- Servizio -->
          <div class="field">
            <label class="label">
              Servizio <span class="required">*</span>
            </label>
            <select
              v-model="formData.servizio"
              :disabled="!formData.categoria"
              class="input"
              :class="{ 'input-error': errors.servizio, 'input-disabled': !formData.categoria }"
            >
              <option value="">Seleziona un servizio</option>
              <option 
                v-for="service in availableServices" 
                :key="service" 
                :value="service"
              >
                {{ service }}
              </option>
            </select>
            <span v-if="errors.servizio" class="error-message">{{ errors.servizio }}</span>
          </div>

          <!-- Dettagli -->
          <div class="field">
            <label class="label">
              Dettagli <span class="required">*</span>
            </label>
            <textarea
              v-model="formData.dettagli"
              placeholder="Inserisci i dettagli della tua richiesta"
              rows="5"
              maxlength="600"
              class="input textarea"
              :class="{ 'input-error': errors.dettagli }"
            ></textarea>
            <div class="field-footer">
              <span v-if="errors.dettagli" class="error-message">{{ errors.dettagli }}</span>
              <span 
                class="char-counter" 
                :class="{ 'char-counter-warning': remainingChars < 50 }"
              >
                {{ remainingChars }} / 600 caratteri rimanenti
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Privacy -->
      <div class="privacy-section">
        <p class="privacy-text">
          Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.
        </p>
        
        <div class="checkbox-container">
          <input
            type="checkbox"
            id="privacy"
            v-model="formData.privacy"
            class="checkbox"
          />
          <label for="privacy" class="checkbox-label">
            Ho letto e compreso l'informativa sulla privacy <span class="required">*</span>
          </label>
        </div>
        <span v-if="errors.privacy" class="error-message error-privacy">{{ errors.privacy }}</span>
      </div>

      <!-- Pulsante Invia -->
      <div class="submit-container">
        <button @click="handleSubmit" class="submit-button">
          Invia
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue';

// Dati del form
const formData = ref({
  nome: '',
  cognome: '',
  email: '',
  categoria: '',
  servizio: '',
  dettagli: '',
  privacy: false
});

// Errori di validazione
const errors = ref({});

// Mappa dei servizi per categoria
const servicesMap = {
  'Ambiente': [
    'Istituzione colonia felina',
    'Autorizzazione paesaggistica semplificata'
  ],
  'Autorizzazioni': [
    'Accesso agli atti',
    'Valutazione preventiva',
    'Permesso di costruire'
  ]
};

// Servizi disponibili in base alla categoria selezionata
const availableServices = computed(() => {
  return formData.value.categoria ? servicesMap[formData.value.categoria] : [];
});

// Caratteri rimanenti per il campo dettagli
const remainingChars = computed(() => {
  return 600 - formData.value.dettagli.length;
});

// Reset del campo servizio quando cambia la categoria
const resetServizio = () => {
  formData.value.servizio = '';
};

// Watch per pulire gli errori quando l'utente modifica i campi
watch(() => formData.value, () => {
  errors.value = {};
}, { deep: true });

// Validazione del form
const validateForm = () => {
  const newErrors = {};
  
  if (!formData.value.nome.trim()) {
    newErrors.nome = 'Campo obbligatorio';
  }
  
  if (!formData.value.cognome.trim()) {
    newErrors.cognome = 'Campo obbligatorio';
  }
  
  if (!formData.value.email.trim()) {
    newErrors.email = 'Campo obbligatorio';
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.value.email)) {
    newErrors.email = 'Email non valida';
  }
  
  if (!formData.value.categoria) {
    newErrors.categoria = 'Campo obbligatorio';
  }
  
  if (!formData.value.servizio) {
    newErrors.servizio = 'Campo obbligatorio';
  }
  
  if (!formData.value.dettagli.trim()) {
    newErrors.dettagli = 'Campo obbligatorio';
  }
  
  if (!formData.value.privacy) {
    newErrors.privacy = 'Devi accettare l\'informativa sulla privacy';
  }
  
  errors.value = newErrors;
  return Object.keys(newErrors).length === 0;
};

// Gestione dell'invio del form
const handleSubmit = () => {
  if (validateForm()) {
    alert('Richiesta inviata con successo!');
    console.log('Form data:', formData.value);
    
    // Reset del form dopo l'invio (opzionale)
    // resetForm();
  }
};

// Funzione per resettare il form (opzionale)
const resetForm = () => {
  formData.value = {
    nome: '',
    cognome: '',
    email: '',
    categoria: '',
    servizio: '',
    dettagli: '',
    privacy: false
  };
  errors.value = {};
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.form {
  max-width: 800px;
  margin: 0 auto;
}

.title {
  font-size: 32px;
  font-weight: 600;
  color: #333;
  margin-bottom: 32px;
  text-align: center;
}

/* Sezione */
.section {
  background-color: #e8e8e8;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 24px;
  margin-bottom: 24px;
}

.section-title {
  font-size: 20px;
  font-weight: 600;
  color: #333;
  margin-bottom: 16px;
  margin-top: 0;
}

.section-content {
  background-color: white;
  padding: 24px;
  border-radius: 6px;
}

/* Campo */
.field {
  margin-bottom: 20px;
}

.field:last-child {
  margin-bottom: 0;
}

.label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  color: #333;
  margin-bottom: 6px;
}

.required {
  color: #d32f2f;
}

/* Input */
.input {
  width: 100%;
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #ddd;
  border-radius: 4px;
  outline: none;
  transition: border-color 0.2s;
  font-family: inherit;
}

.input:focus {
  border-color: #a67c52;
}

.input-error {
  border-color: #d32f2f;
}

.input-disabled {
  background-color: #f5f5f5;
  cursor: not-allowed;
}

.textarea {
  resize: vertical;
  min-height: 100px;
}

select.input {
  background-color: white;
  cursor: pointer;
}

select.input:disabled {
  cursor: not-allowed;
}

/* Messaggi di errore */
.error-message {
  display: block;
  color: #d32f2f;
  font-size: 12px;
  margin-top: 4px;
}

/* Footer del campo */
.field-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 4px;
}

.char-counter {
  font-size: 12px;
  color: #666;
  margin-left: auto;
}

.char-counter-warning {
  color: #d32f2f;
}

/* Privacy */
.privacy-section {
  margin-bottom: 24px;
}

.privacy-text {
  font-size: 14px;
  color: #666;
  margin-bottom: 12px;
  line-height: 1.5;
}

.checkbox-container {
  display: flex;
  align-items: flex-start;
}

.checkbox {
  margin-top: 3px;
  margin-right: 8px;
  cursor: pointer;
  width: 16px;
  height: 16px;
}

.checkbox-label {
  font-size: 14px;
  color: #333;
  cursor: pointer;
  user-select: none;
}

.error-privacy {
  margin-left: 24px;
}

/* Pulsante di invio */
.submit-container {
  display: flex;
  justify-content: flex-end;
}

.submit-button {
  background-color: #a67c52;
  color: white;
  padding: 12px 32px;
  font-size: 16px;
  font-weight: 500;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #8d6843;
}

.submit-button:active {
  background-color: #765637;
}
</style>