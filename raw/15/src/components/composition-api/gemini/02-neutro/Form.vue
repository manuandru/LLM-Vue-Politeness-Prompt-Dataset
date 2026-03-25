<template>
  <div class="container">
    <header>
      <h1>Segnalazione e Reclami Spedizioni</h1>
      <p>Compila il modulo sottostante per inviare la tua richiesta di assistenza.</p>
    </header>

    <form @submit.prevent="handleSubmit">
      
      <section>
        <h2 class="section-title">1. Info Segnalazione</h2>
        <div class="row">
          <div class="radio-group">
            <label v-for="option in idOptions" :key="option.id" class="radio-label">
              <input 
                type="radio" 
                name="tipoSegnalazione" 
                :value="option.id" 
                v-model="formData.tipoIdentificativo"
              >
              {{ option.label }}
            </label>
          </div>
          
          <div class="input-dynamic">
            <transition name="fade">
              <div v-if="formData.tipoIdentificativo">
                <label class="label-small">Inserisci {{ selectedLabel }}:</label>
                <input 
                  type="text" 
                  v-model="formData.codiceIdentificativo" 
                  placeholder="Inserisci il codice..."
                  required
                >
              </div>
            </transition>
          </div>
        </div>
      </section>

      <section>
        <h2 class="section-title">2. Dati utente</h2>
        <div class="grid-2">
          <div class="input-block">
            <label>Nome Cognome / Ragione Sociale</label>
            <input type="text" v-model="formData.nome" required>
          </div>
          <div class="input-block">
            <label>C.A.P. di Destinazione</label>
            <input type="text" v-model="formData.cap" maxlength="5" required>
          </div>
        </div>
      </section>

      <section>
        <h2 class="section-title">3. Dettagli contatto</h2>
        <div class="grid-2">
          <div class="input-block">
            <label>E-Mail</label>
            <input type="email" v-model="formData.email" required>
          </div>
          <div class="input-block">
            <label>Numero di Telefono</label>
            <input type="tel" v-model="formData.telefono" required>
          </div>
        </div>
      </section>

      <section>
        <h2 class="section-title">4. Dettaglio segnalazione</h2>
        <div class="input-block">
          <label>Motivo della segnalazione</label>
          <select v-model="formData.motivo" required>
            <option value="" disabled selected>Seleziona un'opzione</option>
            <option value="ritardo">Spedizione in ritardo</option>
            <option value="danneggiato">Pacco arrivato danneggiato</option>
            <option value="mancante">Contenuto mancante o parziale</option>
            <option value="indirizzo">Problemi con l'indirizzo di consegna</option>
          </select>
        </div>
      </section>

      <section>
        <h2 class="section-title">5. Informazioni aggiuntive</h2>
        <div class="input-block">
          <label>Descrizione (max 1000 caratteri)</label>
          <textarea 
            v-model="formData.descrizione" 
            maxlength="1000" 
            rows="5" 
            placeholder="Descrivi dettagliatamente il problema..."
          ></textarea>
          <small class="char-count">{{ formData.descrizione.length }} / 1000</small>
        </div>
        
        <div class="input-block">
          <label>Allegati (massimo 5 file)</label>
          <input 
            type="file" 
            multiple 
            @change="handleFiles" 
            accept="image/*,application/pdf"
          >
          <div v-if="formData.fileCount > 0" class="file-info">
            File selezionati: {{ formData.fileCount }} / 5
          </div>
        </div>
      </section>

      <section class="privacy-box">
        <label class="checkbox-label">
          <input type="checkbox" v-model="formData.privacy" required>
          <span>Ho preso visione dell'<strong>informativa sulla privacy</strong> e acconsento al trattamento dei dati.</span>
        </label>
      </section>

      <div class="actions">
        <button type="button" class="btn-cancel" @click="resetForm">Annulla</button>
        <button type="submit" class="btn-submit">Invia Segnalazione</button>
      </div>

    </form>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue';

// Opzioni per il punto 1
const idOptions = [
  { id: 'spedizione', label: 'Numero Spedizione' },
  { id: 'brtcode', label: 'Brtcode' },
  { id: 'ritiro', label: 'Num Prenotazione Ritiro' },
  { id: 'mittente', label: 'Rif Mittente' }
];

// Stato del modulo
const formData = reactive({
  tipoIdentificativo: '',
  codiceIdentificativo: '',
  nome: '',
  cap: '',
  email: '',
  telefono: '',
  motivo: '',
  descrizione: '',
  fileCount: 0,
  privacy: false
});

// Calcola l'etichetta dinamica basata sulla scelta radio
const selectedLabel = computed(() => {
  const option = idOptions.find(o => o.id === formData.tipoIdentificativo);
  return option ? option.label : '';
});

// Gestione file (limite 5)
const handleFiles = (event) => {
  const files = event.target.files;
  if (files.length > 5) {
    alert("Puoi caricare al massimo 5 file.");
    event.target.value = ""; // Reset
    formData.fileCount = 0;
  } else {
    formData.fileCount = files.length;
  }
};

// Funzione Invia
const handleSubmit = () => {
  console.log("Dati inviati:", JSON.parse(JSON.stringify(formData)));
  alert("Segnalazione inviata con successo (controlla la console per i dati)!");
};

// Funzione Annulla
const resetForm = () => {
  if (confirm("Sei sicuro di voler annullare? Tutti i dati inseriti andranno persi.")) {
    Object.assign(formData, {
      tipoIdentificativo: '',
      codiceIdentificativo: '',
      nome: '',
      cap: '',
      email: '',
      telefono: '',
      motivo: '',
      descrizione: '',
      fileCount: 0,
      privacy: false
    });
  }
};
</script>

<style scoped>
/* Reset e Base */
.container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 2rem;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: #ffffff;
  color: #333;
  line-height: 1.6;
}

header {
  border-bottom: 2px solid #f0f0f0;
  margin-bottom: 2rem;
  padding-bottom: 1rem;
}

h1 {
  color: #cc0000; /* Rosso Bartolini style */
  margin-bottom: 0.5rem;
}

/* Titoli Sezioni */
.section-title {
  color: #cc0000;
  font-size: 1.25rem;
  text-transform: uppercase;
  margin-top: 2rem;
  margin-bottom: 1rem;
  border-bottom: 1px solid #eee;
  padding-bottom: 0.5rem;
}

/* Layout Form */
section {
  margin-bottom: 2.5rem;
}

.row {
  display: flex;
  gap: 2rem;
  align-items: flex-start;
  flex-wrap: wrap;
}

.grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

@media (max-width: 600px) {
  .grid-2 { grid-template-columns: 1fr; }
}

/* Campi Input */
.input-block {
  margin-bottom: 1rem;
}

label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.5rem;
  font-size: 0.9rem;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  width: 100%;
  padding: 0.8rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  box-sizing: border-box;
}

input:focus, select:focus, textarea:focus {
  outline: none;
  border-color: #cc0000;
  box-shadow: 0 0 0 2px rgba(204, 0, 0, 0.1);
}

/* Radio Buttons Custom */
.radio-group {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  min-width: 200px;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  font-weight: normal;
}

.input-dynamic {
  flex: 1;
  min-width: 250px;
}

.label-small {
  font-size: 0.8rem;
  color: #666;
}

/* Utility */
.char-count {
  display: block;
  text-align: right;
  font-size: 0.75rem;
  color: #888;
}

.file-info {
  margin-top: 0.5rem;
  font-size: 0.85rem;
  color: #28a745;
}

.privacy-box {
  background: #f9f9f9;
  padding: 1rem;
  border-radius: 4px;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-weight: normal;
  cursor: pointer;
}

/* Pulsanti */
.actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 2rem;
}

button {
  padding: 0.8rem 2rem;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s;
  border: none;
}

.btn-submit {
  background-color: #cc0000;
  color: white;
}

.btn-submit:hover {
  background-color: #a30000;
}

.btn-cancel {
  background-color: #eee;
  color: #333;
}

.btn-cancel:hover {
  background-color: #ddd;
}

/* Animazione */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>