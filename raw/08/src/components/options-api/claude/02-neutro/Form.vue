<template>
  <div class="form-container">
    <h2 class="form-title">Sei un nuovo tesserato?</h2>
    
    <form class="registration-form" @submit.prevent="handleSubmit">
      <div class="form-group">
        <label class="form-label">
          Nome <span class="required">*</span>
        </label>
        <input 
          type="text" 
          v-model="formData.nome" 
          placeholder="Inserisci il nome"
          class="form-input"
          required
        />
      </div>

      <div class="form-group">
        <label class="form-label">
          Cognome <span class="required">*</span>
        </label>
        <input 
          type="text" 
          v-model="formData.cognome" 
          placeholder="Inserisci il cognome"
          class="form-input"
          required
        />
      </div>

      <div class="form-group">
        <label class="form-label">
          Data di nascita <span class="required">*</span>
        </label>
        <input 
          type="date" 
          v-model="formData.dataNascita" 
          class="form-input"
          required
        />
      </div>

      <div class="form-group">
        <label class="form-label">
          Sesso <span class="required">*</span>
        </label>
        <select v-model="formData.sesso" class="form-input" required>
          <option value="" disabled>Seleziona il sesso</option>
          <option value="M">Maschio</option>
          <option value="F">Femmina</option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Provincia di nascita <span class="required">*</span>
        </label>
        <select v-model="formData.provinciaNascita" class="form-input" required>
          <option value="" disabled>Seleziona la provincia</option>
          <option v-for="provincia in province" :key="provincia" :value="provincia">
            {{ provincia }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Comune di nascita <span class="required">*</span>
        </label>
        <select v-model="formData.comuneNascita" class="form-input" required>
          <option value="" disabled>Seleziona il comune</option>
          <option v-for="comune in comuni" :key="comune" :value="comune">
            {{ comune }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Codice fiscale <span class="required">*</span>
        </label>
        <input 
          type="text" 
          v-model="formData.codiceFiscale" 
          placeholder="Inserisci il codice fiscale"
          class="form-input"
          maxlength="16"
          required
        />
      </div>

      <div class="form-group">
        <label class="form-label">
          Cittadinanza <span class="required">*</span>
        </label>
        <select v-model="formData.cittadinanza" class="form-input" required>
          <option value="" disabled>Seleziona la cittadinanza</option>
          <option v-for="paese in paesi" :key="paese" :value="paese">
            {{ paese }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Provincia di residenza <span class="required">*</span>
        </label>
        <select v-model="formData.provinciaResidenza" class="form-input" required>
          <option value="" disabled>Seleziona la provincia</option>
          <option v-for="provincia in province" :key="provincia" :value="provincia">
            {{ provincia }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Comune di residenza <span class="required">*</span>
        </label>
        <select v-model="formData.comuneResidenza" class="form-input" required>
          <option value="" disabled>Seleziona il comune</option>
          <option v-for="comune in comuni" :key="comune" :value="comune">
            {{ comune }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          CAP di residenza <span class="required">*</span>
        </label>
        <input 
          type="text" 
          v-model="formData.cap" 
          placeholder="Inserisci il CAP"
          class="form-input"
          maxlength="5"
          required
        />
      </div>

      <div class="form-group">
        <label class="form-label">
          Indirizzo di residenza <span class="required">*</span>
        </label>
        <input 
          type="text" 
          v-model="formData.indirizzo" 
          placeholder="Inserisci l'indirizzo"
          class="form-input"
          required
        />
      </div>

      <div class="form-group">
        <label class="form-label">
          Telefono
        </label>
        <input 
          type="tel" 
          v-model="formData.telefono" 
          placeholder="Inserisci il telefono"
          class="form-input"
        />
      </div>

      <div class="form-actions">
        <button type="submit" class="submit-button">
          Verifica dati
        </button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'RegistrationForm',
  data() {
    return {
      formData: {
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
      },
      province: [
        'AG - Agrigento', 'AL - Alessandria', 'AN - Ancona', 'AO - Aosta', 
        'AP - Ascoli Piceno', 'AQ - L\'Aquila', 'AR - Arezzo', 'AT - Asti',
        'AV - Avellino', 'BA - Bari', 'BG - Bergamo', 'BI - Biella',
        'BL - Belluno', 'BN - Benevento', 'BO - Bologna', 'BR - Brindisi',
        'BS - Brescia', 'BT - Barletta-Andria-Trani', 'BZ - Bolzano', 'CA - Cagliari',
        'CB - Campobasso', 'CE - Caserta', 'CH - Chieti', 'CL - Caltanissetta',
        'CN - Cuneo', 'CO - Como', 'CR - Cremona', 'CS - Cosenza',
        'CT - Catania', 'CZ - Catanzaro', 'EN - Enna', 'FC - Forlì-Cesena',
        'FE - Ferrara', 'FG - Foggia', 'FI - Firenze', 'FM - Fermo',
        'FR - Frosinone', 'GE - Genova', 'GO - Gorizia', 'GR - Grosseto',
        'IM - Imperia', 'IS - Isernia', 'KR - Crotone', 'LC - Lecco',
        'LE - Lecce', 'LI - Livorno', 'LO - Lodi', 'LT - Latina',
        'LU - Lucca', 'MB - Monza e Brianza', 'MC - Macerata', 'ME - Messina',
        'MI - Milano', 'MN - Mantova', 'MO - Modena', 'MS - Massa-Carrara',
        'MT - Matera', 'NA - Napoli', 'NO - Novara', 'NU - Nuoro',
        'OR - Oristano', 'PA - Palermo', 'PC - Piacenza', 'PD - Padova',
        'PE - Pescara', 'PG - Perugia', 'PI - Pisa', 'PN - Pordenone',
        'PO - Prato', 'PR - Parma', 'PT - Pistoia', 'PU - Pesaro e Urbino',
        'PV - Pavia', 'PZ - Potenza', 'RA - Ravenna', 'RC - Reggio Calabria',
        'RE - Reggio Emilia', 'RG - Ragusa', 'RI - Rieti', 'RM - Roma',
        'RN - Rimini', 'RO - Rovigo', 'SA - Salerno', 'SI - Siena',
        'SO - Sondrio', 'SP - La Spezia', 'SR - Siracusa', 'SS - Sassari',
        'SU - Sud Sardegna', 'SV - Savona', 'TA - Taranto', 'TE - Teramo',
        'TN - Trento', 'TO - Torino', 'TP - Trapani', 'TR - Terni',
        'TS - Trieste', 'TV - Treviso', 'UD - Udine', 'VA - Varese',
        'VB - Verbano-Cusio-Ossola', 'VC - Vercelli', 'VE - Venezia', 'VI - Vicenza',
        'VR - Verona', 'VT - Viterbo', 'VV - Vibo Valentia'
      ],
      comuni: [
        'Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Genova', 'Bologna',
        'Firenze', 'Bari', 'Catania', 'Venezia', 'Verona', 'Messina', 'Padova',
        'Trieste', 'Brescia', 'Parma', 'Taranto', 'Prato', 'Modena', 'Reggio Calabria',
        'Reggio Emilia', 'Perugia', 'Livorno', 'Ravenna', 'Cagliari', 'Foggia',
        'Rimini', 'Salerno', 'Ferrara', 'Sassari', 'Monza', 'Latina', 'Giugliano in Campania',
        'Bergamo', 'Forlì', 'Trento', 'Vicenza', 'Terni', 'Bolzano', 'Novara',
        'Piacenza', 'Ancona', 'Andria', 'Arezzo', 'Udine', 'Cesena', 'Lecce',
        'Pesaro', 'Barletta', 'Alessandria', 'La Spezia', 'Pistoia', 'Pisa',
        'Guidonia Montecelio', 'Catanzaro', 'Lucca', 'Brindisi', 'Como', 'Treviso'
      ],
      paesi: [
        'Italia', 'Afghanistan', 'Albania', 'Algeria', 'Andorra', 'Angola', 'Argentina',
        'Armenia', 'Australia', 'Austria', 'Azerbaigian', 'Bahamas', 'Bahrein',
        'Bangladesh', 'Barbados', 'Belgio', 'Belize', 'Benin', 'Bielorussia',
        'Bolivia', 'Bosnia ed Erzegovina', 'Botswana', 'Brasile', 'Brunei', 'Bulgaria',
        'Burkina Faso', 'Burundi', 'Cambogia', 'Camerun', 'Canada', 'Ciad', 'Cile',
        'Cina', 'Cipro', 'Colombia', 'Comore', 'Congo', 'Corea del Nord', 'Corea del Sud',
        'Costa Rica', 'Costa d\'Avorio', 'Croazia', 'Cuba', 'Danimarca', 'Dominica',
        'Ecuador', 'Egitto', 'El Salvador', 'Emirati Arabi Uniti', 'Eritrea', 'Estonia',
        'Etiopia', 'Figi', 'Filippine', 'Finlandia', 'Francia', 'Gabon', 'Gambia',
        'Georgia', 'Germania', 'Ghana', 'Giamaica', 'Giappone', 'Gibuti', 'Giordania',
        'Grecia', 'Grenada', 'Guatemala', 'Guinea', 'Guinea-Bissau', 'Guinea Equatoriale',
        'Guyana', 'Haiti', 'Honduras', 'India', 'Indonesia', 'Iran', 'Iraq', 'Irlanda',
        'Islanda', 'Israele', 'Kazakistan', 'Kenya', 'Kirghizistan', 'Kiribati', 'Kuwait',
        'Laos', 'Lesotho', 'Lettonia', 'Libano', 'Liberia', 'Libia', 'Liechtenstein',
        'Lituania', 'Lussemburgo', 'Macedonia del Nord', 'Madagascar', 'Malawi', 'Malaysia',
        'Maldive', 'Mali', 'Malta', 'Marocco', 'Mauritania', 'Mauritius', 'Messico',
        'Micronesia', 'Moldavia', 'Monaco', 'Mongolia', 'Montenegro', 'Mozambico',
        'Myanmar', 'Namibia', 'Nauru', 'Nepal', 'Nicaragua', 'Niger', 'Nigeria',
        'Norvegia', 'Nuova Zelanda', 'Oman', 'Paesi Bassi', 'Pakistan', 'Palau',
        'Panama', 'Papua Nuova Guinea', 'Paraguay', 'Perù', 'Polonia', 'Portogallo',
        'Qatar', 'Regno Unito', 'Repubblica Ceca', 'Repubblica Centrafricana',
        'Repubblica Democratica del Congo', 'Repubblica Dominicana', 'Romania', 'Ruanda',
        'Russia', 'Saint Kitts e Nevis', 'Saint Lucia', 'Saint Vincent e Grenadine',
        'Samoa', 'San Marino', 'São Tomé e Príncipe', 'Arabia Saudita', 'Senegal',
        'Serbia', 'Seychelles', 'Sierra Leone', 'Singapore', 'Siria', 'Slovacchia',
        'Slovenia', 'Somalia', 'Spagna', 'Sri Lanka', 'Stati Uniti', 'Sudafrica',
        'Sudan', 'Sudan del Sud', 'Suriname', 'Svezia', 'Svizzera', 'Tagikistan',
        'Tanzania', 'Thailandia', 'Timor Est', 'Togo', 'Tonga', 'Trinidad e Tobago',
        'Tunisia', 'Turchia', 'Turkmenistan', 'Tuvalu', 'Ucraina', 'Uganda', 'Ungheria',
        'Uruguay', 'Uzbekistan', 'Vanuatu', 'Vaticano', 'Venezuela', 'Vietnam',
        'Yemen', 'Zambia', 'Zimbabwe'
      ]
    };
  },
  methods: {
    handleSubmit() {
      // Logica di invio del form non implementata
      console.log('Form submitted:', this.formData);
    }
  }
};
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 30px;
  background-color: #f5f5f5;
  border-radius: 8px;
}

.form-title {
  font-size: 24px;
  font-weight: 600;
  margin-bottom: 30px;
  color: #333;
  text-align: left;
}

.registration-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: grid;
  grid-template-columns: 200px 1fr;
  align-items: center;
  gap: 20px;
}

.form-label {
  font-size: 14px;
  font-weight: 500;
  color: #333;
  text-align: left;
}

.required {
  color: #dc3545;
  margin-left: 2px;
}

.form-input {
  width: 100%;
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background-color: white;
  box-sizing: border-box;
  font-family: inherit;
}

.form-input:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.1);
}

.form-input::placeholder {
  color: #999;
}

select.form-input {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23333' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  padding-right: 35px;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.submit-button {
  padding: 12px 40px;
  font-size: 16px;
  font-weight: 500;
  color: white;
  background-color: #003366;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.submit-button:hover {
  background-color: #002244;
}

.submit-button:active {
  background-color: #001122;
}

@media (max-width: 768px) {
  .form-group {
    grid-template-columns: 1fr;
    gap: 8px;
  }
  
  .form-label {
    text-align: left;
  }
}
</style>
