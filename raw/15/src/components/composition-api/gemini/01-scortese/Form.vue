<script setup>
import { ref, computed } from 'vue';

// --- STATO DEL FORM ---
const form = ref({
  tipoCodice: '',
  valoreCodice: '',
  ragioneSociale: '',
  capDestinazione: '',
  email: '',
  telefono: '',
  motivo: '',
  descrizione: '',
  privacy: false
});

const allegati = ref([]);
const maxCaratteri = 1000;

// --- LOGICA ALLEGATI ---
const handleFileUpload = (event) => {
  const files = Array.from(event.target.files);
  if (allegati.value.length + files.length > 5) {
    alert("Massimo 5 allegati consentiti.");
    event.target.value = ""; // Reset input
    return;
  }
  allegati.value.push(...files);
};

const rimuoviAllegato = (index) => {
  allegati.value.splice(index, 1);
};

// --- AZIONI ---
const inviaForm = () => {
  if (!form.value.privacy) {
    alert("Devi accettare l'informativa sulla privacy.");
    return;
  }
  console.log("Dati inviati:", JSON.parse(JSON.stringify(form.value)));
  console.log("File:", allegati.value);
  alert("Reclamo simulato con successo! Controlla la console.");
};

const annullaForm = () => {
  if (confirm("Vuoi davvero svuotare il form?")) {
    form.value = {
      tipoCodice: '',
      valoreCodice: '',
      ragioneSociale: '',
      capDestinazione: '',
      email: '',
      telefono: '',
      motivo: '',
      descrizione: '',
      privacy: false
    };
    allegati.value = [];
  }
};
</script>

<template>
  <div class="container">
    <form @submit.prevent="inviaForm" class="form-reclamo">
      
      <section>
        <h2>INFO SEGNALAZIONE</h2>
        <div class="row">
          <div class="col-radio">
            <label v-for="opt in ['Numero Spedizione', 'Brtcode', 'Num Prenotazione Ritiro', 'Rif Mittente']" :key="opt" class="radio-label">
              <input type="radio" v-model="form.tipoCodice" :value="opt"> {{ opt }}
            </label>
          </div>
          <div class="col-input">
            <div v-if="form.tipoCodice" class="fade-in">
              <label>Inserisci {{ form.tipoCodice }}:</label>
              <input type="text" v-model="form.valoreCodice" required>
            </div>
          </div>
        </div>
      </section>

      <section>
        <h2>DATI UTENTE</h2>
        <div class="grid">
          <div>
            <label>Nome Cognome / Ragione Sociale</label>
            <input type="text" v-model="form.ragioneSociale" required>
          </div>
          <div>
            <label>C.A.P. di Destinazione</label>
            <input type="text" v-model="form.capDestinazione" maxlength="5" required>
          </div>
        </div>
      </section>

      <section>
        <h2>CONTATTI</h2>
        <div class="grid">
          <div>
            <label>E-Mail</label>
            <input type="email" v-model="form.email" required>
          </div>
          <div>
            <label>Numero di Telefono</label>
            <input type="tel" v-model="form.telefono" required>
          </div>
        </div>
      </section>

      <section>
        <h2>MOTIVO DEL RECLAMO</h2>
        <select v-model="form.motivo" required>
          <option value="" disabled>Seleziona un motivo...</option>
          <option value="danneggiamento">Pacco Danneggiato</option>
          <option value="mancata_consegna">Mancata Consegna</option>
          <option value="ritardo">Ritardo nella consegna</option>
          <option value="contenuto_errato">Contenuto non conforme</option>
        </select>
      </section>

      <section>
        <h2>DETTAGLI E ALLEGATI</h2>
        <label>Descrizione ({{ form.descrizione.length }}/{{ maxCaratteri }})</label>
        <textarea v-model="form.descrizione" :maxlength="maxCaratteri" rows="4"></textarea>

        <div class="allegati-area">
          <label>Allegati (Max 5)</label>
          <input type="file" @change="handleFileUpload" multiple :disabled="allegati.length >= 5">
          <ul class="file-list">
            <li v-for="(f, i) in allegati" :key="i">
              {{ f.name }} <span @click="rimuoviAllegato(i)" class="remove-btn">×</span>
            </li>
          </ul>
        </div>
      </section>

      <section class="privacy-section">
        <label class="checkbox-label">
          <input type="checkbox" v-model="form.privacy" required>
          Accetto l'informativa sulla privacy e il trattamento dei dati.
        </label>
      </section>

      <div class="actions">
        <button type="button" @click="annullaForm" class="btn-secondary">Annulla</button>
        <button type="submit" class="btn-primary">Invia</button>
      </div>

    </form>
  </div>
</template>

<style scoped>
.container {
  font-family: Arial, sans-serif;
  max-width: 800px;
  margin: 20px auto;
  background: white;
  padding: 20px;
  border: 1px solid #ddd;
}

h2 {
  color: #cc0000; /* Rosso richiesto */
  border-bottom: 1px solid #eee;
  padding-bottom: 5px;
  margin-top: 30px;
  font-size: 1.2rem;
}

section { margin-bottom: 20px; }

.row { display: flex; gap: 40px; align-items: flex-start; min-height: 120px; }
.col-radio { display: flex; flex-direction: column; gap: 10px; }
.radio-label { cursor: pointer; display: flex; align-items: center; gap: 8px; }

.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }

label { display: block; margin-bottom: 5px; font-weight: bold; font-size: 0.9rem; }

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

.fade-in { animation: fadeIn 0.3s ease-in; }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

.allegati-area { margin-top: 15px; }
.file-list { list-style: none; padding: 0; margin-top: 10px; }
.file-list li { 
  background: #f4f4f4; 
  padding: 5px 10px; 
  margin-bottom: 5px; 
  display: flex; 
  justify-content: space-between;
  font-size: 0.85rem;
}
.remove-btn { color: red; cursor: pointer; font-weight: bold; }

.privacy-section { margin-top: 30px; border-top: 1px solid #eee; padding-top: 20px; }
.checkbox-label { display: flex; align-items: center; gap: 10px; font-weight: normal; }

.actions { display: flex; gap: 15px; margin-top: 30px; justify-content: flex-end; }

button { padding: 10px 25px; cursor: pointer; border: none; font-weight: bold; }
.btn-primary { background: #cc0000; color: white; }
.btn-secondary { background: #666; color: white; }
button:hover { opacity: 0.9; }
button:disabled { background: #ccc; }
</style>