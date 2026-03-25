<template>
  <div id="app" class="main-container">
    <form @submit.prevent="handleSubmit" @reset="handleReset" class="report-form">
      
      <section class="form-section">
        <h2 class="section-title">Info Segnalazione</h2>
        <div class="row">
          <div class="column options-list">
            <div v-for="option in trackingOptions" :key="option.id" class="radio-group">
              <input 
                type="radio" 
                :id="option.id" 
                :value="option.id" 
                v-model="formData.tipoCodice"
              >
              <label :for="option.id">{{ option.label }}</label>
            </div>
          </div>
          <div class="column input-side">
            <div v-if="formData.tipoCodice" class="fade-in">
              <label>Inserisci {{ getLabelById(formData.tipoCodice) }}</label>
              <input type="text" v-model="formData.codiceSpedizione" placeholder="Inserisci codice...">
            </div>
          </div>
        </div>
      </section>

      <section class="form-section">
        <h2 class="section-title">Dati utente</h2>
        <div class="grid-2-cols">
          <div class="input-group">
            <label>Nome Cognome / Ragione Sociale</label>
            <input type="text" v-model="formData.nominativo" required>
          </div>
          <div class="input-group">
            <label>C.A.P. di Destinazione</label>
            <input type="text" v-model="formData.cap" maxlength="5">
          </div>
        </div>
      </section>

      <section class="form-section">
        <h2 class="section-title">Dettagli contatto</h2>
        <div class="grid-2-cols">
          <div class="input-group">
            <label>E-Mail</label>
            <input type="email" v-model="formData.email" required>
          </div>
          <div class="input-group">
            <label>Numero di Telefono</label>
            <input type="tel" v-model="formData.telefono">
          </div>
        </div>
      </section>

      <section class="form-section">
        <h2 class="section-title">Dettaglio segnalazione</h2>
        <div class="input-group">
          <label>Motivo della segnalazione</label>
          <select v-model="formData.motivo" required>
            <option value="" disabled>Seleziona un motivo...</option>
            <option v-for="motivo in motiviSegnalazione" :key="motivo" :value="motivo">
              {{ motivo }}
            </option>
          </select>
        </div>
      </section>

      <section class="form-section">
        <h2 class="section-title">Informazioni aggiuntive</h2>
        <div class="input-group">
          <label>Descrizione (max 1000 caratteri)</label>
          <textarea 
            v-model="formData.descrizione" 
            maxlength="1000" 
            rows="5" 
            placeholder="Descrivi il problema..."
          ></textarea>
          <small class="char-count">{{ formData.descrizione.length }} / 1000</small>
        </div>
        <div class="input-group">
          <label>Allegati (massimo 5 file)</label>
          <input type="file" @change="handleFileUpload" multiple accept="image/*,.pdf">
          <p v-if="formData.allegati.length > 0" class="file-list">
            File selezionati: {{ formData.allegati.length }} / 5
          </p>
        </div>
      </section>

      <section class="form-section privacy-box">
        <div class="checkbox-group">
          <input type="checkbox" id="privacy" v-model="formData.privacy" required>
          <label for="privacy">Ho preso visione dell'informativa sulla privacy</label>
        </div>
      </section>

      <div class="button-group">
        <button type="reset" class="btn btn-secondary">Annulla</button>
        <button type="submit" class="btn btn-primary">Invia Segnalazione</button>
      </div>

    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      trackingOptions: [
        { id: 'spedizione', label: 'Numero Spedizione' },
        { id: 'brtcode', label: 'Brtcode' },
        { id: 'ritiro', label: 'Num Prenotazione Ritiro' },
        { id: 'rif_mittente', label: 'Rif Mittente' }
      ],
      motiviSegnalazione: [
        "Spedizione in ritardo",
        "Pacco danneggiato o manomesso",
        "Mancata consegna per indirizzo errato",
        "Informazioni di tracking non aggiornate"
      ],
      formData: {
        tipoCodice: '',
        codiceSpedizione: '',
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
    getLabelById(id) {
      const option = this.trackingOptions.find(opt => opt.id === id);
      return option ? option.label : '';
    },
    handleFileUpload(event) {
      const files = Array.from(event.target.files);
      if (files.length > 5) {
        alert("Puoi caricare al massimo 5 file.");
        event.target.value = "";
        this.formData.allegati = [];
      } else {
        this.formData.allegati = files;
      }
    },
    handleSubmit() {
      console.log("Dati inviati:", JSON.parse(JSON.stringify(this.formData)));
      alert("Segnalazione inviata con successo (controlla la console)");
    },
    handleReset() {
      this.formData = {
        tipoCodice: '',
        codiceSpedizione: '',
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
/* Reset base */
.main-container {
  font-family: Arial, sans-serif;
  background-color: #ffffff;
  color: #333;
  max-width: 800px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #eee;
}

/* Titoli in Rosso */
.section-title {
  color: #cc0000;
  text-transform: uppercase;
  font-size: 1.2rem;
  border-bottom: 2px solid #f0f0f0;
  padding-bottom: 8px;
  margin-bottom: 20px;
}

/* Layout Sezioni */
.form-section {
  margin-bottom: 40px;
}

/* Layout a colonne per Info Segnalazione */
.row {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.column {
  flex: 1;
  min-width: 250px;
}

.radio-group {
  margin-bottom: 10px;
  display: flex;
  align-items: center;
}

.radio-group input {
  margin-right: 10px;
}

/* Griglia per Dati Utente e Contatti */
.grid-2-cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

@media (max-width: 600px) {
  .grid-2-cols {
    grid-template-columns: 1fr;
  }
}

/* Input e Formattazione */
.input-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
}

label {
  font-weight: bold;
  font-size: 0.9rem;
  margin-bottom: 5px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

textarea {
  resize: vertical;
}

.char-count {
  text-align: right;
  font-size: 0.8rem;
  color: #666;
}

/* Privacy Checkbox */
.privacy-box {
  background-color: #f9f9f9;
  padding: 15px;
  border-radius: 4px;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

/* Pulsanti */
.button-group {
  display: flex;
  gap: 15px;
  justify-content: flex-end;
  margin-top: 20px;
}

.btn {
  padding: 12px 25px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  text-transform: uppercase;
}

.btn-primary {
  background-color: #cc0000;
  color: white;
}

.btn-primary:hover {
  background-color: #a30000;
}

.btn-secondary {
  background-color: #666;
  color: white;
}

.btn-secondary:hover {
  background-color: #444;
}

/* Animazione semplice */
.fade-in {
  animation: fadeIn 0.3s ease-in;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateX(10px); }
  to { opacity: 1; transform: translateX(0); }
}
</style>