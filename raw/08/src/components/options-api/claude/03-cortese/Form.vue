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
        <select 
          v-model="formData.sesso" 
          class="form-select"
          required
        >
          <option value="" disabled>Seleziona il sesso</option>
          <option value="M">Maschio</option>
          <option value="F">Femmina</option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Provincia di nascita <span class="required">*</span>
        </label>
        <select 
          v-model="formData.provinciaNascita" 
          class="form-select"
          @change="onProvinciaNascitaChange"
          required
        >
          <option value="" disabled>Seleziona la provincia</option>
          <option v-for="prov in province" :key="prov.codice" :value="prov.codice">
            {{ prov.nome }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Comune di nascita <span class="required">*</span>
        </label>
        <select 
          v-model="formData.comuneNascita" 
          class="form-select"
          :disabled="!formData.provinciaNascita"
          required
        >
          <option value="" disabled>Seleziona il comune</option>
          <option v-for="comune in comuniNascitaFiltrati" :key="comune" :value="comune">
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
        <select 
          v-model="formData.cittadinanza" 
          class="form-select"
          required
        >
          <option value="" disabled>Seleziona la cittadinanza</option>
          <option v-for="paese in cittadinanze" :key="paese" :value="paese">
            {{ paese }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Provincia di residenza <span class="required">*</span>
        </label>
        <select 
          v-model="formData.provinciaResidenza" 
          class="form-select"
          @change="onProvinciaResidenzaChange"
          required
        >
          <option value="" disabled>Seleziona la provincia</option>
          <option v-for="prov in province" :key="prov.codice" :value="prov.codice">
            {{ prov.nome }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label class="form-label">
          Comune di residenza <span class="required">*</span>
        </label>
        <select 
          v-model="formData.comuneResidenza" 
          class="form-select"
          :disabled="!formData.provinciaResidenza"
          required
        >
          <option value="" disabled>Seleziona il comune</option>
          <option v-for="comune in comuniResidenzaFiltrati" :key="comune" :value="comune">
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
          pattern="[0-9]{5}"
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
          placeholder="Inserisci il numero di telefono"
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
  name: 'FormTesseramento',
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
        { codice: 'AG', nome: 'Agrigento' },
        { codice: 'AL', nome: 'Alessandria' },
        { codice: 'AN', nome: 'Ancona' },
        { codice: 'AO', nome: 'Aosta' },
        { codice: 'AR', nome: 'Arezzo' },
        { codice: 'AP', nome: 'Ascoli Piceno' },
        { codice: 'AT', nome: 'Asti' },
        { codice: 'AV', nome: 'Avellino' },
        { codice: 'BA', nome: 'Bari' },
        { codice: 'BT', nome: 'Barletta-Andria-Trani' },
        { codice: 'BL', nome: 'Belluno' },
        { codice: 'BN', nome: 'Benevento' },
        { codice: 'BG', nome: 'Bergamo' },
        { codice: 'BI', nome: 'Biella' },
        { codice: 'BO', nome: 'Bologna' },
        { codice: 'BZ', nome: 'Bolzano' },
        { codice: 'BS', nome: 'Brescia' },
        { codice: 'BR', nome: 'Brindisi' },
        { codice: 'CA', nome: 'Cagliari' },
        { codice: 'CL', nome: 'Caltanissetta' },
        { codice: 'CB', nome: 'Campobasso' },
        { codice: 'CE', nome: 'Caserta' },
        { codice: 'CT', nome: 'Catania' },
        { codice: 'CZ', nome: 'Catanzaro' },
        { codice: 'CH', nome: 'Chieti' },
        { codice: 'CO', nome: 'Como' },
        { codice: 'CS', nome: 'Cosenza' },
        { codice: 'CR', nome: 'Cremona' },
        { codice: 'KR', nome: 'Crotone' },
        { codice: 'CN', nome: 'Cuneo' },
        { codice: 'EN', nome: 'Enna' },
        { codice: 'FM', nome: 'Fermo' },
        { codice: 'FE', nome: 'Ferrara' },
        { codice: 'FI', nome: 'Firenze' },
        { codice: 'FG', nome: 'Foggia' },
        { codice: 'FC', nome: 'Forlì-Cesena' },
        { codice: 'FR', nome: 'Frosinone' },
        { codice: 'GE', nome: 'Genova' },
        { codice: 'GO', nome: 'Gorizia' },
        { codice: 'GR', nome: 'Grosseto' },
        { codice: 'IM', nome: 'Imperia' },
        { codice: 'IS', nome: 'Isernia' },
        { codice: 'SP', nome: 'La Spezia' },
        { codice: 'AQ', nome: "L'Aquila" },
        { codice: 'LT', nome: 'Latina' },
        { codice: 'LE', nome: 'Lecce' },
        { codice: 'LC', nome: 'Lecco' },
        { codice: 'LI', nome: 'Livorno' },
        { codice: 'LO', nome: 'Lodi' },
        { codice: 'LU', nome: 'Lucca' },
        { codice: 'MC', nome: 'Macerata' },
        { codice: 'MN', nome: 'Mantova' },
        { codice: 'MS', nome: 'Massa-Carrara' },
        { codice: 'MT', nome: 'Matera' },
        { codice: 'ME', nome: 'Messina' },
        { codice: 'MI', nome: 'Milano' },
        { codice: 'MO', nome: 'Modena' },
        { codice: 'MB', nome: 'Monza e Brianza' },
        { codice: 'NA', nome: 'Napoli' },
        { codice: 'NO', nome: 'Novara' },
        { codice: 'NU', nome: 'Nuoro' },
        { codice: 'OR', nome: 'Oristano' },
        { codice: 'PD', nome: 'Padova' },
        { codice: 'PA', nome: 'Palermo' },
        { codice: 'PR', nome: 'Parma' },
        { codice: 'PV', nome: 'Pavia' },
        { codice: 'PG', nome: 'Perugia' },
        { codice: 'PU', nome: 'Pesaro e Urbino' },
        { codice: 'PE', nome: 'Pescara' },
        { codice: 'PC', nome: 'Piacenza' },
        { codice: 'PI', nome: 'Pisa' },
        { codice: 'PT', nome: 'Pistoia' },
        { codice: 'PN', nome: 'Pordenone' },
        { codice: 'PZ', nome: 'Potenza' },
        { codice: 'PO', nome: 'Prato' },
        { codice: 'RG', nome: 'Ragusa' },
        { codice: 'RA', nome: 'Ravenna' },
        { codice: 'RC', nome: 'Reggio Calabria' },
        { codice: 'RE', nome: 'Reggio Emilia' },
        { codice: 'RI', nome: 'Rieti' },
        { codice: 'RN', nome: 'Rimini' },
        { codice: 'RM', nome: 'Roma' },
        { codice: 'RO', nome: 'Rovigo' },
        { codice: 'SA', nome: 'Salerno' },
        { codice: 'SS', nome: 'Sassari' },
        { codice: 'SV', nome: 'Savona' },
        { codice: 'SI', nome: 'Siena' },
        { codice: 'SR', nome: 'Siracusa' },
        { codice: 'SO', nome: 'Sondrio' },
        { codice: 'SU', nome: 'Sud Sardegna' },
        { codice: 'TA', nome: 'Taranto' },
        { codice: 'TE', nome: 'Teramo' },
        { codice: 'TR', nome: 'Terni' },
        { codice: 'TO', nome: 'Torino' },
        { codice: 'TP', nome: 'Trapani' },
        { codice: 'TN', nome: 'Trento' },
        { codice: 'TV', nome: 'Treviso' },
        { codice: 'TS', nome: 'Trieste' },
        { codice: 'UD', nome: 'Udine' },
        { codice: 'VA', nome: 'Varese' },
        { codice: 'VE', nome: 'Venezia' },
        { codice: 'VB', nome: 'Verbano-Cusio-Ossola' },
        { codice: 'VC', nome: 'Vercelli' },
        { codice: 'VR', nome: 'Verona' },
        { codice: 'VV', nome: 'Vibo Valentia' },
        { codice: 'VI', nome: 'Vicenza' },
        { codice: 'VT', nome: 'Viterbo' }
      ],
      comuni: {
        'MI': ['Milano', 'Abbiategrasso', 'Arese', 'Assago', 'Bresso', 'Cinisello Balsamo', 'Cologno Monzese', 'Corsico', 'Cusano Milanino', 'Legnano', 'Magenta', 'Melzo', 'Paderno Dugnano', 'Pioltello', 'Rho', 'San Donato Milanese', 'Sesto San Giovanni', 'Trezzano sul Naviglio', 'Vimodrone'],
        'RM': ['Roma', 'Albano Laziale', 'Anzio', 'Ardea', 'Bracciano', 'Castelli Romani', 'Cerveteri', 'Ciampino', 'Civitavecchia', 'Colleferro', 'Fiumicino', 'Frascati', 'Guidonia Montecelio', 'Ladispoli', 'Marino', 'Monterotondo', 'Nettuno', 'Palestrina', 'Pomezia', 'Tivoli', 'Velletri'],
        'NA': ['Napoli', 'Acerra', 'Afragola', 'Arzano', 'Aversa', 'Bacoli', 'Caivano', 'Capua', 'Casalnuovo di Napoli', 'Caserta', 'Casoria', 'Castellammare di Stabia', 'Ercolano', 'Giugliano in Campania', 'Marano di Napoli', 'Mugnano di Napoli', 'Nola', 'Pompei', 'Portici', 'Pozzuoli', 'Qualiano', 'Torre Annunziata', 'Torre del Greco'],
        'TO': ['Torino', 'Alpignano', 'Beinasco', 'Borgaro Torinese', 'Carignano', 'Carmagnola', 'Caselle Torinese', 'Chieri', 'Chivasso', 'Collegno', 'Ciriè', 'Grugliasco', 'Ivrea', 'Leini', 'Moncalieri', 'Nichelino', 'Orbassano', 'Pinerolo', 'Rivalta di Torino', 'Rivoli', 'San Mauro Torinese', 'Settimo Torinese', 'Venaria Reale'],
        'PA': ['Palermo', 'Bagheria', 'Carini', 'Monreale', 'Partinico', 'Termini Imerese'],
        'GE': ['Genova', 'Arenzano', 'Chiavari', 'Cogoleto', 'Rapallo', 'Recco', 'Sestri Levante'],
        'BO': ['Bologna', 'Casalecchio di Reno', 'Imola', 'San Giovanni in Persiceto', 'San Lazzaro di Savena'],
        'FI': ['Firenze', 'Campi Bisenzio', 'Empoli', 'Scandicci', 'Sesto Fiorentino'],
        'BA': ['Bari', 'Altamura', 'Bitonto', 'Modugno', 'Molfetta', 'Monopoli'],
        'CT': ['Catania', 'Acireale', 'Adrano', 'Caltagirone', 'Mascalucia', 'Misterbianco', 'Paternò'],
        'VE': ['Venezia', 'Chioggia', 'Marcon', 'Mestre', 'Mirano', 'Noale', 'San Donà di Piave'],
        'VR': ['Verona', 'Bussolengo', 'Legnago', 'San Bonifacio', 'San Giovanni Lupatoto', 'Villafranca di Verona'],
        'default': ['Comune 1', 'Comune 2', 'Comune 3']
      },
      cittadinanze: [
        'Italiana',
        'Albanese',
        'Argentina',
        'Brasiliana',
        'Britannica',
        'Bulgara',
        'Cinese',
        'Croata',
        'Ecuadoriana',
        'Egiziana',
        'Filippina',
        'Francese',
        'Germanica',
        'Greca',
        'Indiana',
        'Marocchina',
        'Moldava',
        'Peruviana',
        'Polacca',
        'Portoghese',
        'Romena',
        'Russa',
        'Senegalese',
        'Serba',
        'Spagnola',
        'Sri Lanka',
        'Stati Uniti',
        'Tunisina',
        'Turca',
        'Ucraina'
      ]
    };
  },
  computed: {
    comuniNascitaFiltrati() {
      if (!this.formData.provinciaNascita) {
        return [];
      }
      return this.comuni[this.formData.provinciaNascita] || this.comuni['default'];
    },
    comuniResidenzaFiltrati() {
      if (!this.formData.provinciaResidenza) {
        return [];
      }
      return this.comuni[this.formData.provinciaResidenza] || this.comuni['default'];
    }
  },
  methods: {
    onProvinciaNascitaChange() {
      this.formData.comuneNascita = '';
    },
    onProvinciaResidenzaChange() {
      this.formData.comuneResidenza = '';
    },
    handleSubmit() {
      console.log('Form inviato:', this.formData);
    }
  }
};
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  background-color: whitesmoke;
  min-height: 100vh;
}

.form-title {
  font-size: 24px;
  font-weight: 600;
  color: #333;
  margin-bottom: 30px;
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
  text-align: left;
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.required {
  color: red;
  margin-left: 2px;
}

.form-input,
.form-select {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  font-family: inherit;
  box-sizing: border-box;
  background-color: white;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: #1a3a6b;
  box-shadow: 0 0 0 2px rgba(26, 58, 107, 0.1);
}

.form-select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23333' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  padding-right: 36px;
}

.form-select:disabled {
  background-color: #f5f5f5;
  cursor: not-allowed;
  opacity: 0.6;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
  grid-column: 1 / -1;
}

.submit-button {
  padding: 12px 32px;
  background-color: #1a3a6b;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #2a4a7b;
}

.submit-button:active {
  background-color: #0a2a5b;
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
