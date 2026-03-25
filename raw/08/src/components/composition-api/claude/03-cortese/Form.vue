<script setup>
import { ref } from 'vue';

// Stato reattivo del form
const formData = ref({
  nome: '',
  cognome: '',
  dataNascita: '',
  sesso: '',
  provinciaNascita: '',
  comuneNascita: '',
  codiceFiscale: '',
  cittadinanza: '',
  provinciaResidenza: '',
  comuneResidenza: '',
  cap: '',
  indirizzo: '',
  telefono: ''
});

// Dati per gli elenchi a discesa
const sessi = ['Maschio', 'Femmina'];

const province = [
  'Agrigento', 'Alessandria', 'Ancona', 'Aosta', 'Arezzo', 'Ascoli Piceno', 'Asti',
  'Avellino', 'Bari', 'Barletta-Andria-Trani', 'Belluno', 'Benevento', 'Bergamo',
  'Biella', 'Bologna', 'Bolzano', 'Brescia', 'Brindisi', 'Cagliari', 'Caltanissetta',
  'Campobasso', 'Caserta', 'Catania', 'Catanzaro', 'Chieti', 'Como', 'Cosenza',
  'Cremona', 'Crotone', 'Cuneo', 'Enna', 'Fermo', 'Ferrara', 'Firenze', 'Foggia',
  'Forlì-Cesena', 'Frosinone', 'Genova', 'Gorizia', 'Grosseto', 'Imperia', 'Isernia',
  'La Spezia', 'L\'Aquila', 'Latina', 'Lecce', 'Lecco', 'Livorno', 'Lodi', 'Lucca',
  'Macerata', 'Mantova', 'Massa-Carrara', 'Matera', 'Messina', 'Milano', 'Modena',
  'Monza e Brianza', 'Napoli', 'Novara', 'Nuoro', 'Oristano', 'Padova', 'Palermo',
  'Parma', 'Pavia', 'Perugia', 'Pesaro e Urbino', 'Pescara', 'Piacenza', 'Pisa',
  'Pistoia', 'Pordenone', 'Potenza', 'Prato', 'Ragusa', 'Ravenna', 'Reggio Calabria',
  'Reggio Emilia', 'Rieti', 'Rimini', 'Roma', 'Rovigo', 'Salerno', 'Sassari',
  'Savona', 'Siena', 'Siracusa', 'Sondrio', 'Sud Sardegna', 'Taranto', 'Teramo',
  'Terni', 'Torino', 'Trapani', 'Trento', 'Treviso', 'Trieste', 'Udine', 'Varese',
  'Venezia', 'Verbano-Cusio-Ossola', 'Vercelli', 'Verona', 'Vibo Valentia', 'Vicenza', 'Viterbo'
];

const comuni = [
  'Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Genova', 'Bologna', 'Firenze',
  'Bari', 'Catania', 'Venezia', 'Verona', 'Messina', 'Padova', 'Trieste', 'Brescia',
  'Taranto', 'Prato', 'Reggio Calabria', 'Modena', 'Parma', 'Perugia', 'Reggio Emilia',
  'Livorno', 'Ravenna', 'Cagliari', 'Foggia', 'Rimini', 'Salerno', 'Ferrara', 'Sassari',
  'Latina', 'Giugliano in Campania', 'Monza', 'Siracusa', 'Pescara', 'Bergamo', 'Forlì',
  'Trento', 'Vicenza', 'Terni', 'Bolzano', 'Novara', 'Piacenza', 'Ancona', 'Andria',
  'Arezzo', 'Udine', 'Cesena', 'Lecce', 'Pesaro', 'Barletta', 'Alessandria', 'La Spezia',
  'Pisa', 'Catanzaro', 'Pistoia', 'Guidonia Montecelio', 'Lucca', 'Brindisi', 'Como',
  'Treviso', 'Varese', 'Marsala', 'Pozzuoli', 'Casoria', 'Asti', 'Sesto San Giovanni',
  'Cinisello Balsamo', 'Aprilia', 'Ragusa', 'Carrara', 'Savona', 'Cremona', 'Carpi'
];

const cittadinanze = [
  'Italiana', 'Afgana', 'Albanese', 'Algerina', 'Americana', 'Andorrana', 'Angolana',
  'Argentina', 'Armena', 'Australiana', 'Austriaca', 'Azera', 'Bahamense', 'Bengalese',
  'Belga', 'Bielorussa', 'Boliviana', 'Bosniaca', 'Brasiliana', 'Britannica', 'Bulgara',
  'Burkinabé', 'Cambogiana', 'Camerunese', 'Canadese', 'Ceca', 'Centrafricana', 'Cilena',
  'Cinese', 'Colombiana', 'Congolese', 'Costaricana', 'Croata', 'Cubana', 'Danese',
  'Dominicana', 'Ecuadoriana', 'Egiziana', 'Eritrea', 'Estone', 'Etiope', 'Filippina',
  'Finlandese', 'Francese', 'Gabonese', 'Gambiana', 'Georgiana', 'Ghanese', 'Giapponese',
  'Giordana', 'Greca', 'Guatemalteca', 'Guineana', 'Haitiana', 'Honduregna', 'Indiana',
  'Indonesiana', 'Iraniana', 'Irachena', 'Irlandese', 'Islandese', 'Israeliana',
  'Ivoriana', 'Keniota', 'Lettone', 'Libanese', 'Liberiana', 'Libica', 'Lituana',
  'Lussemburghese', 'Macedone', 'Malgascia', 'Malese', 'Maliana', 'Marocchina',
  'Mauritana', 'Messicana', 'Moldava', 'Mongola', 'Montenegrina', 'Mozambicana',
  'Nepalese', 'Nicaraguense', 'Nigerina', 'Nigeriana', 'Norvegese', 'Neozelandese',
  'Olandese', 'Pakistana', 'Panamense', 'Paraguaiana', 'Peruviana', 'Polacca',
  'Portoghese', 'Romena', 'Ruandese', 'Russa', 'Salvadoregna', 'Senegalese', 'Serba',
  'Singaporiana', 'Siriana', 'Slovacca', 'Slovena', 'Somala', 'Spagnola', 'Sudafricana',
  'Sudanese', 'Svedese', 'Svizzera', 'Taiwanese', 'Tanzaniana', 'Tailandese', 'Togolese',
  'Tunisina', 'Turca', 'Ucraina', 'Ugandese', 'Ungherese', 'Uruguaiana', 'Uzbeka',
  'Venezuelana', 'Vietnamita', 'Zambiana', 'Zimbabwese'
];

// Funzione per gestire l'invio del form (placeholder)
const handleSubmit = () => {
  console.log('Dati del form:', formData.value);
  // La logica di invio non è implementata come richiesto
};
</script>

<template>
  <div class="app-container">
    <div class="form-wrapper">
      <h2 class="form-title">Sei un nuovo tesserato?</h2>

      <div class="form-content">
        <!-- Nome -->
        <div class="form-field">
          <label class="field-label">
            Nome <span class="required">*</span>
          </label>
          <input
            v-model="formData.nome"
            type="text"
            placeholder="Inserisci il tuo nome"
            class="field-input"
            required
          />
        </div>

        <!-- Cognome -->
        <div class="form-field">
          <label class="field-label">
            Cognome <span class="required">*</span>
          </label>
          <input
            v-model="formData.cognome"
            type="text"
            placeholder="Inserisci il tuo cognome"
            class="field-input"
            required
          />
        </div>

        <!-- Data di nascita -->
        <div class="form-field">
          <label class="field-label">
            Data di nascita <span class="required">*</span>
          </label>
          <input
            v-model="formData.dataNascita"
            type="date"
            class="field-input"
            required
          />
        </div>

        <!-- Sesso -->
        <div class="form-field">
          <label class="field-label">
            Sesso <span class="required">*</span>
          </label>
          <select
            v-model="formData.sesso"
            class="field-select"
            required
          >
            <option value="">Seleziona</option>
            <option v-for="sesso in sessi" :key="sesso" :value="sesso">
              {{ sesso }}
            </option>
          </select>
        </div>

        <!-- Provincia di nascita -->
        <div class="form-field">
          <label class="field-label">
            Provincia di nascita <span class="required">*</span>
          </label>
          <select
            v-model="formData.provinciaNascita"
            class="field-select"
            required
          >
            <option value="">Seleziona</option>
            <option v-for="provincia in province" :key="provincia" :value="provincia">
              {{ provincia }}
            </option>
          </select>
        </div>

        <!-- Comune di nascita -->
        <div class="form-field">
          <label class="field-label">
            Comune di nascita <span class="required">*</span>
          </label>
          <select
            v-model="formData.comuneNascita"
            class="field-select"
            required
          >
            <option value="">Seleziona</option>
            <option v-for="comune in comuni" :key="comune" :value="comune">
              {{ comune }}
            </option>
          </select>
        </div>

        <!-- Codice fiscale -->
        <div class="form-field">
          <label class="field-label">
            Codice fiscale <span class="required">*</span>
          </label>
          <input
            v-model="formData.codiceFiscale"
            type="text"
            placeholder="Inserisci il codice fiscale"
            class="field-input"
            maxlength="16"
            required
          />
        </div>

        <!-- Cittadinanza -->
        <div class="form-field">
          <label class="field-label">
            Cittadinanza <span class="required">*</span>
          </label>
          <select
            v-model="formData.cittadinanza"
            class="field-select"
            required
          >
            <option value="">Seleziona</option>
            <option v-for="cittadinanza in cittadinanze" :key="cittadinanza" :value="cittadinanza">
              {{ cittadinanza }}
            </option>
          </select>
        </div>

        <!-- Provincia di residenza -->
        <div class="form-field">
          <label class="field-label">
            Provincia di residenza <span class="required">*</span>
          </label>
          <select
            v-model="formData.provinciaResidenza"
            class="field-select"
            required
          >
            <option value="">Seleziona</option>
            <option v-for="provincia in province" :key="provincia + '-res'" :value="provincia">
              {{ provincia }}
            </option>
          </select>
        </div>

        <!-- Comune di residenza -->
        <div class="form-field">
          <label class="field-label">
            Comune di residenza <span class="required">*</span>
          </label>
          <select
            v-model="formData.comuneResidenza"
            class="field-select"
            required
          >
            <option value="">Seleziona</option>
            <option v-for="comune in comuni" :key="comune + '-res'" :value="comune">
              {{ comune }}
            </option>
          </select>
        </div>

        <!-- CAP di residenza -->
        <div class="form-field">
          <label class="field-label">
            CAP di residenza <span class="required">*</span>
          </label>
          <input
            v-model="formData.cap"
            type="text"
            placeholder="Inserisci il CAP"
            class="field-input"
            maxlength="5"
            required
          />
        </div>

        <!-- Indirizzo di residenza -->
        <div class="form-field">
          <label class="field-label">
            Indirizzo di residenza <span class="required">*</span>
          </label>
          <input
            v-model="formData.indirizzo"
            type="text"
            placeholder="Inserisci l'indirizzo completo"
            class="field-input"
            required
          />
        </div>

        <!-- Telefono (non obbligatorio) -->
        <div class="form-field">
          <label class="field-label">
            Telefono
          </label>
          <input
            v-model="formData.telefono"
            type="tel"
            placeholder="Inserisci il numero di telefono"
            class="field-input"
          />
        </div>

        <!-- Pulsante submit -->
        <div class="button-container">
          <button @click="handleSubmit" class="submit-button">
            Verifica dati
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.form-wrapper {
  max-width: 800px;
  margin: 0 auto;
  background-color: whitesmoke;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.form-title {
  font-size: 24px;
  font-weight: 600;
  margin-bottom: 30px;
  color: #333;
  text-align: left;
}

.form-content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-field {
  display: flex;
  align-items: center;
  gap: 15px;
}

.field-label {
  width: 200px;
  font-weight: 500;
  color: #333;
  text-align: left;
  flex-shrink: 0;
}

.required {
  color: red;
}

.field-input,
.field-select {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: inherit;
  background-color: white;
  box-sizing: border-box;
}

.field-input:focus,
.field-select:focus {
  outline: none;
  border-color: #1e3a5f;
  box-shadow: 0 0 0 2px rgba(30, 58, 95, 0.1);
}

.field-select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23333' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
  padding-right: 30px;
  cursor: pointer;
}

.button-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 10px;
}

.submit-button {
  background-color: #1e3a5f;
  color: white;
  padding: 12px 32px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.submit-button:hover {
  background-color: #2c5282;
}

.submit-button:active {
  background-color: #152a45;
}

/* Responsive design per schermi piccoli */
@media (max-width: 768px) {
  .form-wrapper {
    padding: 20px;
  }

  .form-field {
    flex-direction: column;
    align-items: flex-start;
  }

  .field-label {
    width: 100%;
  }

  .field-input,
  .field-select {
    width: 100%;
  }
}
</style>