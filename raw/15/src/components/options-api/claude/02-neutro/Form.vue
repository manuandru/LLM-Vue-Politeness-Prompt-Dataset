<template>
  <div class="container">
    <h1>Segnalazione e Reclami Spedizioni</h1>
    
    <!-- 1. Info Segnalazione -->
    <section class="form-section">
      <h2>Info Segnalazione</h2>
      <div class="radio-group">
        <div class="radio-item">
          <label>
            <input 
              type="radio" 
              v-model="infoType" 
              value="numeroSpedizione"
            />
            Numero Spedizione
          </label>
          <input 
            v-if="infoType === 'numeroSpedizione'" 
            type="text" 
            v-model="infoCode"
            class="code-input"
            placeholder="Inserisci numero spedizione"
          />
        </div>
        
        <div class="radio-item">
          <label>
            <input 
              type="radio" 
              v-model="infoType" 
              value="brtcode"
            />
            Brtcode
          </label>
          <input 
            v-if="infoType === 'brtcode'" 
            type="text" 
            v-model="infoCode"
            class="code-input"
            placeholder="Inserisci Brtcode"
          />
        </div>
        
        <div class="radio-item">
          <label>
            <input 
              type="radio" 
              v-model="infoType" 
              value="numPrenotazione"
            />
            Num Prenotazione Ritiro
          </label>
          <input 
            v-if="infoType === 'numPrenotazione'" 
            type="text" 
            v-model="infoCode"
            class="code-input"
            placeholder="Inserisci numero prenotazione"
          />
        </div>
        
        <div class="radio-item">
          <label>
            <input 
              type="radio" 
              v-model="infoType" 
              value="rifMittente"
            />
            Rif Mittente
          </label>
          <input 
            v-if="infoType === 'rifMittente'" 
            type="text" 
            v-model="infoCode"
            class="code-input"
            placeholder="Inserisci riferimento mittente"
          />
        </div>
      </div>
    </section>

    <!-- 2. Dati utente -->
    <section class="form-section">
      <h2>Dati utente</h2>
      <div class="form-group">
        <label for="nomeCognome">Nome Cognome/Ragione Sociale</label>
        <input 
          type="text" 
          id="nomeCognome" 
          v-model="nomeCognome"
          placeholder="Inserisci nome e cognome o ragione sociale"
        />
      </div>
      <div class="form-group">
        <label for="cap">C.A.P. di Destinazione</label>
        <input 
          type="text" 
          id="cap" 
          v-model="cap"
          placeholder="Inserisci CAP"
          maxlength="5"
        />
      </div>
    </section>

    <!-- 3. Dettagli contatto -->
    <section class="form-section">
      <h2>Dettagli contatto</h2>
      <div class="form-group">
        <label for="email">E-Mail</label>
        <input 
          type="email" 
          id="email" 
          v-model="email"
          placeholder="Inserisci email"
        />
      </div>
      <div class="form-group">
        <label for="telefono">Numero Di Telefono</label>
        <input 
          type="tel" 
          id="telefono" 
          v-model="telefono"
          placeholder="Inserisci numero di telefono"
        />
      </div>
    </section>

    <!-- 4. Dettaglio segnalazione -->
    <section class="form-section">
      <h2>Dettaglio segnalazione</h2>
      <div class="form-group">
        <label for="motivo">Motivo della segnalazione</label>
        <select id="motivo" v-model="motivo">
          <option value="">Seleziona un motivo</option>
          <option value="ritardo">Ritardo nella consegna</option>
          <option value="danneggiamento">Pacco danneggiato</option>
          <option value="smarrimento">Pacco smarrito</option>
          <option value="altro">Altro</option>
        </select>
      </div>
    </section>

    <!-- 5. Informazioni aggiuntive -->
    <section class="form-section">
      <h2>Informazioni aggiuntive</h2>
      <div class="form-group">
        <label for="allegati">Allegati (massimo 5 file)</label>
        <input 
          type="file" 
          id="allegati" 
          @change="handleFileUpload"
          multiple
          :disabled="files.length >= 5"
        />
        <div v-if="files.length > 0" class="file-list">
          <div v-for="(file, index) in files" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-btn">×</button>
          </div>
        </div>
        <small>{{ files.length }}/5 file caricati</small>
      </div>
      <div class="form-group">
        <label for="descrizione">Descrizione (massimo 1000 caratteri)</label>
        <textarea 
          id="descrizione" 
          v-model="descrizione"
          maxlength="1000"
          rows="5"
          placeholder="Inserisci una descrizione dettagliata della segnalazione"
        ></textarea>
        <small>{{ descrizione.length }}/1000 caratteri</small>
      </div>
    </section>

    <!-- 6. Privacy -->
    <section class="form-section">
      <div class="checkbox-group">
        <label>
          <input type="checkbox" v-model="privacyAccepted" />
          Ho preso visione dell'informativa sulla privacy
        </label>
      </div>
    </section>

    <!-- 7. Pulsanti -->
    <section class="form-actions">
      <button type="button" @click="handleAnnulla" class="btn-secondary">Annulla</button>
      <button type="button" @click="handleInvia" class="btn-primary">Invia</button>
    </section>
  </div>
</template>

<script>
export default {
  name: 'SegnalazioneReclami',
  data() {
    return {
      infoType: '',
      infoCode: '',
      nomeCognome: '',
      cap: '',
      email: '',
      telefono: '',
      motivo: '',
      files: [],
      descrizione: '',
      privacyAccepted: false
    }
  },
  methods: {
    handleFileUpload(event) {
      const selectedFiles = Array.from(event.target.files);
      const remainingSlots = 5 - this.files.length;
      const filesToAdd = selectedFiles.slice(0, remainingSlots);
      this.files = [...this.files, ...filesToAdd];
      event.target.value = '';
    },
    removeFile(index) {
      this.files.splice(index, 1);
    },
    handleInvia() {
      alert('Form inviato (simulazione)');
    },
    handleAnnulla() {
      if (confirm('Vuoi davvero annullare? Tutti i dati inseriti andranno persi.')) {
        this.infoType = '';
        this.infoCode = '';
        this.nomeCognome = '';
        this.cap = '';
        this.email = '';
        this.telefono = '';
        this.motivo = '';
        this.files = [];
        this.descrizione = '';
        this.privacyAccepted = false;
      }
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  background-color: #ffffff;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 28px;
}

.form-section {
  margin-bottom: 30px;
  padding: 20px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
}

h2 {
  color: #dc0000;
  font-size: 20px;
  margin-top: 0;
  margin-bottom: 20px;
  font-weight: 600;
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
}

.radio-item label {
  display: flex;
  align-items: center;
  cursor: pointer;
  min-width: 200px;
}

.radio-item input[type="radio"] {
  margin-right: 8px;
  cursor: pointer;
}

.code-input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group:last-child {
  margin-bottom: 0;
}

label {
  display: block;
  margin-bottom: 8px;
  color: #333;
  font-weight: 500;
  font-size: 14px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: Arial, sans-serif;
}

input[type="text"]:focus,
input[type="email"]:focus,
input[type="tel"]:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #dc0000;
}

select {
  cursor: pointer;
  background-color: white;
}

textarea {
  resize: vertical;
}

small {
  display: block;
  margin-top: 5px;
  color: #666;
  font-size: 12px;
}

input[type="file"] {
  padding: 8px 0;
  font-size: 14px;
}

.file-list {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.file-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 12px;
  background-color: #f5f5f5;
  border-radius: 4px;
  font-size: 14px;
}

.remove-btn {
  background: none;
  border: none;
  color: #dc0000;
  font-size: 24px;
  cursor: pointer;
  padding: 0;
  width: 24px;
  height: 24px;
  line-height: 1;
}

.remove-btn:hover {
  color: #a00000;
}

.checkbox-group label {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-weight: normal;
}

.checkbox-group input[type="checkbox"] {
  margin-right: 10px;
  cursor: pointer;
  width: 18px;
  height: 18px;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 15px;
  margin-top: 30px;
}

button {
  padding: 12px 30px;
  font-size: 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 600;
  transition: background-color 0.3s;
}

.btn-primary {
  background-color: #dc0000;
  color: white;
}

.btn-primary:hover {
  background-color: #a00000;
}

.btn-secondary {
  background-color: #f0f0f0;
  color: #333;
}

.btn-secondary:hover {
  background-color: #e0e0e0;
}

@media (max-width: 768px) {
  .container {
    padding: 15px;
  }

  h1 {
    font-size: 24px;
  }

  h2 {
    font-size: 18px;
  }

  .form-section {
    padding: 15px;
  }

  .radio-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .code-input {
    width: 100%;
  }

  .form-actions {
    flex-direction: column-reverse;
  }

  button {
    width: 100%;
  }
}
</style>