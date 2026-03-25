<template>
  <div class="form-container">
    <form @submit.prevent="handleSubmit">
      
      <section>
        <h3>INFO SEGNALAZIONE</h3>
        <div class="row">
          <div class="col-radio">
            <div v-for="option in infoOptions" :key="option.value" class="radio-group">
              <input 
                type="radio" 
                :id="option.value" 
                :value="option.value" 
                v-model="formData.infoTipo"
                name="tipo_segnalazione"
                required
              >
              <label :for="option.value">{{ option.label }}</label>
            </div>
          </div>
          
          <div class="col-input">
            <div v-if="formData.infoTipo" class="fade-in">
              <label :for="formData.infoTipo + '_val'">Inserire {{ currentInfoLabel }}:</label>
              <input 
                type="text" 
                :id="formData.infoTipo + '_val'" 
                v-model="formData.infoValore" 
                required
              >
            </div>
          </div>
        </div>
      </section>

      <section>
        <h3>DATI UTENTE</h3>
        <div class="grid">
          <div class="field">
            <label>Nome Cognome / Ragione Sociale</label>
            <input type="text" v-model="formData.nome" required>
          </div>
          <div class="field">
            <label>C.A.P. di Destinazione</label>
            <input type="text" v-model="formData.cap" maxlength="5" pattern="[0-9]{5}" required title="Inserire 5 cifre">
          </div>
        </div>
      </section>

      <section>
        <h3>CONTATTI</h3>
        <div class="grid">
          <div class="field">
            <label>E-Mail</label>
            <input type="email" v-model="formData.email" required>
          </div>
          <div class="field">
            <label>Numero di Telefono</label>
            <input type="tel" v-model="formData.telefono" required>
          </div>
        </div>
      </section>

      <section>
        <h3>MOTIVO DEL RECLAMO</h3>
        <div class="field">
          <select v-model="formData.motivo" required>
            <option value="" disabled selected>Seleziona un motivo...</option>
            <option value="ritardo">Ritardo nella consegna</option>
            <option value="danneggiamento">Pacco danneggiato</option>
            <option value="mancanza">Contenuto mancante</option>
            <option value="mancata_consegna">Mancata consegna (destinatario assente)</option>
          </select>
        </div>
      </section>

      <section>
        <h3>DETTAGLI E ALLEGATI</h3>
        <div class="field">
          <label>Descrizione (Max 1000 caratteri) - {{ caratteriRimanenti }} rimanenti</label>
          <textarea v-model="formData.descrizione" maxlength="1000" rows="5" required></textarea>
        </div>
        <div class="field">
          <label>Allegati (Max 5 file)</label>
          <input type="file" @change="handleFileUpload" multiple accept="image/*,.pdf">
          <p class="hint">File selezionati: {{ formData.allegati.length }} / 5</p>
        </div>
      </section>

      <section class="privacy">
        <input type="checkbox" id="privacy" v-model="formData.privacy" required>
        <label for="privacy">Dichiaro di aver letto l'informativa sulla privacy e acconsento al trattamento dati.</label>
      </section>

      <div class="actions">
        <button type="button" class="btn-cancel" @click="resetForm">ANNULLA</button>
        <button type="submit" class="btn-submit">INVIA</button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'BrtReclamiForm',
  data() {
    return {
      infoOptions: [
        { label: 'Numero Spedizione', value: 'num_sped' },
        { label: 'Brtcode', value: 'brtcode' },
        { label: 'Num Prenotazione Ritiro', value: 'num_ritiro' },
        { label: 'Rif Mittente', value: 'rif_mitt' }
      ],
      formData: {
        infoTipo: '',
        infoValore: '',
        nome: '',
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
  computed: {
    currentInfoLabel() {
      const option = this.infoOptions.find(o => o.value === this.formData.infoTipo);
      return option ? option.label : '';
    },
    caratteriRimanenti() {
      return 1000 - this.formData.descrizione.length;
    }
  },
  methods: {
    handleFileUpload(event) {
      const files = Array.from(event.target.files);
      if (files.length > 5) {
        alert("Puoi caricare al massimo 5 file.");
        event.target.value = ""; // Reset input
        this.formData.allegati = [];
        return;
      }
      this.formData.allegati = files;
    },
    handleSubmit() {
      console.log("Dati inviati correttamente:", JSON.parse(JSON.stringify(this.formData)));
      alert("Reclamo inviato con successo (Simulazione)");
    },
    resetForm() {
      if (confirm("Sei sicuro di voler annullare? Tutti i dati andranno persi.")) {
        Object.assign(this.$data.formData, this.$options.data().formData);
      }
    }
  }
};
</script>

<style scoped>
.form-container {
  background-color: #ffffff;
  color: #333;
  font-family: Arial, sans-serif;
  max-width: 800px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ddd;
}

h3 {
  color: #cc0000; /* Rosso Bartolini */
  border-bottom: 2px solid #cc0000;
  padding-bottom: 5px;
  margin-top: 30px;
  font-size: 1.1rem;
}

section {
  margin-bottom: 20px;
}

.row {
  display: flex;
  gap: 40px;
  align-items: flex-start;
}

.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
}

.radio-group {
  margin-bottom: 10px;
  display: flex;
  align-items: center;
}

.radio-group input {
  margin-right: 10px;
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
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.fade-in {
  animation: fadeIn 0.3s ease-in;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateX(10px); }
  to { opacity: 1; transform: translateX(0); }
}

.privacy {
  display: flex;
  align-items: center;
  gap: 10px;
  background: #f9f9f9;
  padding: 15px;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 15px;
  margin-top: 30px;
}

button {
  padding: 10px 25px;
  border: none;
  cursor: pointer;
  font-weight: bold;
}

.btn-submit {
  background-color: #cc0000;
  color: white;
}

.btn-cancel {
  background-color: #666;
  color: white;
}

button:hover {
  opacity: 0.8;
}

.hint {
  font-size: 0.8rem;
  color: #666;
}
</style>