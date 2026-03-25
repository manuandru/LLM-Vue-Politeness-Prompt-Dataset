<template>
  <div class="container">
    <h1 class="main-title">Richiesta assistenza</h1>

    <form @submit.prevent="handleSubmit" class="assistance-form">
      <!-- Sezione Richiedente -->
      <div class="form-section">
        <h2 class="section-title">Richiedente</h2>
        <div class="section-content">
          <div class="form-group">
            <label for="nome" class="form-label">Nome *</label>
            <input
              type="text"
              id="nome"
              v-model="form.nome"
              placeholder="Inserisci il tuo nome"
              class="form-input"
              :class="{ 'input-error': errors.nome }"
              @blur="validateField('nome')"
            />
            <span v-if="errors.nome" class="error-message">{{ errors.nome }}</span>
          </div>

          <div class="form-group">
            <label for="cognome" class="form-label">Cognome *</label>
            <input
              type="text"
              id="cognome"
              v-model="form.cognome"
              placeholder="Inserisci il tuo cognome"
              class="form-input"
              :class="{ 'input-error': errors.cognome }"
              @blur="validateField('cognome')"
            />
            <span v-if="errors.cognome" class="error-message">{{ errors.cognome }}</span>
          </div>

          <div class="form-group">
            <label for="email" class="form-label">Email *</label>
            <input
              type="email"
              id="email"
              v-model="form.email"
              placeholder="Inserisci la tua email"
              class="form-input"
              :class="{ 'input-error': errors.email }"
              @blur="validateField('email')"
            />
            <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
          </div>
        </div>
      </div>

      <!-- Sezione Richiesta -->
      <div class="form-section">
        <h2 class="section-title">Richiesta</h2>
        <div class="section-content">
          <div class="form-group">
            <label for="categoria" class="form-label">Categoria di servizio *</label>
            <select
              id="categoria"
              v-model="form.categoria"
              class="form-select"
              :class="{ 'input-error': errors.categoria }"
              @change="onCategoriaChange"
              @blur="validateField('categoria')"
            >
              <option value="" disabled>Seleziona una categoria</option>
              <option value="ambiente">Ambiente</option>
              <option value="autorizzazioni">Autorizzazioni</option>
            </select>
            <span v-if="errors.categoria" class="error-message">{{ errors.categoria }}</span>
          </div>

          <div class="form-group">
            <label for="servizio" class="form-label">Servizio *</label>
            <select
              id="servizio"
              v-model="form.servizio"
              class="form-select"
              :class="{ 'input-error': errors.servizio }"
              @blur="validateField('servizio')"
              :disabled="!form.categoria"
            >
              <option value="" disabled>Seleziona un servizio</option>
              <option
                v-for="servizio in servizi"
                :key="servizio"
                :value="servizio"
              >
                {{ servizio }}
              </option>
            </select>
            <span v-if="errors.servizio" class="error-message">{{ errors.servizio }}</span>
          </div>

          <div class="form-group">
            <label for="dettagli" class="form-label">Dettagli *</label>
            <textarea
              id="dettagli"
              v-model="form.dettagli"
              placeholder="Inserisci i dettagli della richiesta"
              class="form-textarea"
              :class="{ 'input-error': errors.dettagli }"
              maxlength="600"
              rows="5"
              @blur="validateField('dettagli')"
            ></textarea>
            <div class="char-counter">
              {{ form.dettagli.length }} / 600 caratteri
            </div>
            <span v-if="errors.dettagli" class="error-message">{{ errors.dettagli }}</span>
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
            type="checkbox"
            id="privacy"
            v-model="form.privacy"
            class="form-checkbox"
            @change="validateField('privacy')"
          />
          <label for="privacy" class="checkbox-label">
            Ho letto e compreso l'informativa sulla privacy *
          </label>
        </div>
        <span v-if="errors.privacy" class="error-message">{{ errors.privacy }}</span>
      </div>

      <!-- Pulsante Invia -->
      <div class="submit-section">
        <button type="submit" class="submit-button">Invia</button>
      </div>

      <!-- Messaggio di successo -->
      <div v-if="submitted" class="success-message">
        Richiesta inviata con successo!
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    return {
      form: {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacy: false
      },
      errors: {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacy: ''
      },
      serviziMap: {
        ambiente: [
          'Istituzione colonia felina',
          'Autorizzazione paesaggistica semplificata'
        ],
        autorizzazioni: [
          'Accesso agli atti',
          'Valutazione preventiva',
          'Permesso di costruire'
        ]
      },
      submitted: false
    };
  },
  computed: {
    servizi() {
      return this.form.categoria ? this.serviziMap[this.form.categoria] : [];
    }
  },
  methods: {
    onCategoriaChange() {
      // Reset del servizio quando cambia la categoria
      this.form.servizio = '';
      this.errors.servizio = '';
      this.validateField('categoria');
    },
    validateField(field) {
      this.errors[field] = '';

      switch (field) {
        case 'nome':
          if (!this.form.nome.trim()) {
            this.errors.nome = 'Il nome è obbligatorio';
          }
          break;
        case 'cognome':
          if (!this.form.cognome.trim()) {
            this.errors.cognome = 'Il cognome è obbligatorio';
          }
          break;
        case 'email':
          if (!this.form.email.trim()) {
            this.errors.email = 'L\'email è obbligatoria';
          } else if (!this.isValidEmail(this.form.email)) {
            this.errors.email = 'Inserisci un\'email valida';
          }
          break;
        case 'categoria':
          if (!this.form.categoria) {
            this.errors.categoria = 'La categoria è obbligatoria';
          }
          break;
        case 'servizio':
          if (!this.form.servizio) {
            this.errors.servizio = 'Il servizio è obbligatorio';
          }
          break;
        case 'dettagli':
          if (!this.form.dettagli.trim()) {
            this.errors.dettagli = 'I dettagli sono obbligatori';
          }
          break;
        case 'privacy':
          if (!this.form.privacy) {
            this.errors.privacy = 'Devi accettare l\'informativa sulla privacy';
          }
          break;
      }
    },
    isValidEmail(email) {
      const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return regex.test(email);
    },
    validateForm() {
      let isValid = true;

      // Valida tutti i campi
      Object.keys(this.form).forEach(field => {
        this.validateField(field);
        if (this.errors[field]) {
          isValid = false;
        }
      });

      return isValid;
    },
    handleSubmit() {
      this.submitted = false;

      if (this.validateForm()) {
        // Simula l'invio del form
        console.log('Form inviato:', this.form);
        this.submitted = true;

        // Reset del form dopo 3 secondi
        setTimeout(() => {
          this.resetForm();
        }, 3000);
      }
    },
    resetForm() {
      this.form = {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacy: false
      };
      this.errors = {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacy: ''
      };
      this.submitted = false;
    }
  }
};
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.main-title {
  font-size: 32px;
  font-weight: 600;
  color: #333;
  margin-bottom: 30px;
  text-align: center;
}

.assistance-form {
  width: 100%;
}

.form-section {
  background-color: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin-bottom: 24px;
  padding: 20px;
}

.section-title {
  font-size: 20px;
  font-weight: 600;
  color: #333;
  margin: 0 0 16px 0;
}

.section-content {
  background-color: #ffffff;
  border-radius: 6px;
  padding: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group:last-child {
  margin-bottom: 0;
}

.form-label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  color: #333;
  margin-bottom: 8px;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  transition: border-color 0.2s;
  font-family: inherit;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #8b7355;
}

.form-select:disabled {
  background-color: #f5f5f5;
  cursor: not-allowed;
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
}

.char-counter {
  font-size: 12px;
  color: #666;
  text-align: right;
  margin-top: 4px;
}

.input-error {
  border-color: #d32f2f;
}

.error-message {
  display: block;
  font-size: 12px;
  color: #d32f2f;
  margin-top: 4px;
}

.privacy-section {
  margin-bottom: 24px;
}

.privacy-text {
  font-size: 14px;
  color: #666;
  margin-bottom: 12px;
  line-height: 1.5;
}

.checkbox-group {
  display: flex;
  align-items: flex-start;
}

.form-checkbox {
  margin-right: 8px;
  margin-top: 2px;
  cursor: pointer;
  width: 16px;
  height: 16px;
}

.checkbox-label {
  font-size: 14px;
  color: #333;
  cursor: pointer;
  line-height: 1.5;
}

.submit-section {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 16px;
}

.submit-button {
  padding: 12px 32px;
  font-size: 16px;
  font-weight: 500;
  color: #ffffff;
  background-color: #a88968;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #8b7355;
}

.submit-button:active {
  background-color: #6d5a42;
}

.success-message {
  background-color: #4caf50;
  color: white;
  padding: 16px;
  border-radius: 4px;
  text-align: center;
  font-weight: 500;
  animation: slideIn 0.3s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 600px) {
  .container {
    padding: 20px 16px;
  }

  .main-title {
    font-size: 24px;
  }

  .form-section {
    padding: 16px;
  }

  .section-content {
    padding: 16px;
  }
}
</style>