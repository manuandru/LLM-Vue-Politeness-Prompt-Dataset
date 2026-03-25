<script setup>
import { ref, computed } from 'vue';

const selectedInfoType = ref(null);
const infoCode = ref('');
const nomeCognome = ref('');
const cap = ref('');
const email = ref('');
const telefono = ref('');
const motivoSegnalazione = ref('');
const descrizione = ref('');
const allegati = ref([]);
const privacyAccettata = ref(false);

const maxCaratteri = 1000;
const maxAllegati = 5;

const caratteriRimasti = computed(() => maxCaratteri - descrizione.value.length);

const infoOptions = [
  { value: 'numero_spedizione', label: 'Numero Spedizione' },
  { value: 'brtcode', label: 'Brtcode' },
  { value: 'num_prenotazione', label: 'Num Prenotazione Ritiro' },
  { value: 'rif_mittente', label: 'Rif Mittente' }
];

const motivi = [
  'Ritardo nella consegna',
  'Danneggiamento del pacco',
  'Mancata consegna',
  'Problema con il ritiro'
];

const handleFileUpload = (event) => {
  const files = Array.from(event.target.files);
  const nuoviAllegati = files.slice(0, maxAllegati - allegati.value.length);
  allegati.value = [...allegati.value, ...nuoviAllegati];
};

const rimuoviAllegato = (index) => {
  allegati.value.splice(index, 1);
};

const handleSubmit = () => {
  if (!selectedInfoType.value || !infoCode.value) {
    alert('Seleziona un tipo di informazione e inserisci il codice');
    return;
  }
  if (!nomeCognome.value || !cap.value || !email.value || !telefono.value) {
    alert('Compila tutti i campi obbligatori');
    return;
  }
  if (!motivoSegnalazione.value) {
    alert('Seleziona un motivo della segnalazione');
    return;
  }
  if (!privacyAccettata.value) {
    alert('Accetta l\'informativa sulla privacy per procedere');
    return;
  }
  
  alert('Segnalazione inviata con successo!');
  console.log({
    selectedInfoType: selectedInfoType.value,
    infoCode: infoCode.value,
    nomeCognome: nomeCognome.value,
    cap: cap.value,
    email: email.value,
    telefono: telefono.value,
    motivoSegnalazione: motivoSegnalazione.value,
    descrizione: descrizione.value,
    allegati: allegati.value,
    privacyAccettata: privacyAccettata.value
  });
};

const handleAnnulla = () => {
  if (confirm('Sei sicuro di voler annullare? Tutti i dati inseriti verranno persi.')) {
    selectedInfoType.value = null;
    infoCode.value = '';
    nomeCognome.value = '';
    cap.value = '';
    email.value = '';
    telefono.value = '';
    motivoSegnalazione.value = '';
    descrizione.value = '';
    allegati.value = [];
    privacyAccettata.value = false;
  }
};
</script>

<template>
  <div class="container">
    <div class="form-card">
      <h1 class="main-title">Segnalazione e Reclami Spedizioni</h1>
      
      <!-- Info Segnalazione -->
      <section class="form-section">
        <h2 class="section-title">Info Segnalazione</h2>
        <div class="info-options">
          <div 
            v-for="option in infoOptions" 
            :key="option.value"
            class="info-row"
          >
            <label class="radio-label">
              <input 
                type="radio" 
                :value="option.value"
                v-model="selectedInfoType"
                @change="infoCode = ''"
              />
              <span>{{ option.label }}</span>
            </label>
            <input 
              v-if="selectedInfoType === option.value"
              type="text"
              v-model="infoCode"
              class="info-input"
              placeholder="Inserisci codice"
            />
          </div>
        </div>
      </section>

      <!-- Dati Utente -->
      <section class="form-section">
        <h2 class="section-title">Dati Utente</h2>
        <div class="form-group">
          <label>Nome Cognome/Ragione Sociale *</label>
          <input type="text" v-model="nomeCognome" required />
        </div>
        <div class="form-group">
          <label>C.A.P. di Destinazione *</label>
          <input type="text" v-model="cap" maxlength="5" required />
        </div>
      </section>

      <!-- Dettagli Contatto -->
      <section class="form-section">
        <h2 class="section-title">Dettagli Contatto</h2>
        <div class="form-group">
          <label>E-Mail *</label>
          <input type="email" v-model="email" required />
        </div>
        <div class="form-group">
          <label>Numero Di Telefono *</label>
          <input type="tel" v-model="telefono" required />
        </div>
      </section>

      <!-- Dettaglio Segnalazione -->
      <section class="form-section">
        <h2 class="section-title">Dettaglio Segnalazione</h2>
        <div class="form-group">
          <label>Motivo della Segnalazione *</label>
          <select v-model="motivoSegnalazione" required>
            <option value="" disabled>Seleziona un motivo</option>
            <option v-for="motivo in motivi" :key="motivo" :value="motivo">
              {{ motivo }}
            </option>
          </select>
        </div>
      </section>

      <!-- Informazioni Aggiuntive -->
      <section class="form-section">
        <h2 class="section-title">Informazioni Aggiuntive</h2>
        <div class="form-group">
          <label>Allegati (Max {{ maxAllegati }})</label>
          <input 
            type="file"
            @change="handleFileUpload"
            :disabled="allegati.length >= maxAllegati"
            multiple
          />
          <div v-if="allegati.length > 0" class="allegati-list">
            <div v-for="(file, index) in allegati" :key="index" class="allegato-item">
              <span>{{ file.name }}</span>
              <button type="button" @click="rimuoviAllegato(index)" class="btn-rimuovi">×</button>
            </div>
          </div>
        </div>
        <div class="form-group">
          <label>Descrizione (Max {{ maxCaratteri }} caratteri)</label>
          <textarea 
            v-model="descrizione"
            :maxlength="maxCaratteri"
            rows="5"
            placeholder="Descrivi la tua segnalazione..."
          ></textarea>
          <div class="char-counter">{{ caratteriRimasti }} caratteri rimasti</div>
        </div>
      </section>

      <!-- Privacy -->
      <section class="form-section">
        <h2 class="section-title">Privacy</h2>
        <div class="checkbox-group">
          <label class="checkbox-label">
            <input type="checkbox" v-model="privacyAccettata" required />
            <span>Ho preso visione dell'informativa sulla privacy *</span>
          </label>
        </div>
      </section>

      <!-- Azioni -->
      <div class="form-actions">
        <button type="button" @click="handleAnnulla" class="btn btn-secondary">Annulla</button>
        <button type="button" @click="handleSubmit" class="btn btn-primary">Invia</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.container {
  min-height: 100vh;
  background-color: #ffffff;
  padding: 2rem 1rem;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.form-card {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  border-radius: 8px;
  background-color: #fafafa;
}

.main-title {
  text-align: center;
  font-size: 1.8rem;
  margin-bottom: 2rem;
  color: #333;
}

.form-section {
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid #e0e0e0;
}

.form-section:last-of-type {
  border-bottom: none;
}

.section-title {
  color: #dc0000;
  font-size: 1.3rem;
  margin-bottom: 1rem;
  font-weight: 600;
}

.info-options {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.info-row {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  min-width: 200px;
}

.radio-label input[type="radio"] {
  cursor: pointer;
}

.info-input {
  flex: 1;
  padding: 0.6rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.form-group {
  margin-bottom: 1.2rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #333;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 0.7rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  font-family: inherit;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #dc0000;
  box-shadow: 0 0 0 2px rgba(220, 0, 0, 0.1);
}

.allegati-list {
  margin-top: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.allegato-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background-color: #f0f0f0;
  border-radius: 4px;
  font-size: 0.9rem;
}

.btn-rimuovi {
  background: none;
  border: none;
  color: #dc0000;
  font-size: 1.5rem;
  cursor: pointer;
  padding: 0 0.5rem;
  line-height: 1;
}

.btn-rimuovi:hover {
  color: #a00000;
}

.char-counter {
  text-align: right;
  font-size: 0.85rem;
  color: #666;
  margin-top: 0.3rem;
}

.checkbox-group {
  display: flex;
  align-items: center;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

.checkbox-label input[type="checkbox"] {
  width: auto;
  cursor: pointer;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 2rem;
}

.btn {
  padding: 0.8rem 2rem;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-primary {
  background-color: #dc0000;
  color: white;
}

.btn-primary:hover {
  background-color: #a00000;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #545b62;
}

@media (max-width: 768px) {
  .form-card {
    padding: 1.5rem;
  }

  .info-row {
    flex-direction: column;
    align-items: flex-start;
  }

  .info-input {
    width: 100%;
  }

  .form-actions {
    flex-direction: column;
  }

  .btn {
    width: 100%;
  }
}
</style>