<template>
  <div class="page-container">
    <div class="form-card">
      <h1 class="main-title">Richiesta assistenza</h1>

      <form @submit.prevent="handleSubmit">
        
        <!-- SEZIONE 1: RICHIEDENTE -->
        <section class="form-section">
          <h2 class="section-title">Richiedente</h2>
          <div class="fields-box">
            <div class="field-group">
              <label for="nome">Nome *</label>
              <input 
                type="text" 
                id="nome" 
                v-model="formData.nome" 
                placeholder="Inserisci il tuo nome" 
                required
              />
            </div>

            <div class="field-group">
              <label for="cognome">Cognome *</label>
              <input 
                type="text" 
                id="cognome" 
                v-model="formData.cognome" 
                placeholder="Inserisci il tuo cognome" 
                required
              />
            </div>

            <div class="field-group">
              <label for="email">Email *</label>
              <input 
                type="email" 
                id="email" 
                v-model="formData.email" 
                placeholder="Inserisci la tua email" 
                required
              />
            </div>
          </div>
        </section>

        <!-- SEZIONE 2: RICHIESTA -->
        <section class="form-section">
          <h2 class="section-title">Richiesta</h2>
          <div class="fields-box">
            
            <!-- Categoria di servizio -->
            <div class="field-group">
              <label for="categoria">Categoria di servizio *</label>
              <select 
                id="categoria" 
                v-model="formData.categoria" 
                @change="handleCategoryChange"
                required
              >
                <option value="" disabled>Seleziona una categoria</option>
                <option value="Ambiente">Ambiente</option>
                <option value="Autorizzazioni">Autorizzazioni</option>
              </select>
            </div>

            <!-- Servizio (Condizionale) -->
            <div class="field-group">
              <label for="servizio">Servizio *</label>
              <select 
                id="servizio" 
                v-model="formData.servizio" 
                :disabled="!formData.categoria"
                required
              >
                <option value="" disabled>Seleziona un servizio</option>
                <option 
                  v-for="opzione in opzioniServizio" 
                  :key="opzione" 
                  :value="opzione"
                >
                  {{ opzione }}
                </option>
              </select>
            </div>

            <!-- Dettagli -->
            <div class="field-group">
              <label for="dettagli">Dettagli *</label>
              <textarea 
                id="dettagli" 
                v-model="formData.dettagli" 
                placeholder="Inserisci i dettagli della tua richiesta" 
                maxlength="600"
                required
              ></textarea>
              <div class="char-counter">
                {{ formData.dettagli.length }} / 600 caratteri
              </div>
            </div>

          </div>
        </section>

        <!-- PRIVACY -->
        <div class="privacy-container">
          <p class="privacy-text">
            Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.
          </p>
          <div class="checkbox-group">
            <input 
              type="checkbox" 
              id="privacy" 
              v-model="formData.privacyAccepted" 
              required
            />
            <label for="privacy">Ho letto e compreso l'informativa sulla privacy *</label>
          </div>
        </div>

        <!-- AZIONI -->
        <div class="form-actions">
          <button type="submit" class="btn-submit">Invia</button>
        </div>

      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FormAssistant',
  data() {
    return {
      formData: {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacyAccepted: false
      },
      // Mappatura dei servizi in base alla categoria
      serviziPerCategoria: {
        'Ambiente': [
          'Istituzione colonia felina', 
          'Autorizzazione paesaggistica semplificata'
        ],
        'Autorizzazioni': [
          'Accesso agli atti', 
          'Valutazione preventiva', 
          'Permesso di costruire'
        ]
      }
    };
  },
  computed: {
    // Ritorna la lista dei servizi corretta in base alla categoria scelta
    opzioniServizio() {
      if (!this.formData.categoria) return [];
      return this.serviziPerCategoria[this.formData.categoria];
    }
  },
  methods: {
    handleCategoryChange() {
      // Resetta il campo servizio quando cambia la categoria
      this.formData.servizio = '';
    },
    handleSubmit() {
      // Logica di invio form
      console.log('Dati inviati:', this.formData);
      alert('Richiesta inviata con successo!');
      
      // Reset opzionale del form dopo l'invio
      this.resetForm();
    },
    resetForm() {
      this.formData = {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacyAccepted: false
      };
    }
  }
};
</script>

<style scoped>
/* Layout generale */
.page-container {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f4f4f4;
  padding: 40px 20px;
  display: flex;
  justify-content: center;
}

.form-card {
  background: #ffffff;
  width: 100%;
  max-width: 800px;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.main-title {
  color: #333;
  text-align: center;
  margin-bottom: 30px;
}

/* Stile delle sezioni (Box grigi) */
.form-section {
  background-color: #f9f9f9;
  border: 1px solid #e0e0e0;
  padding: 20px;
  border-radius: 6px;
  margin-bottom: 25px;
}

.section-title {
  font-size: 1.2rem;
  margin-top: 0;
  margin-bottom: 15px;
  color: #555;
}

/* Stile dei contenitori campi (Box bianchi) */
.fields-box {
  background-color: #ffffff;
  border: 1px solid #dcdcdc;
  padding: 20px;
  border-radius: 4px;
}

/* Campi di input */
.field-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.field-group label {
  font-weight: 600;
  margin-bottom: 5px;
  font-size: 0.9rem;
}

input[type="text"],
input[type="email"],
select,
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  width: 100%;
  box-sizing: border-box;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

.char-counter {
  text-align: right;
  font-size: 0.8rem;
  color: #777;
  margin-top: 5px;
}

/* Privacy */
.privacy-container {
  margin: 20px 0;
}

.privacy-text {
  font-size: 0.85rem;
  color: #666;
  margin-bottom: 10px;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 0.9rem;
}

/* Pulsante Invia */
.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.btn-submit {
  background-color: #bc9e82; /* Marrone chiaro */
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
  transition: background-color 0.3s;
}

.btn-submit:hover {
  background-color: #a68b72;
}

.btn-submit:active {
  transform: translateY(1px);
}
</style>