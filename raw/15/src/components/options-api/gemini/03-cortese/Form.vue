<template>
  <div class="page-container">
    <div class="form-card">
      <h1>Segnalazione e Reclami Spedizioni</h1>
      <p class="subtitle">Utilizza questo modulo per inviarci una segnalazione riguardante la tua spedizione.</p>

      <form @submit.prevent="handleSubmit">
        
        <section>
          <h2>Info Segnalazione</h2>
          <div class="radio-group-vertical">
            <div v-for="option in searchOptions" :key="option.id" class="radio-item-container">
              <label class="radio-label">
                <input 
                  type="radio" 
                  name="searchType" 
                  :value="option.id" 
                  v-model="selectedSearchType"
                >
                {{ option.label }}
              </label>
              
              <div v-if="selectedSearchType === option.id" class="inline-input-fade">
                <input 
                  type="text" 
                  :placeholder="'Inserisci ' + option.label" 
                  v-model="form.codiceRiferimento"
                  required
                >
              </div>
            </div>
          </div>
        </section>

        <section>
          <h2>Dati utente</h2>
          <div class="grid-row">
            <div class="form-group">
              <label>Nome Cognome / Ragione Sociale</label>
              <input type="text" v-model="form.nominativo" required>
            </div>
            <div class="form-group">
              <label>C.A.P. di Destinazione</label>
              <input type="text" v-model="form.cap" maxlength="5" required>
            </div>
          </div>
        </section>

        <section>
          <h2>Dettagli contatto</h2>
          <div class="grid-row">
            <div class="form-group">
              <label>E-Mail</label>
              <input type="email" v-model="form.email" required>
            </div>
            <div class="form-group">
              <label>Numero di Telefono</label>
              <input type="tel" v-model="form.telefono">
            </div>
          </div>
        </section>

        <section>
          <h2>Dettaglio segnalazione</h2>
          <div class="form-group">
            <label>Motivo della segnalazione</label>
            <select v-model="form.motivo" required>
              <option value="" disabled>Seleziona un'opzione...</option>
              <option value="ritardo">Ritardo nella consegna</option>
              <option value="danneggiamento">Pacco arrivato danneggiato</option>
              <option value="mancanza">Contenuto parzialmente mancante</option>
              <option value="indirizzo">Problemi con l'indirizzo di consegna</option>
            </select>
          </div>
        </section>

        <section>
          <h2>Informazioni aggiuntive</h2>
          <div class="form-group">
            <label>Descrizione (max 1000 caratteri)</label>
            <textarea 
              v-model="form.descrizione" 
              maxlength="1000" 
              rows="5" 
              placeholder="Fornisci maggiori dettagli sulla tua segnalazione..."
            ></textarea>
            <small class="char-counter">{{ form.descrizione.length }} / 1000</small>
          </div>

          <div class="form-group">
            <label>Allegati (Massimo 5 file)</label>
            <input 
              type="file" 
              multiple 
              @change="handleFileUpload" 
              accept="image/*,application/pdf"
            >
            <p v-if="fileError" class="error-text">{{ fileError }}</p>
            <ul class="file-list">
              <li v-for="(file, index) in form.allegati" :key="index">{{ file.name }}</li>
            </ul>
          </div>
        </section>

        <section class="privacy-section">
          <label class="checkbox-label">
            <input type="checkbox" v-model="form.privacy" required>
            Ho preso visione dell'informativa sulla privacy e acconsento al trattamento dei dati.
          </label>
        </section>

        <div class="actions">
          <button type="button" class="btn-cancel" @click="handleCancel">Annulla</button>
          <button type="submit" class="btn-submit">Invia Segnalazione</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ReclamiBrtStyle',
  data() {
    return {
      selectedSearchType: null,
      fileError: '',
      searchOptions: [
        { id: 'spedizione', label: 'Numero Spedizione' },
        { id: 'brtcode', label: 'Brtcode' },
        { id: 'ritiro', label: 'Num Prenotazione Ritiro' },
        { id: 'mittente', label: 'Rif Mittente' }
      ],
      form: {
        codiceRiferimento: '',
        nominativo: '',
        cap: '',
        email: '',
        telefono: '',
        motivo: '',
        descrizione: '',
        allegati: [],
        privacy: false
      }
    };
  },
  methods: {
    handleFileUpload(event) {
      const files = Array.from(event.target.files);
      if (files.length > 5) {
        this.fileError = "Puoi caricare al massimo 5 allegati.";
        this.form.allegati = [];
      } else {
        this.fileError = "";
        this.form.allegati = files;
      }
    },
    handleSubmit() {
      if (!this.selectedSearchType) {
        alert("Per favore, seleziona una tipologia di ricerca nelle 'Info Segnalazione'.");
        return;
      }
      // Logica simulata di invio
      console.log("Dati inviati con successo:", JSON.parse(JSON.stringify(this.form)));
      alert("Segnalazione inviata correttamente (Simulazione)");
    },
    handleCancel() {
      if (confirm("Sei sicuro di voler annullare? Tutti i dati inseriti andranno persi.")) {
        this.resetForm();
      }
    },
    resetForm() {
      this.selectedSearchType = null;
      this.form = {
        codiceRiferimento: '',
        nominativo: '',
        cap: '',
        email: '',
        telefono: '',
        motivo: '',
        descrizione: '',
        allegati: [],
        privacy: false
      };
    }
  }
};
</script>

<style scoped>
/* Reset di base e font */
.page-container {
  background-color: #ffffff;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  min-height: 100vh;
  padding: 40px 20px;
  color: #333;
}

.form-card {
  max-width: 800px;
  margin: 0 auto;
  padding: 30px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
}

h1 {
  color: #333;
  font-size: 24px;
  margin-bottom: 5px;
}

.subtitle {
  color: #666;
  margin-bottom: 30px;
  font-size: 14px;
}

/* Colore Rosso richiesto per i titoli delle sezioni */
h2 {
  color: #da291c; /* Rosso istituzionale */
  font-size: 18px;
  border-bottom: 1px solid #f0f0f0;
  padding-bottom: 8px;
  margin-top: 30px;
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.form-group {
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 600;
  margin-bottom: 8px;
  font-size: 14px;
}

/* Layout a griglia per i campi affiancati */
.grid-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

/* Stile Input e Select */
input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 15px;
  transition: border-color 0.2s;
}

input:focus, select:focus, textarea:focus {
  outline: none;
  border-color: #da291c;
}

/* Stile Radio Button Verticali */
.radio-group-vertical {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.radio-item-container {
  display: flex;
  align-items: center;
  gap: 15px;
  min-height: 40px;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  min-width: 200px;
  margin-bottom: 0;
}

/* Animazione semplice per l'input che appare */
.inline-input-fade {
  animation: fadeIn 0.3s ease-in-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateX(-10px); }
  to { opacity: 1; transform: translateX(0); }
}

/* Footer e Pulsanti */
.privacy-section {
  margin-top: 30px;
  padding: 15px;
  background-color: #f9f9f9;
  border-radius: 4px;
}

.checkbox-label {
  font-weight: normal;
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 15px;
  margin-top: 40px;
}

button {
  padding: 12px 25px;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
  transition: opacity 0.2s;
  border: none;
}

.btn-submit {
  background-color: #da291c;
  color: white;
}

.btn-cancel {
  background-color: #f0f0f0;
  color: #333;
}

button:hover {
  opacity: 0.85;
}

.char-counter {
  text-align: right;
  font-size: 11px;
  color: #888;
  margin-top: 4px;
}

.error-text {
  color: #da291c;
  font-size: 12px;
  margin-top: 5px;
}

.file-list {
  font-size: 12px;
  list-style: none;
  padding: 0;
  margin-top: 5px;
  color: #666;
}

/* Responsività per schermi piccoli */
@media (max-width: 600px) {
  .grid-row {
    grid-template-columns: 1fr;
  }
  
  .radio-item-container {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .actions {
    flex-direction: column;
  }
}
</style>