<template>
  <div class="page-container">
    <div class="form-card">
      <h1 class="main-title">Richiesta assistenza</h1>

      <form @submit.prevent="handleSubmit">
        
        <!-- SEZIONE: RICHIEDENTE -->
        <div class="section-container">
          <div class="section-header">
            <h2>Richiedente *</h2>
          </div>
          <div class="section-body">
            <div class="form-group">
              <label for="nome">Nome *</label>
              <input 
                type="text" 
                id="nome" 
                v-model="formData.nome" 
                placeholder="Inserisci il tuo nome" 
                required
              >
            </div>

            <div class="form-group">
              <label for="cognome">Cognome *</label>
              <input 
                type="text" 
                id="cognome" 
                v-model="formData.cognome" 
                placeholder="Inserisci il tuo cognome" 
                required
              >
            </div>

            <div class="form-group">
              <label for="email">Email *</label>
              <input 
                type="email" 
                id="email" 
                v-model="formData.email" 
                placeholder="Inserisci la tua email" 
                required
              >
            </div>
          </div>
        </div>

        <!-- SEZIONE: RICHIESTA -->
        <div class="section-container">
          <div class="section-header">
            <h2>Richiesta *</h2>
          </div>
          <div class="section-body">
            <!-- Categoria di servizio -->
            <div class="form-group">
              <label for="categoria">Categoria di servizio *</label>
              <select 
                id="categoria" 
                v-model="formData.categoria" 
                @change="handleCategoryChange"
                required
              >
                <option value="" disabled>Seleziona una categoria</option>
                <option v-for="cat in categorie" :key="cat" :value="cat">
                  {{ cat }}
                </option>
              </select>
            </div>

            <!-- Servizio (Condizionato dalla Categoria) -->
            <div class="form-group">
              <label for="servizio">Servizio *</label>
              <select 
                id="servizio" 
                v-model="formData.servizio" 
                :disabled="!formData.categoria"
                required
              >
                <option value="" disabled>
                  {{ formData.categoria ? 'Seleziona un servizio' : 'Seleziona prima una categoria' }}
                </option>
                <option v-for="serv in serviziDisponibili" :key="serv" :value="serv">
                  {{ serv }}
                </option>
              </select>
            </div>

            <!-- Dettagli -->
            <div class="form-group">
              <label for="dettagli">Dettagli *</label>
              <textarea 
                id="dettagli" 
                v-model="formData.dettagli" 
                maxlength="600" 
                placeholder="Inserisci i dettagli della tua richiesta"
                required
              ></textarea>
              <div class="char-counter">
                Caratteri: {{ formData.dettagli.length }} / 600
              </div>
            </div>
          </div>
        </div>

        <!-- PRIVACY -->
        <div class="privacy-section">
          <p>Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.</p>
          <div class="checkbox-group">
            <input 
              type="checkbox" 
              id="privacy" 
              v-model="formData.privacyAccepted" 
              required
            >
            <label for="privacy">Ho letto e compreso l'informativa sulla privacy *</label>
          </div>
        </div>

        <!-- PULSANTE INVIO -->
        <div class="button-container">
          <button type="submit" class="btn-submit">Invia</button>
        </div>

      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AssistanceForm',
  data() {
    return {
      // Dati del modulo
      formData: {
        nome: '',
        cognome: '',
        email: '',
        categoria: '',
        servizio: '',
        dettagli: '',
        privacyAccepted: false
      },
      // Opzioni per le categorie
      categorie: ['Ambiente', 'Autorizzazioni'],
      // Mappatura servizi
      mappaServizi: {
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
    // Ritorna i servizi in base alla categoria selezionata
    serviziDisponibili() {
      if (!this.formData.categoria) return [];
      return this.mappaServizi[this.formData.categoria] || [];
    }
  },
  methods: {
    // Reset del servizio se cambia la categoria
    handleCategoryChange() {
      this.formData.servizio = '';
    },
    // Gestione invio form
    handleSubmit() {
      if (this.formData.privacyAccepted) {
        console.log('Dati inviati:', JSON.parse(JSON.stringify(this.formData)));
        alert('Richiesta inviata con successo!');
        // Qui potresti resettare il form o inviare i dati a un'API
      } else {
        alert('È necessario accettare l\'informativa sulla privacy.');
      }
    }
  }
};
</script>

<style scoped>
/* Reset e Container di base */
.page-container {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f9f9f9;
  padding: 2rem;
  display: flex;
  justify-content: center;
}

.form-card {
  background: white;
  width: 100%;
  max-width: 800px;
  padding: 20px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  border-radius: 8px;
}

.main-title {
  color: #333;
  margin-bottom: 1.5rem;
  text-align: left;
}

/* Stile Sezioni */
.section-container {
  border: 1px solid #ccc;
  border-radius: 4px;
  margin-bottom: 2rem;
  overflow: hidden;
}

.section-header {
  background-color: #f0f0f0; /* Sfondo grigio */
  padding: 10px 20px;
  border-bottom: 1px solid #ccc;
}

.section-header h2 {
  margin: 0;
  font-size: 1.2rem;
  color: #444;
}

.section-body {
  background-color: #ffffff; /* Sfondo bianco */
  padding: 20px;
}

/* Form Groups */
.form-group {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-weight: bold;
  margin-bottom: 5px;
  font-size: 0.9rem;
}

.form-group input, 
.form-group select, 
.form-group textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.form-group textarea {
  min-height: 120px;
  resize: vertical;
}

.char-counter {
  text-align: right;
  font-size: 0.8rem;
  color: #666;
  margin-top: 5px;
}

/* Privacy */
.privacy-section {
  margin: 20px 0;
  font-size: 0.95rem;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
}

/* Pulsante */
.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.btn-submit {
  background-color: #bc8f8f; /* Marrone chiaro (Rosy Brown) */
  color: white;
  border: none;
  padding: 12px 30px;
  font-size: 1rem;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-submit:hover {
  background-color: #a67b7b;
}

/* Messaggi di errore o asterischi */
label[for]::after {
  color: red;
}
</style>