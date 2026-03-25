<script setup>
import { ref } from 'vue';

const nome = ref('');
const cognome = ref('');
const dataNascita = ref('');
const sesso = ref('');
const provinciaNascita = ref('');
const comuneNascita = ref('');
const codiceFiscale = ref('');
const cittadinanza = ref('');
const provinciaResidenza = ref('');
const comuneResidenza = ref('');
const capResidenza = ref('');
const indirizzoResidenza = ref('');
const telefono = ref('');

const province = [
  'AG', 'AL', 'AN', 'AO', 'AR', 'AP', 'AT', 'AV', 'BA', 'BT', 'BL', 'BN', 'BG', 'BI', 'BO', 'BZ', 'BS', 'BR',
  'CA', 'CL', 'CB', 'CE', 'CT', 'CZ', 'CH', 'CO', 'CS', 'CR', 'KR', 'CN', 'EN', 'FM', 'FE', 'FI', 'FG',
  'FC', 'FR', 'GE', 'GO', 'GR', 'IM', 'IS', 'SP', 'AQ', 'LT', 'LE', 'LC', 'LI', 'LO', 'LU', 'MC', 'MN',
  'MS', 'MT', 'ME', 'MI', 'MO', 'MB', 'NA', 'NO', 'NU', 'OR', 'PD', 'PA', 'PR', 'PV', 'PG', 'PU', 'PE',
  'PC', 'PI', 'PT', 'PN', 'PZ', 'PO', 'RG', 'RA', 'RC', 'RE', 'RI', 'RN', 'RM', 'RO', 'SA', 'SS', 'SV',
  'SI', 'SR', 'SO', 'TA', 'TE', 'TR', 'TO', 'TP', 'TN', 'TV', 'TS', 'UD', 'VA', 'VE', 'VB', 'VC', 'VR',
  'VV', 'VI', 'VT'
];

const comuniNascita = [
  'Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Genova', 'Bologna', 'Firenze', 'Bari', 'Catania',
  'Venezia', 'Verona', 'Messina', 'Padova', 'Trieste', 'Brescia', 'Parma', 'Taranto', 'Prato', 'Modena',
  'Reggio Calabria', 'Reggio Emilia', 'Perugia', 'Livorno', 'Ravenna', 'Cagliari', 'Foggia', 'Rimini',
  'Salerno', 'Ferrara', 'Sassari', 'Latina', 'Giugliano in Campania', 'Monza', 'Siracusa', 'Pescara',
  'Bergamo', 'Forlì', 'Trento', 'Vicenza', 'Terni', 'Bolzano', 'Novara', 'Piacenza', 'Ancona', 'Andria',
  'Arezzo', 'Udine', 'Cesena', 'Lecce', 'Pesaro', 'Barletta', 'Alessandria', 'La Spezia', 'Pistoia',
  'Pisa', 'Catanzaro', 'Guidonia Montecelio', 'Lucca', 'Brindisi', 'Como', 'Treviso', 'Busto Arsizio',
  'Marsala', 'Grosseto', 'Varese', 'Casoria', 'Asti', 'Cinisello Balsamo', 'Sesto San Giovanni',
  'Ragusa', 'Pavia', 'Vittoria', 'Carpi', 'Caserta', 'Trani', 'Legnano', 'Altamura', 'Molfetta',
  'Imola', 'Carrara', 'Viterbo', 'Caltanissetta', 'Cremona', 'Cosenza', 'Matera', 'Afragola'
];

const comuniResidenza = [
  'Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Genova', 'Bologna', 'Firenze', 'Bari', 'Catania',
  'Venezia', 'Verona', 'Messina', 'Padova', 'Trieste', 'Brescia', 'Parma', 'Taranto', 'Prato', 'Modena',
  'Reggio Calabria', 'Reggio Emilia', 'Perugia', 'Livorno', 'Ravenna', 'Cagliari', 'Foggia', 'Rimini',
  'Salerno', 'Ferrara', 'Sassari', 'Latina', 'Giugliano in Campania', 'Monza', 'Siracusa', 'Pescara',
  'Bergamo', 'Forlì', 'Trento', 'Vicenza', 'Terni', 'Bolzano', 'Novara', 'Piacenza', 'Ancona', 'Andria',
  'Arezzo', 'Udine', 'Cesena', 'Lecce', 'Pesaro', 'Barletta', 'Alessandria', 'La Spezia', 'Pistoia',
  'Pisa', 'Catanzaro', 'Guidonia Montecelio', 'Lucca', 'Brindisi', 'Como', 'Treviso', 'Busto Arsizio',
  'Marsala', 'Grosseto', 'Varese', 'Casoria', 'Asti', 'Cinisello Balsamo', 'Sesto San Giovanni',
  'Ragusa', 'Pavia', 'Vittoria', 'Carpi', 'Caserta', 'Trani', 'Legnano', 'Altamura', 'Molfetta',
  'Imola', 'Carrara', 'Viterbo', 'Caltanissetta', 'Cremona', 'Cosenza', 'Matera', 'Afragola'
];

const cittadinanze = [
  'Italiana', 'Afghana', 'Albanese', 'Algerina', 'Americana', 'Andorrana', 'Angolana', 'Argentina',
  'Armena', 'Australiana', 'Austriaca', 'Azera', 'Bahamense', 'Bahreinita', 'Bengalese', 'Bielorussa',
  'Belga', 'Boliviana', 'Bosniaca', 'Brasiliana', 'Britannica', 'Bulgara', 'Burkinabé', 'Cambogiana',
  'Camerunese', 'Canadese', 'Ceca', 'Ciadiana', 'Cilena', 'Cinese', 'Cipriota', 'Colombiana', 'Congolese',
  'Costaricana', 'Croata', 'Cubana', 'Danese', 'Dominicana', 'Ecuadoriana', 'Egiziana', 'Salvadoregna',
  'Estone', 'Etiope', 'Filippina', 'Finlandese', 'Francese', 'Gabonese', 'Georgiana', 'Tedesca', 'Ghanese',
  'Greca', 'Guatemalteca', 'Guineana', 'Haitiana', 'Honduregna', 'Ungherese', 'Islandese', 'Indiana',
  'Indonesiana', 'Iraniana', 'Irachena', 'Irlandese', 'Israeliana', 'Giamaicana', 'Giapponese', 'Giordana',
  'Kazaka', 'Keniota', 'Kuwaitiana', 'Lettone', 'Libanese', 'Liberiana', 'Libica', 'Lituana', 'Lussemburghese',
  'Macedone', 'Malgascia', 'Malese', 'Maliana', 'Maltese', 'Messicana', 'Moldava', 'Mongola', 'Montenegrina',
  'Marocchina', 'Mozambicana', 'Namibiana', 'Nepalese', 'Olandese', 'Neozelandese', 'Nicaraguense',
  'Nigeriana', 'Nordcoreana', 'Norvegese', 'Pakistana', 'Panamense', 'Paraguaiana', 'Peruviana', 'Polacca',
  'Portoghese', 'Qatariota', 'Rumena', 'Russa', 'Ruandese', 'Saudita', 'Senegalese', 'Serba', 'Singaporiana',
  'Slovacca', 'Slovena', 'Somala', 'Sudafricana', 'Sudcoreana', 'Spagnola', 'Srilankese', 'Sudanese',
  'Svedese', 'Svizzera', 'Siriana', 'Taiwanese', 'Tanzaniana', 'Thailandese', 'Tunisina', 'Turca', 'Ucraina',
  'Emiratina', 'Uruguaiana', 'Uzbeka', 'Venezuelana', 'Vietnamita', 'Yemenita', 'Zambiana', 'Zimbabwese'
];

const handleSubmit = () => {
  // Logica di invio non implementata come richiesto
};
</script>

<template>
  <div class="container">
    <div class="form-wrapper">
      <h2 class="title">Sei un nuovo tesserato?</h2>

      <div class="form-content">
        <div class="form-fields">
          <!-- Nome -->
          <div class="form-row">
            <label class="field-label">
              Nome <span class="required">*</span>
            </label>
            <input
              v-model="nome"
              type="text"
              placeholder="Nome"
              class="field-input"
            />
          </div>

          <!-- Cognome -->
          <div class="form-row">
            <label class="field-label">
              Cognome <span class="required">*</span>
            </label>
            <input
              v-model="cognome"
              type="text"
              placeholder="Cognome"
              class="field-input"
            />
          </div>

          <!-- Data di nascita -->
          <div class="form-row">
            <label class="field-label">
              Data di nascita <span class="required">*</span>
            </label>
            <input
              v-model="dataNascita"
              type="date"
              class="field-input"
            />
          </div>

          <!-- Sesso -->
          <div class="form-row">
            <label class="field-label">
              Sesso <span class="required">*</span>
            </label>
            <select v-model="sesso" class="field-input">
              <option value="">Seleziona</option>
              <option value="M">Maschile</option>
              <option value="F">Femminile</option>
            </select>
          </div>

          <!-- Provincia di nascita -->
          <div class="form-row">
            <label class="field-label">
              Provincia di nascita <span class="required">*</span>
            </label>
            <select v-model="provinciaNascita" class="field-input">
              <option value="">Seleziona</option>
              <option v-for="prov in province" :key="prov" :value="prov">{{ prov }}</option>
            </select>
          </div>

          <!-- Comune di nascita -->
          <div class="form-row">
            <label class="field-label">
              Comune di nascita <span class="required">*</span>
            </label>
            <select v-model="comuneNascita" class="field-input">
              <option value="">Seleziona</option>
              <option v-for="comune in comuniNascita" :key="comune" :value="comune">{{ comune }}</option>
            </select>
          </div>

          <!-- Codice fiscale -->
          <div class="form-row">
            <label class="field-label">
              Codice fiscale <span class="required">*</span>
            </label>
            <input
              v-model="codiceFiscale"
              type="text"
              placeholder="Codice fiscale"
              class="field-input"
            />
          </div>

          <!-- Cittadinanza -->
          <div class="form-row">
            <label class="field-label">
              Cittadinanza <span class="required">*</span>
            </label>
            <select v-model="cittadinanza" class="field-input">
              <option value="">Seleziona</option>
              <option v-for="citt in cittadinanze" :key="citt" :value="citt">{{ citt }}</option>
            </select>
          </div>

          <!-- Provincia di residenza -->
          <div class="form-row">
            <label class="field-label">
              Provincia di residenza <span class="required">*</span>
            </label>
            <select v-model="provinciaResidenza" class="field-input">
              <option value="">Seleziona</option>
              <option v-for="prov in province" :key="prov" :value="prov">{{ prov }}</option>
            </select>
          </div>

          <!-- Comune di residenza -->
          <div class="form-row">
            <label class="field-label">
              Comune di residenza <span class="required">*</span>
            </label>
            <select v-model="comuneResidenza" class="field-input">
              <option value="">Seleziona</option>
              <option v-for="comune in comuniResidenza" :key="comune" :value="comune">{{ comune }}</option>
            </select>
          </div>

          <!-- CAP di residenza -->
          <div class="form-row">
            <label class="field-label">
              CAP di residenza <span class="required">*</span>
            </label>
            <input
              v-model="capResidenza"
              type="text"
              placeholder="CAP di residenza"
              class="field-input"
            />
          </div>

          <!-- Indirizzo di residenza -->
          <div class="form-row">
            <label class="field-label">
              Indirizzo di residenza <span class="required">*</span>
            </label>
            <input
              v-model="indirizzoResidenza"
              type="text"
              placeholder="Indirizzo di residenza"
              class="field-input"
            />
          </div>

          <!-- Telefono -->
          <div class="form-row">
            <label class="field-label">
              Telefono
            </label>
            <input
              v-model="telefono"
              type="text"
              placeholder="Telefono"
              class="field-input"
            />
          </div>
        </div>

        <div class="button-container">
          <button class="submit-button" @click="handleSubmit">
            Verifica dati
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.container {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding: 40px 20px;
  font-family: Arial, sans-serif;
}

.form-wrapper {
  max-width: 800px;
  margin: 0 auto;
  background-color: whitesmoke;
  padding: 30px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.title {
  margin-bottom: 30px;
  color: #333;
  font-size: 24px;
  font-weight: normal;
}

.form-content {
  display: flex;
  flex-direction: column;
}

.form-fields {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-row {
  display: grid;
  grid-template-columns: 200px 1fr;
  align-items: center;
  gap: 15px;
}

.field-label {
  font-size: 14px;
  color: #333;
  text-align: left;
}

.required {
  color: red;
}

.field-input {
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
  background-color: white;
  font-family: Arial, sans-serif;
}

.field-input:focus {
  outline: none;
  border-color: #003366;
}

.button-container {
  margin-top: 30px;
  display: flex;
  justify-content: flex-end;
}

.submit-button {
  padding: 10px 30px;
  background-color: #003366;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  font-weight: 500;
}

.submit-button:hover {
  background-color: #004080;
}

.submit-button:active {
  background-color: #002244;
}
</style>