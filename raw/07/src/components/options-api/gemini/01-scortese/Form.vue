<template>
  <div class="form-container">
    <h1>Richiesta assistenza</h1>

    <form @submit.prevent="handleSubmit">
      
      <!-- SEZIONE 1: RICHIEDENTE -->
      <div class="section-box">
        <h2>Richiedente</h2>
        <div class="fields-box">
          <div class="form-group">
            <label for="nome">Nome *</label>
            <input 
              type="text" 
              id="nome" 
              v-model="formData.nome" 
              placeholder="Inserisci il tuo nome" 
              required
            />
          </div>

          <div class="form-group">
            <label for="cognome">Cognome *</label>
            <input 
              type="text" 
              id="cognome" 
              v-model="formData.cognome" 
              placeholder="Inserisci il tuo cognome" 
              required
            />
          </div>

          <div class="form-group">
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
      </div>

      <!-- SEZIONE 2: RICHIESTA -->
      <div class="section-box">
        <h2>Richiesta</h2>
        <div class="fields-box">
          <div class="form-group">
            <label for="categoria">Categoria di servizio *</label>
            <select id="categoria" v-model="formData.categoria" @change="resetServizio" required>
              <option value="" disabled>Seleziona una categoria</option>
              <option value="Ambiente">Ambiente</option>
              <option value="Autorizzazioni">Autorizzazioni</option>
            </select>
          </div>

          <div class="form-group">
            <label for="servizio">Servizio *</label>
            <select id="servizio" v-model="formData.servizio" :disabled="!formData.categoria" required>
              <option value="" disabled>Seleziona un servizio</option>
              <option v-for="opt in opzioniServizio" :key="opt" :value="opt">
                {{ opt }}
              </option>
            </select>
          </div>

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

      <!-- PRIVACY E INVIO -->
      <div class="privacy-section">
        <p>Per i dettagli sul trattamento dei dati personali consulta l'informativa sulla privacy.</p>
        <div class="checkbox-group">
          <input type="checkbox" id="privacy" v-model="formData.privacyAccepted" required />
          <label for="privacy">Ho letto e compreso l'informativa sulla privacy *</label>
        </div>
      </div>

      <div class="button-container">
        <button type="submit" class="btn-submit">Invia</button>
      </div>

    </form>
  </div>
</template>

<script>
export default {
  name: 'AssistanceForm',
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
      // Mappa delle opzioni per la logica condizionale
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
    // Ritorna l'array di servizi in base alla categoria selezionata
    opzioniServizio() {
      return this.formData.categoria ? this.mappaServizi[this.formData.categoria] : [];
    }
  },
  methods: {
    resetServizio() {
      // Resetta il campo servizio se la categoria cambia
      this.formData.servizio = '';
    },
    handleSubmit() {
      // Logica di invio form
      console.log('Dati inviati:', JSON.parse(JSON.stringify(this.formData)));
      alert('Richiesta inviata con successo!');
      
      // Reset opzionale del form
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
/* Reset e Container */
.form-container {
  max-width: 800px;
  margin: 2rem auto;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
  padding: 0 20px;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 2rem;
}

/* Stile delle Box Grigie (Sezioni) */
.section-box {
  background-color: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 2rem;
}

.section-box h2 {
  margin-top: 0;
  font-size: 1.2rem;
  color: #555;
  margin-bottom: 15px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Stile delle Box Bianche (Campi) */
.fields-box {
  background-color: #ffffff;
  border: 1px solid #eee;
  border-radius: 6px;
  padding: 20px;
}

/* Form Groups */
.form-group {
  margin-bottom: 1.5rem;
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-weight: 600;
  margin-bottom: 8px;
  font-size: 0.95rem;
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
  color: #777;
  margin-top: 5px;
}

/* Privacy */
.privacy-section {
  margin: 20px 0;
  font-size: 0.9rem;
  line-height: 1.4;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
  font-weight: bold;
}

/* Bottone Invia */
.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.btn-submit {
  background-color: #A67C52; /* Marrone Chiaro richiesto */
  color: white;
  border: none;
  padding: 12px 40px;
  font-size: 1rem;
  font-weight: bold;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.btn-submit:hover {
  background-color: #8e6843;
}

.btn-submit:active {
  transform: translateY(1px);
}

/* Responsive */
@media (max-width: 600px) {
  .form-container {
    margin: 1rem auto;
  }
}
</style>