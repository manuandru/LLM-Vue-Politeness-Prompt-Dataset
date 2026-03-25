<script setup>
import { ref, computed } from 'vue';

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

const comuniNascita = computed(() => {
  if (!formData.value.provinciaNascita) return [];
  return getComuniByProvincia(formData.value.provinciaNascita);
});

const comuniResidenza = computed(() => {
  if (!formData.value.provinciaResidenza) return [];
  return getComuniByProvincia(formData.value.provinciaResidenza);
});

function getComuniByProvincia(provincia) {
  const comuniMap = {
    'Roma': ['Roma', 'Fiumicino', 'Guidonia Montecelio', 'Ardea', 'Ciampino', 'Tivoli', 'Anzio', 'Pomezia', 'Velletri', 'Ladispoli'],
    'Milano': ['Milano', 'Sesto San Giovanni', 'Cinisello Balsamo', 'Rho', 'Cologno Monzese', 'Monza', 'Desio', 'Seregno', 'Lissone', 'Limbiate'],
    'Napoli': ['Napoli', 'Giugliano in Campania', 'Torre del Greco', 'Pozzuoli', 'Casoria', 'Marano di Napoli', 'Afragola', 'Acerra', 'Castellammare di Stabia', 'Portici'],
    'Torino': ['Torino', 'Moncalieri', 'Collegno', 'Rivoli', 'Settimo Torinese', 'Nichelino', 'Grugliasco', 'Chieri', 'Ivrea', 'Pinerolo'],
    'Palermo': ['Palermo', 'Bagheria', 'Carini', 'Monreale', 'Partinico', 'Misilmeri', 'Termini Imerese', 'Alcamo', 'Cefalù', 'Capaci'],
    'Genova': ['Genova', 'Rapallo', 'Chiavari', 'Sestri Levante', 'Recco', 'Lavagna', 'Arenzano', 'Cogoleto', 'Camogli', 'Santa Margherita Ligure'],
    'Bologna': ['Bologna', 'Imola', 'Casalecchio di Reno', 'San Lazzaro di Savena', 'Castel Maggiore', 'Zola Predosa', 'Granarolo dell\'Emilia', 'Budrio', 'San Giovanni in Persiceto', 'Pianoro'],
    'Firenze': ['Firenze', 'Prato', 'Empoli', 'Scandicci', 'Sesto Fiorentino', 'Campi Bisenzio', 'Pistoia', 'Pontassieve', 'Bagno a Ripoli', 'Figline e Incisa Valdarno'],
    'Bari': ['Bari', 'Altamura', 'Molfetta', 'Barletta', 'Bitonto', 'Monopoli', 'Conversano', 'Modugno', 'Triggiano', 'Acquaviva delle Fonti'],
    'Catania': ['Catania', 'Acireale', 'Misterbianco', 'Paternò', 'Adrano', 'Mascalucia', 'Belpasso', 'Gravina di Catania', 'Caltagirone', 'Giarre']
  };
  
  return comuniMap[provincia] || [provincia];
}

const paesi = [
  'Italia', 'Afghanistan', 'Albania', 'Algeria', 'Andorra', 'Angola', 'Argentina',
  'Armenia', 'Australia', 'Austria', 'Azerbaigian', 'Bangladesh', 'Belgio', 'Bielorussia',
  'Bolivia', 'Bosnia ed Erzegovina', 'Brasile', 'Bulgaria', 'Cambogia', 'Camerun',
  'Canada', 'Cile', 'Cina', 'Cipro', 'Colombia', 'Corea del Sud', 'Costa Rica',
  'Croazia', 'Cuba', 'Danimarca', 'Ecuador', 'Egitto', 'Emirati Arabi Uniti', 'Estonia',
  'Etiopia', 'Filippine', 'Finlandia', 'Francia', 'Georgia', 'Germania', 'Ghana',
  'Giappone', 'Giordania', 'Grecia', 'Guatemala', 'India', 'Indonesia', 'Iran', 'Iraq',
  'Irlanda', 'Islanda', 'Israele', 'Kazakistan', 'Kenya', 'Lettonia', 'Libano', 'Libia',
  'Lituania', 'Lussemburgo', 'Macedonia del Nord', 'Malaysia', 'Malta', 'Marocco',
  'Messico', 'Moldavia', 'Montenegro', 'Norvegia', 'Nuova Zelanda', 'Paesi Bassi',
  'Pakistan', 'Perù', 'Polonia', 'Portogallo', 'Regno Unito', 'Repubblica Ceca',
  'Romania', 'Russia', 'Serbia', 'Singapore', 'Siria', 'Slovacchia', 'Slovenia',
  'Spagna', 'Stati Uniti', 'Sud Africa', 'Svezia', 'Svizzera', 'Tailandia', 'Tunisia',
  'Turchia', 'Ucraina', 'Ungheria', 'Uruguay', 'Venezuela', 'Vietnam'
];

const handleSubmit = () => {
  console.log('Form submitted:', formData.value);
};
</script>

<template>
  <div class="app-container">
    <div class="form-wrapper">
      <h2 class="form-title">Sei un nuovo tesserato?</h2>
      
      <div class="registration-form">
        <div class="form-group">
          <label class="form-label">
            Nome <span class="required">*</span>
          </label>
          <input 
            v-model="formData.nome" 
            type="text" 
            class="form-input" 
            placeholder="Inserisci il nome"
            required
          />
        </div>

        <div class="form-group">
          <label class="form-label">
            Cognome <span class="required">*</span>
          </label>
          <input 
            v-model="formData.cognome" 
            type="text" 
            class="form-input" 
            placeholder="Inserisci il cognome"
            required
          />
        </div>

        <div class="form-group">
          <label class="form-label">
            Data di nascita <span class="required">*</span>
          </label>
          <input 
            v-model="formData.dataNascita" 
            type="date" 
            class="form-input"
            required
          />
        </div>

        <div class="form-group">
          <label class="form-label">
            Sesso <span class="required">*</span>
          </label>
          <select v-model="formData.sesso" class="form-select" required>
            <option value="" disabled>Seleziona il sesso</option>
            <option value="M">Maschio</option>
            <option value="F">Femmina</option>
          </select>
        </div>

        <div class="form-group">
          <label class="form-label">
            Provincia di nascita <span class="required">*</span>
          </label>
          <select v-model="formData.provinciaNascita" class="form-select" required>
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
          <select v-model="formData.comuneNascita" class="form-select" required>
            <option value="" disabled>Seleziona il comune</option>
            <option v-for="comune in comuniNascita" :key="comune" :value="comune">
              {{ comune }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label class="form-label">
            Codice fiscale <span class="required">*</span>
          </label>
          <input 
            v-model="formData.codiceFiscale" 
            type="text" 
            class="form-input" 
            placeholder="Inserisci il codice fiscale"
            maxlength="16"
            required
          />
        </div>

        <div class="form-group">
          <label class="form-label">
            Cittadinanza <span class="required">*</span>
          </label>
          <select v-model="formData.cittadinanza" class="form-select" required>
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
          <select v-model="formData.provinciaResidenza" class="form-select" required>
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
          <select v-model="formData.comuneResidenza" class="form-select" required>
            <option value="" disabled>Seleziona il comune</option>
            <option v-for="comune in comuniResidenza" :key="comune" :value="comune">
              {{ comune }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label class="form-label">
            CAP di residenza <span class="required">*</span>
          </label>
          <input 
            v-model="formData.cap" 
            type="text" 
            class="form-input" 
            placeholder="Inserisci il CAP"
            maxlength="5"
            required
          />
        </div>

        <div class="form-group">
          <label class="form-label">
            Indirizzo di residenza <span class="required">*</span>
          </label>
          <input 
            v-model="formData.indirizzo" 
            type="text" 
            class="form-input" 
            placeholder="Inserisci l'indirizzo"
            required
          />
        </div>

        <div class="form-group">
          <label class="form-label">
            Telefono
          </label>
          <input 
            v-model="formData.telefono" 
            type="tel" 
            class="form-input" 
            placeholder="Inserisci il telefono"
          />
        </div>

        <div class="form-actions">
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
  font-family: Arial, sans-serif;
}

.form-wrapper {
  max-width: 800px;
  margin: 0 auto;
  background-color: #f8f8f8;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.form-title {
  font-size: 24px;
  font-weight: 600;
  color: #333;
  margin-bottom: 30px;
  margin-top: 0;
}

.registration-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: grid;
  grid-template-columns: 220px 1fr;
  align-items: center;
  gap: 20px;
}

.form-label {
  font-size: 14px;
  color: #333;
  font-weight: 500;
  text-align: left;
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
  background-color: white;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: #1a3a6b;
  box-shadow: 0 0 0 2px rgba(26, 58, 107, 0.1);
}

.form-input::placeholder {
  color: #999;
}

.form-select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 10px center;
  background-size: 20px;
  padding-right: 35px;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.submit-button {
  background-color: #1a3a6b;
  color: white;
  padding: 12px 32px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #0f2a4f;
}

.submit-button:active {
  background-color: #081d38;
}

@media (max-width: 768px) {
  .form-wrapper {
    padding: 20px;
  }
  
  .form-group {
    grid-template-columns: 1fr;
    gap: 8px;
  }
  
  .form-label {
    text-align: left;
  }
}
</style>