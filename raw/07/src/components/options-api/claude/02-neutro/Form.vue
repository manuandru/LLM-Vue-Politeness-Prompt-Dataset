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
              type="text"
              id="nome"
              v-model="form.nome"
              placeholder="Inserisci il tuo nome"
              :class="{ 'error': errors.nome }"
            />
            <span v-if="errors.nome" class="error-message">{{ errors.nome }}</span>
          </div>

          <div class="form-group">
            <label for="cognome">Cognome *</label>
            <input
              type="text"
              id="cognome"
              v-model="form.cognome"
              placeholder="Inserisci il tuo cognome"
              :class="{ 'error': errors.cognome }"
            />
            <span v-if="errors.cognome" class="error-message">{{ errors.cognome }}</span>
          </div>

          <div class="form-group">
            <label for="email">Email *</label>
            <input
              type="email"
              id="email"
              v-model="form.email"
              placeholder="Inserisci la tua email"
              :class="{ 'error': errors.email }"
            />
            <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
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
              :class="{ 'error': errors.categoria }"
            >
              <option value="">Seleziona una categoria</option>
              <option value="ambiente">Ambiente</option>
              <option value="autorizzazioni">Autorizzazioni</option>
            </select>
            <span v-if="errors.categoria" class="error-message">{{ errors.categoria }}</span>
          </div>

          <div class="form-group">
            <label for="servizio">Servizio *</label>
            <select
              id="servizio"
              v-model="form.servizio"
              :disabled="!form.categoria"
              :class="{ 'error': errors.servizio }"
            >
              <option value="">Seleziona un servizio</option>
              <option
                v-for="servizio in serviziDisponibili"
                :key="servizio.value"
                :value="servizio.value"
              >
                {{ servizio.label }}
              </option>
            </select>
            <span v-if="errors.servizio" class="error-message">{{ errors.servizio }}</span>
          </div>

          <div class="form-group">
            <label for="dettagli">Dettagli *</label>
            <textarea
              id="dettagli"
              v-model="form.dettagli"
              placeholder="Inserisci i dettagli della richiesta"
              maxlength="600"
              rows="6"
              :class="{ 'error': errors.dettagli }"
            ></textarea>
            <div class="character-count">{{ form.dettagli.length }}/600 caratteri</div>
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
            :class="{ 'error': errors.privacy }"
          />
          <label for="privacy">Ho letto e compreso l'informativa sulla privacy *</label>
        </div>
        <span v-if="errors.privacy" class="error-message">{{ errors.privacy }}</span>
      </div>

      <!-- Pulsante Invia -->
      <div class="button-container">
        <button type="submit" class="submit-button">Invia</button>
      </div>
    </form>

    <!-- Messaggio di successo -->
    <div v-if="successMessage" class="success-message">
      {{ successMessage }}
    </div>
  </div>
</template>

<script>
export default {
  name: 'FormAssistenza',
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
      errors: {},
      successMessage: '',
      servizi: {
        ambiente: [
          { value: 'colonia_felina', label: 'Istituzione colonia felina' },
          { value: 'paesaggistica', label: 'Autorizzazione paesaggistica semplificata' }
        ],
        autorizzazioni: [
          { value: 'accesso_atti', label: 'Accesso agli atti' },
          { value: 'valutazione', label: 'Valutazione preventiva' },
          { value: 'permesso_costruire', label: 'Permesso di costruire' }
        ]
      }
    };
  },
  computed: {
    serviziDisponibili() {
      if (!this.form.categoria) {
        return [];
      }
      return this.servizi[this.form.categoria] || [];
    }
  },
  methods: {
    resetServizio() {
      this.form.servizio = '';
    },
    validateForm() {
      this.errors = {};
      let isValid = true;

      if (!this.form.nome.trim()) {
        this.errors.nome = 'Il nome è obbligatorio';
        isValid = false;
      }

      if (!this.form.cognome.trim()) {
        this.errors.cognome = 'Il cognome è obbligatorio';
        isValid = false;
      }

      if (!this.form.email.trim()) {
        this.errors.email = 'L\'email è obbligatoria';
        isValid = false;
      } else if (!this.isValidEmail(this.form.email)) {
        this.errors.email = 'Inserisci un\'email valida';
        isValid = false;
      }

      if (!this.form.categoria) {
        this.errors.categoria = 'La categoria di servizio è obbligatoria';
        isValid = false;
      }

      if (!this.form.servizio) {
        this.errors.servizio = 'Il servizio è obbligatorio';
        isValid = false;
      }

      if (!this.form.dettagli.trim()) {
        this.errors.dettagli = 'I dettagli sono obbligatori';
        isValid = false;
      }

      if (!this.form.privacy) {
        this.errors.privacy = 'Devi accettare l\'informativa sulla privacy';
        isValid = false;
      }

      return isValid;
    },
    isValidEmail(email) {
      const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return re.test(email);
    },
    handleSubmit() {
      if (this.validateForm()) {
        console.log('Form inviato:', this.form);
        this.successMessage = 'Richiesta inviata con successo!';
        this.resetForm();
        
        setTimeout(() => {
          this.successMessage = '';
        }, 5000);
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
      this.errors = {};
    }
  }
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: Arial, sans-serif;
  color: #333;
}

.title {
  font-size: 28px;
  font-weight: bold;
  margin-bottom: 30px;
  color: #2c3e50;
}

.section {
  background-color: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 25px;
}

.section-title {
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 15px;
  color: #2c3e50;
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
  font-weight: bold;
  margin-bottom: 8px;
  color: #555;
  font-size: 14px;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: Arial, sans-serif;
  box-sizing: border-box;
  transition: border-color 0.3s;
}

input[type="text"]:focus,
input[type="email"]:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #8b7355;
}

select:disabled {
  background-color: #f5f5f5;
  cursor: not-allowed;
}

textarea {
  resize: vertical;
}

.character-count {
  text-align: right;
  font-size: 12px;
  color: #888;
  margin-top: 5px;
}

.error {
  border-color: #e74c3c !important;
}

.error-message {
  display: block;
  color: #e74c3c;
  font-size: 12px;
  margin-top: 5px;
}

.privacy-section {
  margin: 30px 0;
}

.privacy-text {
  font-size: 14px;
  color: #555;
  margin-bottom: 15px;
  line-height: 1.5;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

.checkbox-group input[type="checkbox"] {
  width: auto;
  cursor: pointer;
}

.checkbox-group label {
  margin: 0;
  font-weight: normal;
  cursor: pointer;
}

.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

.submit-button {
  background-color: #a89080;
  color: white;
  border: none;
  padding: 12px 40px;
  font-size: 16px;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-button:hover {
  background-color: #8b7355;
}

.success-message {
  background-color: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
  border-radius: 4px;
  padding: 15px;
  margin-top: 20px;
  text-align: center;
  font-weight: bold;
}
</style>