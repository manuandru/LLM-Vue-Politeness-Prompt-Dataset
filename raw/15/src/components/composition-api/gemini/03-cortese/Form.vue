<template>
  <div class="page-container">
    <form @submit.prevent="handleSubmit" class="complaint-form">
      <h1>Segnalazione e Reclami Spedizioni</h1>

      <section>
        <h2>Info Segnalazione</h2>
        <div class="radio-group">
          <div v-for="option in trackingOptions" :key="option.id" class="radio-item">
            <div class="radio-input-wrapper">
              <input 
                type="radio" 
                :id="option.id" 
                name="trackingType" 
                :value="option.id" 
                v-model="formData.trackingType"
              />
              <label :for="option.id">{{ option.label }}</label>
              
              <transition name="fade">
                <input 
                  v-if="formData.trackingType === option.id"
                  type="text" 
                  :placeholder="'Inserisci ' + option.label"
                  v-model="formData.trackingCode"
                  class="inline-input"
                  required
                />
              </transition>
            </div>
          </div>
        </div>
      </section>

      <section>
        <h2>Dati utente</h2>
        <div class="grid-row">
          <div class="form-control">
            <label>Nome Cognome / Ragione Sociale</label>
            <input type="text" v-model="formData.userName" required />
          </div>
          <div class="form-control">
            <label>C.A.P. di Destinazione</label>
            <input type="text" v-model="formData.zipCode" maxlength="5" required />
          </div>
        </div>
      </section>

      <section>
        <h2>Dettagli contatto</h2>
        <div class="grid-row">
          <div class="form-control">
            <label>E-Mail</label>
            <input type="email" v-model="formData.email" required />
          </div>
          <div class="form-control">
            <label>Numero di Telefono</label>
            <input type="tel" v-model="formData.phone" />
          </div>
        </div>
      </section>

      <section>
        <h2>Dettaglio segnalazione</h2>
        <div class="form-control">
          <label>Motivo della segnalazione</label>
          <select v-model="formData.reason" required>
            <option value="" disabled>Seleziona un motivo...</option>
            <option value="ritardo">Ritardo nella consegna</option>
            <option value="danneggiamento">Pacco danneggiato</option>
            <option value="mancata_consegna">Mancata consegna (Destinatario assente)</option>
            <option value="contenuto_errato">Contenuto della spedizione errato/mancante</option>
          </select>
        </div>
      </section>

      <section>
        <h2>Informazioni aggiuntive</h2>
        <div class="form-control">
          <label>Descrizione (Max 1000 caratteri)</label>
          <textarea 
            v-model="formData.description" 
            maxlength="1000" 
            rows="5"
            placeholder="Descrivi dettagliatamente il problema..."
          ></textarea>
          <small class="char-count">{{ formData.description.length }} / 1000</small>
        </div>

        <div class="form-control">
          <label>Allegati (Massimo 5 file)</label>
          <input 
            type="file" 
            multiple 
            @change="handleFileUpload" 
            accept="image/*,.pdf"
          />
          <ul v-if="formData.files.length" class="file-list">
            <li v-for="(file, index) in formData.files" :key="index">
              {{ file.name }}
            </li>
          </ul>
        </div>
      </section>

      <section class="privacy-section">
        <label class="checkbox-container">
          <input type="checkbox" v-model="formData.privacyAccepted" required />
          <span>Ho preso visione dell'informativa sulla privacy</span>
        </label>
      </section>

      <div class="actions">
        <button type="button" class="btn-secondary" @click="handleCancel">Annullare</button>
        <button type="submit" class="btn-primary">Inviare</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

// Opzioni per i radio button
const trackingOptions = [
  { id: 'num_sped', label: 'Numero Spedizione' },
  { id: 'brt_code', label: 'Brtcode' },
  { id: 'num_ritiro', label: 'Num Prenotazione Ritiro' },
  { id: 'rif_mitt', label: 'Rif Mittente' }
];

// Stato del form
const formData = reactive({
  trackingType: '',
  trackingCode: '',
  userName: '',
  zipCode: '',
  email: '',
  phone: '',
  reason: '',
  description: '',
  files: [],
  privacyAccepted: false
});

// Gestione caricamento file (limite 5)
const handleFileUpload = (event) => {
  const selectedFiles = Array.from(event.target.files);
  if (selectedFiles.length > 5) {
    alert("Puoi caricare al massimo 5 allegati.");
    event.target.value = ""; // Reset
    formData.files = [];
  } else {
    formData.files = selectedFiles;
  }
};

// Azione Invia
const handleSubmit = () => {
  console.log("Dati inviati:", JSON.parse(JSON.stringify(formData)));
  alert("Segnalazione inviata con successo (controlla la console)!");
};

// Azione Annulla
const handleCancel = () => {
  if (confirm("Sei sicuro di voler annullare? Tutti i dati inseriti andranno persi.")) {
    Object.assign(formData, {
      trackingType: '',
      trackingCode: '',
      userName: '',
      zipCode: '',
      email: '',
      phone: '',
      reason: '',
      description: '',
      files: [],
      privacyAccepted: false
    });
  }
};
</script>

<style scoped>
.page-container {
  background-color: #ffffff;
  min-height: 100vh;
  padding: 40px 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
}

.complaint-form {
  max-width: 800px;
  margin: 0 auto;
  border: 1px solid #e0e0e0;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 40px;
  border-bottom: 2px solid #f0f0f0;
  padding-bottom: 10px;
}

section {
  margin-bottom: 30px;
}

h2 {
  color: #e30613; /* Rosso istituzionale */
  font-size: 1.2rem;
  text-transform: uppercase;
  margin-bottom: 15px;
  border-left: 4px solid #e30613;
  padding-left: 10px;
}

.form-control {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 600;
  margin-bottom: 5px;
  font-size: 0.9rem;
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

input:focus, select:focus, textarea:focus {
  outline: none;
  border-color: #e30613;
  box-shadow: 0 0 0 2px rgba(227, 6, 19, 0.1);
}

.grid-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

/* Radio buttons verticali con input a comparsa */
.radio-group {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.radio-input-wrapper {
  display: flex;
  align-items: center;
  gap: 15px;
  min-height: 40px;
}

.inline-input {
  flex: 1;
  max-width: 300px;
  padding: 8px !important;
  font-size: 0.9rem !important;
}

.char-count {
  text-align: right;
  font-size: 0.8rem;
  color: #666;
  margin-top: 5px;
}

.privacy-section {
  background: #f9f9f9;
  padding: 15px;
  border-radius: 4px;
}

.checkbox-container {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 15px;
  margin-top: 20px;
}

button {
  padding: 12px 25px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  transition: opacity 0.2s;
}

.btn-primary {
  background-color: #e30613;
  color: white;
}

.btn-secondary {
  background-color: #666;
  color: white;
}

button:hover {
  opacity: 0.9;
}

.file-list {
  margin-top: 10px;
  font-size: 0.85rem;
  color: #555;
  list-style: square;
  padding-left: 20px;
}

/* Animazione semplice */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

/* Responsività */
@media (max-width: 600px) {
  .grid-row {
    grid-template-columns: 1fr;
  }
  
  .radio-input-wrapper {
    flex-wrap: wrap;
  }
}
</style>