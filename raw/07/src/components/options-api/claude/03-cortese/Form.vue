<template>
  <div class="app-container">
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
              v-model="form.nome"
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
              v-model="form.cognome"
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
              v-model="form.email"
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
              v-model="form.categoria"
              class="form-select"
              @change="onCategoriaChange"
              required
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
              v-model="form.servizio"
              class="form-select"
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
            <label for="dettagli" class="form-label">
              Dettagli <span class="required">*</span>
            </label>
            <textarea
              id="dettagli"
              v-model="form.dettagli"
              class="form-textarea"
              placeholder="Inserisci i dettagli della tua richiesta"
              maxlength="600"
              rows="5"
              required
            ></textarea>
            <div class="char-counter">
              {{ form.dettagli.length }}/600 caratteri
            </div>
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
            class="form-checkbox"
            required
          />
          <label for="privacy" class="checkbox-label">
            Ho letto e compreso l'informativa sulla privacy <span class="required">*</span>
          </label>
        </div>
      </div>

      <!-- Pulsante Invia -->
      <div class="form-actions">
        <button type="submit" class="submit-button">
          Invia
        </button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'AssistanceForm',
  data() {
    return {
      form: {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacyAccettata: false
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
    };
  },
  computed: {
    serviziDisponibili() {
      return this.form.categoria ? this.servizi[this.form.categoria] : [];
    }
  },
  methods: {
    onCategoriaChange() {
      // Reset del servizio quando cambia la categoria
      this.form.servizio = '';
    },
    handleSubmit() {
      // Validazione form (già gestita da HTML5 con required)
      console.log('Form inviato:', this.form);
      alert('Richiesta di assistenza inviata con successo!');
      
      // Reset del form dopo l'invio
      this.resetForm();
    },
    resetForm() {
      this.form = {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacyAccettata: false
      };
    }
  }
};
</script>

<style scoped>
.app-container {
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
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-section {
  background-color: #f5f5f5;
  border: 1px solid #d0d0d0;
  border-radius: 8px;
  overflow: hidden;
}

.section-title {
  font-size: 20px;
  font-weight: 600;
  color: #333;
  padding: 16px 20px;
  margin: 0;
  background-color: #f5f5f5;
}

.section-content {
  background-color: white;
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-label {
  font-size: 14px;
  font-weight: 500;
  color: #333;
}

.required {
  color: #d32f2f;
}

.form-input,
.form-select,
.form-textarea {
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-family: inherit;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #8b7355;
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: #999;
}

.form-select:disabled {
  background-color: #f5f5f5;
  cursor: not-allowed;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.char-counter {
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
  align-items: flex-start;
  gap: 10px;
}

.form-checkbox {
  margin-top: 3px;
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.checkbox-label {
  font-size: 14px;
  color: #333;
  cursor: pointer;
  user-select: none;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 8px;
}

.submit-button {
  padding: 12px 32px;
  font-size: 16px;
  font-weight: 500;
  color: white;
  background-color: #a68a6a;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #8b7355;
}

.submit-button:active {
  background-color: #735d45;
}

/* Responsive */
@media (max-width: 600px) {
  .app-container {
    padding: 20px 16px;
  }

  .main-title {
    font-size: 24px;
  }

  .section-title {
    font-size: 18px;
  }

  .section-content {
    padding: 16px;
  }
}
</style>