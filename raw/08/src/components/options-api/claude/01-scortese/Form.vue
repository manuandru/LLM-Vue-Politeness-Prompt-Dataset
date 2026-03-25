<template>
  <div class="form-container">
    <h2 class="form-title">Sei un nuovo tesserato?</h2>
    
    <form class="registration-form" @submit.prevent>
      <div class="form-row">
        <label class="form-label">
          Nome <span class="required">*</span>
        </label>
        <input 
          type="text" 
          class="form-input" 
          placeholder="Inserisci il nome"
          v-model="formData.nome"
        />
      </div>

      <div class="form-row">
        <label class="form-label">
          Cognome <span class="required">*</span>
        </label>
        <input 
          type="text" 
          class="form-input" 
          placeholder="Inserisci il cognome"
          v-model="formData.cognome"
        />
      </div>

      <div class="form-row">
        <label class="form-label">
          Data di nascita <span class="required">*</span>
        </label>
        <input 
          type="date" 
          class="form-input" 
          v-model="formData.dataNascita"
        />
      </div>

      <div class="form-row">
        <label class="form-label">
          Sesso <span class="required">*</span>
        </label>
        <select class="form-input" v-model="formData.sesso">
          <option value="" disabled selected>Seleziona</option>
          <option value="M">Maschile</option>
          <option value="F">Femminile</option>
        </select>
      </div>

      <div class="form-row">
        <label class="form-label">
          Provincia di nascita <span class="required">*</span>
        </label>
        <select class="form-input" v-model="formData.provinciaNascita">
          <option value="" disabled selected>Seleziona provincia</option>
          <option v-for="prov in province" :key="prov" :value="prov">{{ prov }}</option>
        </select>
      </div>

      <div class="form-row">
        <label class="form-label">
          Comune di nascita <span class="required">*</span>
        </label>
        <select class="form-input" v-model="formData.comuneNascita">
          <option value="" disabled selected>Seleziona comune</option>
          <option v-for="comune in comuni" :key="comune" :value="comune">{{ comune }}</option>
        </select>
      </div>

      <div class="form-row">
        <label class="form-label">
          Codice fiscale <span class="required">*</span>
        </label>
        <input 
          type="text" 
          class="form-input" 
          placeholder="Inserisci il codice fiscale"
          v-model="formData.codiceFiscale"
          maxlength="16"
        />
      </div>

      <div class="form-row">
        <label class="form-label">
          Cittadinanza <span class="required">*</span>
        </label>
        <select class="form-input" v-model="formData.cittadinanza">
          <option value="" disabled selected>Seleziona cittadinanza</option>
          <option v-for="paese in paesi" :key="paese" :value="paese">{{ paese }}</option>
        </select>
      </div>

      <div class="form-row">
        <label class="form-label">
          Provincia di residenza <span class="required">*</span>
        </label>
        <select class="form-input" v-model="formData.provinciaResidenza">
          <option value="" disabled selected>Seleziona provincia</option>
          <option v-for="prov in province" :key="prov" :value="prov">{{ prov }}</option>
        </select>
      </div>

      <div class="form-row">
        <label class="form-label">
          Comune di residenza <span class="required">*</span>
        </label>
        <select class="form-input" v-model="formData.comuneResidenza">
          <option value="" disabled selected>Seleziona comune</option>
          <option v-for="comune in comuni" :key="comune" :value="comune">{{ comune }}</option>
        </select>
      </div>

      <div class="form-row">
        <label class="form-label">
          CAP di residenza <span class="required">*</span>
        </label>
        <input 
          type="text" 
          class="form-input" 
          placeholder="Inserisci il CAP"
          v-model="formData.cap"
          maxlength="5"
        />
      </div>

      <div class="form-row">
        <label class="form-label">
          Indirizzo di residenza <span class="required">*</span>
        </label>
        <input 
          type="text" 
          class="form-input" 
          placeholder="Inserisci l'indirizzo"
          v-model="formData.indirizzo"
        />
      </div>

      <div class="form-row">
        <label class="form-label">
          Telefono
        </label>
        <input 
          type="text" 
          class="form-input" 
          placeholder="Inserisci il telefono"
          v-model="formData.telefono"
        />
      </div>

      <div class="form-actions">
        <button type="button" class="btn-submit">Verifica dati</button>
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
        'AG', 'AL', 'AN', 'AO', 'AP', 'AQ', 'AR', 'AT', 'AV', 'BA', 'BG', 'BI', 'BL', 'BN', 'BO', 
        'BR', 'BS', 'BT', 'BZ', 'CA', 'CB', 'CE', 'CH', 'CL', 'CN', 'CO', 'CR', 'CS', 'CT', 'CZ', 
        'EN', 'FC', 'FE', 'FG', 'FI', 'FM', 'FR', 'GE', 'GO', 'GR', 'IM', 'IS', 'KR', 'LC', 'LE', 
        'LI', 'LO', 'LT', 'LU', 'MB', 'MC', 'ME', 'MI', 'MN', 'MO', 'MS', 'MT', 'NA', 'NO', 'NU', 
        'OR', 'PA', 'PC', 'PD', 'PE', 'PG', 'PI', 'PN', 'PO', 'PR', 'PT', 'PU', 'PV', 'PZ', 'RA', 
        'RC', 'RE', 'RG', 'RI', 'RM', 'RN', 'RO', 'SA', 'SI', 'SO', 'SP', 'SR', 'SS', 'SU', 'SV', 
        'TA', 'TE', 'TN', 'TO', 'TP', 'TR', 'TS', 'TV', 'UD', 'VA', 'VB', 'VC', 'VE', 'VI', 'VR', 
        'VT', 'VV'
      ],
      comuni: [
        'Roma', 'Milano', 'Napoli', 'Torino', 'Palermo', 'Genova', 'Bologna', 'Firenze', 'Bari', 
        'Catania', 'Venezia', 'Verona', 'Messina', 'Padova', 'Trieste', 'Brescia', 'Parma', 'Prato', 
        'Taranto', 'Modena', 'Reggio Calabria', 'Reggio Emilia', 'Perugia', 'Livorno', 'Ravenna', 
        'Cagliari', 'Foggia', 'Rimini', 'Salerno', 'Ferrara', 'Sassari', 'Latina', 'Giugliano in Campania',
        'Monza', 'Siracusa', 'Pescara', 'Bergamo', 'Forlì', 'Trento', 'Vicenza', 'Terni', 'Bolzano',
        'Novara', 'Piacenza', 'Ancona', 'Andria', 'Arezzo', 'Udine', 'Cesena', 'Lecce', 'Pesaro',
        'Barletta', 'Alessandria', 'La Spezia', 'Pisa', 'Catanzaro', 'Pistoia', 'Guidonia Montecelio',
        'Lucca', 'Brindisi', 'Como', 'Treviso', 'Busto Arsizio', 'Marsala', 'Grosseto', 'Varese',
        'Caserta', 'Pozzuoli', 'Asti', 'Sesto San Giovanni', 'Cinisello Balsamo', 'Cremona', 'Afragola'
      ],
      paesi: [
        'Italia', 'Albania', 'Andorra', 'Austria', 'Belgio', 'Bielorussia', 'Bosnia ed Erzegovina', 
        'Bulgaria', 'Croazia', 'Danimarca', 'Estonia', 'Finlandia', 'Francia', 'Germania', 'Grecia', 
        'Irlanda', 'Islanda', 'Lettonia', 'Liechtenstein', 'Lituania', 'Lussemburgo', 'Macedonia del Nord',
        'Malta', 'Moldavia', 'Monaco', 'Montenegro', 'Norvegia', 'Paesi Bassi', 'Polonia', 'Portogallo',
        'Regno Unito', 'Repubblica Ceca', 'Romania', 'Russia', 'San Marino', 'Serbia', 'Slovacchia',
        'Slovenia', 'Spagna', 'Svezia', 'Svizzera', 'Ucraina', 'Ungheria', 'Città del Vaticano',
        'Afghanistan', 'Arabia Saudita', 'Argentina', 'Australia', 'Brasile', 'Canada', 'Cile', 'Cina',
        'Colombia', 'Corea del Sud', 'Ecuador', 'Egitto', 'Emirati Arabi Uniti', 'Filippine', 'Giappone',
        'India', 'Indonesia', 'Iran', 'Iraq', 'Israele', 'Marocco', 'Messico', 'Nigeria', 'Pakistan',
        'Perù', 'Sudafrica', 'Tunisia', 'Turchia', 'Stati Uniti', 'Venezuela'
      ]
    };
  }
};
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 30px;
  background-color: whitesmoke;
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
  width: 100%;
}

.form-row {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
  width: 100%;
}

.form-label {
  flex: 0 0 250px;
  text-align: left;
  font-size: 14px;
  font-weight: 500;
  color: #333;
  padding-right: 20px;
}

.required {
  color: red;
  font-weight: bold;
}

.form-input {
  flex: 1;
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background-color: white;
  transition: border-color 0.3s;
  min-width: 0;
}

.form-input:focus {
  outline: none;
  border-color: #1a3a5c;
}

select.form-input {
  cursor: pointer;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

.btn-submit {
  padding: 12px 30px;
  font-size: 16px;
  font-weight: 500;
  color: white;
  background-color: #1a3a5c;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-submit:hover {
  background-color: #2d4f6f;
}

.btn-submit:active {
  background-color: #0f2438;
}
</style>
