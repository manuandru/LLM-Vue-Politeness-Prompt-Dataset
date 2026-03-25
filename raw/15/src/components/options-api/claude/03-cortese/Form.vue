<template>
  <div class="container">
    <h1 class="main-title">Segnalazione e Reclami Spedizioni</h1>
    
    <form @submit.prevent="handleSubmit" class="form">
      <!-- Info Segnalazione -->
      <section class="form-section">
        <h2 class="section-title">Info Segnalazione</h2>
        <div class="radio-group">
          <div class="radio-item">
            <label class="radio-label">
              <input 
                type="radio" 
                name="tipoInfo" 
                value="numeroSpedizione"
                v-model="tipoInfoSelezionato"
              />
              <span>Numero Spedizione</span>
            </label>
            <input 
              v-if="tipoInfoSelezionato === 'numeroSpedizione'" 
              type="text" 
              v-model="codiceSegnalazione"
              class="input-inline"
              placeholder="Inserisci numero spedizione"
            />
          </div>
          
          <div class="radio-item">
            <label class="radio-label">
              <input 
                type="radio" 
                name="tipoInfo" 
                value="brtcode"
                v-model="tipoInfoSelezionato"
              />
              <span>Brtcode</span>
            </label>
            <input 
              v-if="tipoInfoSelezionato === 'brtcode'" 
              type="text" 
              v-model="codiceSegnalazione"
              class="input-inline"
              placeholder="Inserisci Brtcode"
            />
          </div>
          
          <div class="radio-item">
            <label class="radio-label">
              <input 
                type="radio" 
                name="tipoInfo" 
                value="numPrenotazione"
                v-model="tipoInfoSelezionato"
              />
              <span>Num Prenotazione Ritiro</span>
            </label>
            <input 
              v-if="tipoInfoSelezionato === 'numPrenotazione'" 
              type="text" 
              v-model="codiceSegnalazione"
              class="input-inline"
              placeholder="Inserisci numero prenotazione"
            />
          </div>
          
          <div class="radio-item">
            <label class="radio-label">
              <input 
                type="radio" 
                name="tipoInfo" 
                value="rifMittente"
                v-model="tipoInfoSelezionato"
              />
              <span>Rif Mittente</span>
            </label>
            <input 
              v-if="tipoInfoSelezionato === 'rifMittente'" 
              type="text" 
              v-model="codiceSegnalazione"
              class="input-inline"
              placeholder="Inserisci riferimento mittente"
            />
          </div>
        </div>
      </section>

      <!-- Dati utente -->
      <section class="form-section">
        <h2 class="section-title">Dati Utente</h2>
        <div class="form-group">
          <label for="nomeUtente">Nome Cognome/Ragione Sociale</label>
          <input 
            type="text" 
            id="nomeUtente" 
            v-model="nomeUtente"
            class="input-field"
            placeholder="Inserisci nome e cognome o ragione sociale"
          />
        </div>
        <div class="form-group">
          <label for="cap">C.A.P. di Destinazione</label>
          <input 
            type="text" 
            id="cap" 
            v-model="cap"
            class="input-field"
            placeholder="Inserisci CAP"
            maxlength="5"
          />
        </div>
      </section>

      <!-- Dettagli contatto -->
      <section class="form-section">
        <h2 class="section-title">Dettagli Contatto</h2>
        <div class="form-group">
          <label for="email">E-Mail</label>
          <input 
            type="email" 
            id="email" 
            v-model="email"
            class="input-field"
            placeholder="esempio@email.com"
          />
        </div>
        <div class="form-group">
          <label for="telefono">Numero Di Telefono</label>
          <input 
            type="tel" 
            id="telefono" 
            v-model="telefono"
            class="input-field"
            placeholder="+39 123 456 7890"
          />
        </div>
      </section>

      <!-- Dettaglio segnalazione -->
      <section class="form-section">
        <h2 class="section-title">Dettaglio Segnalazione</h2>
        <div class="form-group">
          <label for="motivoSegnalazione">Motivo della Segnalazione</label>
          <select 
            id="motivoSegnalazione" 
            v-model="motivoSegnalazione"
            class="select-field"
          >
            <option value="">Seleziona un motivo</option>
            <option value="ritardo">Ritardo nella consegna</option>
            <option value="danneggiamento">Pacco danneggiato</option>
            <option value="smarrimento">Pacco smarrito</option>
            <option value="mancataConsegna">Mancata consegna</option>
          </select>
        </div>
      </section>

      <!-- Informazioni aggiuntive -->
      <section class="form-section">
        <h2 class="section-title">Informazioni Aggiuntive</h2>
        <div class="form-group">
          <label for="allegati">Allegati (massimo 5 file)</label>
          <input 
            type="file" 
            id="allegati" 
            @change="handleFileUpload"
            class="file-input"
            multiple
            accept="image/*,.pdf,.doc,.docx"
          />
          <div v-if="allegati.length > 0" class="file-list">
            <div v-for="(file, index) in allegati" :key="index" class="file-item">
              <span>{{ file.name }}</span>
              <button type="button" @click="removeFile(index)" class="remove-btn">✕</button>
            </div>
          </div>
          <p v-if="fileError" class="error-message">{{ fileError }}</p>
        </div>
        <div class="form-group">
          <label for="descrizione">Descrizione (max 1000 caratteri)</label>
          <textarea 
            id="descrizione" 
            v-model="descrizione"
            class="textarea-field"
            placeholder="Descrivi in dettaglio la tua segnalazione..."
            maxlength="1000"
            rows="6"
          ></textarea>
          <p class="char-count">{{ descrizione.length }}/1000 caratteri</p>
        </div>
      </section>

      <!-- Privacy -->
      <section class="form-section">
        <h2 class="section-title">Privacy</h2>
        <div class="checkbox-group">
          <label class="checkbox-label">
            <input 
              type="checkbox" 
              v-model="privacyAccettata"
            />
            <span>Dichiaro di aver preso visione dell'informativa sulla privacy</span>
          </label>
        </div>
      </section>

      <!-- Azioni -->
      <div class="form-actions">
        <button type="button" @click="handleReset" class="btn btn-secondary">
          Annulla
        </button>
        <button type="submit" class="btn btn-primary">
          Invia
        </button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'SegnalazioneSpedizioni',
  data() {
    return {
      tipoInfoSelezionato: '',
      codiceSegnalazione: '',
      nomeUtente: '',
      cap: '',
      email: '',
      telefono: '',
      motivoSegnalazione: '',
      allegati: [],
      descrizione: '',
      privacyAccettata: false,
      fileError: ''
    }
  },
  methods: {
    handleFileUpload(event) {
      const files = Array.from(event.target.files);
      
      if (this.allegati.length + files.length > 5) {
        this.fileError = 'Puoi caricare massimo 5 file';
        event.target.value = '';
        return;
      }
      
      this.fileError = '';
      this.allegati = [...this.allegati, ...files];
    },
    removeFile(index) {
      this.allegati.splice(index, 1);
      this.fileError = '';
    },
    handleSubmit() {
      console.log('Form inviato con i seguenti dati:', {
        tipoInfo: this.tipoInfoSelezionato,
        codice: this.codiceSegnalazione,
        nome: this.nomeUtente,
        cap: this.cap,
        email: this.email,
        telefono: this.telefono,
        motivo: this.motivoSegnalazione,
        allegati: this.allegati.map(f => f.name),
        descrizione: this.descrizione,
        privacy: this.privacyAccettata
      });
      alert('Segnalazione inviata con successo!');
    },
    handleReset() {
      this.tipoInfoSelezionato = '';
      this.codiceSegnalazione = '';
      this.nomeUtente = '';
      this.cap = '';
      this.email = '';
      this.telefono = '';
      this.motivoSegnalazione = '';
      this.allegati = [];
      this.descrizione = '';
      this.privacyAccettata = false;
      this.fileError = '';
    }
  },
  watch: {
    tipoInfoSelezionato() {
      this.codiceSegnalazione = '';
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.container {
  min-height: 100vh;
  background-color: #ffffff;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.main-title {
  text-align: center;
  color: #e30613;
  font-size: 28px;
  margin-bottom: 30px;
  padding-bottom: 15px;
  border-bottom: 2px solid #e30613;
}

.form {
  max-width: 800px;
  margin: 0 auto;
}

.form-section {
  margin-bottom: 30px;
  padding: 20px;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.section-title {
  color: #e30613;
  font-size: 20px;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 1px solid #e30613;
}

.radio-group {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.radio-item {
  display: flex;
  align-items: center;
  gap: 15px;
  flex-wrap: wrap;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 16px;
  min-width: 220px;
}

.radio-label input[type="radio"] {
  cursor: pointer;
  width: 18px;
  height: 18px;
}

.input-inline {
  flex: 1;
  min-width: 250px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  transition: border-color 0.3s;
}

.input-inline:focus {
  outline: none;
  border-color: #e30613;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #333;
}

.input-field,
.select-field {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  transition: border-color 0.3s;
}

.input-field:focus,
.select-field:focus {
  outline: none;
  border-color: #e30613;
}

.textarea-field {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  resize: vertical;
  font-family: Arial, sans-serif;
  transition: border-color 0.3s;
}

.textarea-field:focus {
  outline: none;
  border-color: #e30613;
}

.char-count {
  text-align: right;
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}

.file-input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
}

.file-list {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background-color: #fff;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

.remove-btn {
  background-color: #e30613;
  color: white;
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  cursor: pointer;
  font-size: 16px;
  line-height: 1;
  transition: background-color 0.3s;
}

.remove-btn:hover {
  background-color: #b30510;
}

.error-message {
  color: #e30613;
  font-size: 13px;
  margin-top: 5px;
}

.checkbox-group {
  display: flex;
  align-items: flex-start;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  font-size: 14px;
}

.checkbox-label input[type="checkbox"] {
  cursor: pointer;
  width: 18px;
  height: 18px;
}

.form-actions {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
  padding: 20px;
}

.btn {
  padding: 12px 40px;
  font-size: 16px;
  font-weight: 500;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-primary {
  background-color: #e30613;
  color: white;
}

.btn-primary:hover {
  background-color: #b30510;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #5a6268;
}

@media (max-width: 768px) {
  .container {
    padding: 15px;
  }
  
  .main-title {
    font-size: 22px;
  }
  
  .section-title {
    font-size: 18px;
  }
  
  .radio-item {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .input-inline {
    width: 100%;
  }
  
  .form-actions {
    flex-direction: column;
    gap: 10px;
  }
  
  .btn {
    width: 100%;
  }
}
</style>