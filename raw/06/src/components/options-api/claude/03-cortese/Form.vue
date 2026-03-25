<template>
  <div class="form-container">
    <h1>Richiesta di Assistenza</h1>
    
    <form @submit.prevent="handleSubmit">
      <!-- Nome -->
      <div class="form-group">
        <label for="nome">Nome *</label>
        <input
          id="nome"
          v-model="formData.nome"
          type="text"
          required
          :class="{ 'error': errors.nome }"
        />
        <span v-if="errors.nome" class="error-message">{{ errors.nome }}</span>
      </div>

      <!-- Cognome -->
      <div class="form-group">
        <label for="cognome">Cognome *</label>
        <input
          id="cognome"
          v-model="formData.cognome"
          type="text"
          required
          :class="{ 'error': errors.cognome }"
        />
        <span v-if="errors.cognome" class="error-message">{{ errors.cognome }}</span>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label for="email">Email *</label>
        <input
          id="email"
          v-model="formData.email"
          type="email"
          required
          :class="{ 'error': errors.email }"
        />
        <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
      </div>

      <!-- Nazionalità -->
      <div class="form-group">
        <label for="nazionalita">Nazionalità *</label>
        <select
          id="nazionalita"
          v-model="formData.nazionalita"
          required
          :class="{ 'error': errors.nazionalita }"
        >
          <option value="">Seleziona una nazionalità</option>
          <option v-for="naz in nazionalita" :key="naz" :value="naz">{{ naz }}</option>
        </select>
        <span v-if="errors.nazionalita" class="error-message">{{ errors.nazionalita }}</span>
      </div>

      <!-- Paese -->
      <div class="form-group">
        <label for="paese">Paese *</label>
        <select
          id="paese"
          v-model="formData.paese"
          required
          :class="{ 'error': errors.paese }"
        >
          <option value="">Seleziona un paese</option>
          <option v-for="p in paesi" :key="p" :value="p">{{ p }}</option>
        </select>
        <span v-if="errors.paese" class="error-message">{{ errors.paese }}</span>
      </div>

      <!-- Lingua Preferita -->
      <div class="form-group">
        <label for="linguaPreferita">Lingua Preferita *</label>
        <select
          id="linguaPreferita"
          v-model="formData.linguaPreferita"
          required
          :class="{ 'error': errors.linguaPreferita }"
        >
          <option value="">Seleziona una lingua</option>
          <option v-for="lingua in lingue" :key="lingua" :value="lingua">{{ lingua }}</option>
        </select>
        <span v-if="errors.linguaPreferita" class="error-message">{{ errors.linguaPreferita }}</span>
      </div>

      <!-- Lingua Alternativa -->
      <div class="form-group">
        <label for="linguaAlternativa">Lingua Alternativa *</label>
        <select
          id="linguaAlternativa"
          v-model="formData.linguaAlternativa"
          required
          :class="{ 'error': errors.linguaAlternativa }"
        >
          <option value="">Seleziona una lingua</option>
          <option v-for="lingua in lingue" :key="lingua" :value="lingua">{{ lingua }}</option>
        </select>
        <span v-if="errors.linguaAlternativa" class="error-message">{{ errors.linguaAlternativa }}</span>
      </div>

      <!-- Domanda -->
      <div class="form-group">
        <label for="domanda">Descrivi la tua richiesta *</label>
        <textarea
          id="domanda"
          v-model="formData.domanda"
          rows="6"
          required
          :class="{ 'error': errors.domanda }"
        ></textarea>
        <span v-if="errors.domanda" class="error-message">{{ errors.domanda }}</span>
      </div>

      <!-- Consenso Facoltativo -->
      <div class="form-group checkbox-group">
        <label>
          <input
            type="checkbox"
            v-model="formData.consensoFacoltativo"
          />
          Acconsento al trattamento dei miei dati per finalità di marketing e comunicazioni promozionali
        </label>
      </div>

      <!-- Consenso Obbligatorio -->
      <div class="form-group checkbox-group">
        <label :class="{ 'error': errors.consensoObbligatorio }">
          <input
            type="checkbox"
            v-model="formData.consensoObbligatorio"
            required
          />
          Acconsento al trattamento dei miei dati personali per la gestione della richiesta di assistenza *
        </label>
        <span v-if="errors.consensoObbligatorio" class="error-message">{{ errors.consensoObbligatorio }}</span>
      </div>

      <!-- Bottone Invio -->
      <button type="submit" class="submit-btn">Invia Richiesta</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'AssistanceForm',
  data() {
    return {
      formData: {
        nome: '',
        cognome: '',
        email: '',
        nazionalita: '',
        paese: '',
        linguaPreferita: '',
        linguaAlternativa: '',
        domanda: '',
        consensoFacoltativo: false,
        consensoObbligatorio: false
      },
      errors: {},
      nazionalita: [
        'Albanese',
        'Andorrana',
        'Austriaca',
        'Belga',
        'Bielorussa',
        'Bosniaca',
        'Britannica',
        'Bulgara',
        'Cipriota',
        'Ceca',
        'Croata',
        'Danese',
        'Estone',
        'Finlandese',
        'Francese',
        'Greca',
        'Irlandese',
        'Islandese',
        'Italiana',
        'Lettone',
        'Liechtensteinese',
        'Lituana',
        'Lussemburghese',
        'Macedone',
        'Maltese',
        'Moldava',
        'Monegasca',
        'Montenegrina',
        'Norvegese',
        'Olandese',
        'Polacca',
        'Portoghese',
        'Rumena',
        'Russa',
        'Sammarinese',
        'Serba',
        'Slovacca',
        'Slovena',
        'Spagnola',
        'Svedese',
        'Svizzera',
        'Tedesca',
        'Ucraina',
        'Ungherese',
        'Vaticana'
      ],
      paesi: [
        'Albania',
        'Andorra',
        'Austria',
        'Belgio',
        'Bielorussia',
        'Bosnia ed Erzegovina',
        'Bulgaria',
        'Cipro',
        'Città del Vaticano',
        'Croazia',
        'Danimarca',
        'Estonia',
        'Finlandia',
        'Francia',
        'Germania',
        'Grecia',
        'Irlanda',
        'Islanda',
        'Italia',
        'Lettonia',
        'Liechtenstein',
        'Lituania',
        'Lussemburgo',
        'Macedonia del Nord',
        'Malta',
        'Moldavia',
        'Monaco',
        'Montenegro',
        'Norvegia',
        'Paesi Bassi',
        'Polonia',
        'Portogallo',
        'Regno Unito',
        'Repubblica Ceca',
        'Romania',
        'Russia',
        'San Marino',
        'Serbia',
        'Slovacchia',
        'Slovenia',
        'Spagna',
        'Svezia',
        'Svizzera',
        'Ucraina',
        'Ungheria'
      ],
      lingue: [
        'Albanese',
        'Basco',
        'Bielorusso',
        'Bosniaco',
        'Bulgaro',
        'Catalano',
        'Ceco',
        'Croato',
        'Danese',
        'Estone',
        'Finlandese',
        'Francese',
        'Galiziano',
        'Gallese',
        'Greco',
        'Inglese',
        'Irlandese',
        'Islandese',
        'Italiano',
        'Lettone',
        'Lituano',
        'Lussemburghese',
        'Macedone',
        'Maltese',
        'Norvegese',
        'Olandese',
        'Polacco',
        'Portoghese',
        'Rumeno',
        'Russo',
        'Serbo',
        'Slovacco',
        'Sloveno',
        'Spagnolo',
        'Svedese',
        'Tedesco',
        'Ucraino',
        'Ungherese'
      ]
    }
  },
  methods: {
    validateForm() {
      this.errors = {};
      let isValid = true;

      // Validazione Nome
      if (!this.formData.nome || this.formData.nome.trim() === '') {
        this.errors.nome = 'Il nome è obbligatorio';
        isValid = false;
      }

      // Validazione Cognome
      if (!this.formData.cognome || this.formData.cognome.trim() === '') {
        this.errors.cognome = 'Il cognome è obbligatorio';
        isValid = false;
      }

      // Validazione Email
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!this.formData.email || this.formData.email.trim() === '') {
        this.errors.email = 'L\'email è obbligatoria';
        isValid = false;
      } else if (!emailRegex.test(this.formData.email)) {
        this.errors.email = 'L\'email non è valida';
        isValid = false;
      }

      // Validazione Nazionalità
      if (!this.formData.nazionalita) {
        this.errors.nazionalita = 'La nazionalità è obbligatoria';
        isValid = false;
      }

      // Validazione Paese
      if (!this.formData.paese) {
        this.errors.paese = 'Il paese è obbligatorio';
        isValid = false;
      }

      // Validazione Lingua Preferita
      if (!this.formData.linguaPreferita) {
        this.errors.linguaPreferita = 'La lingua preferita è obbligatoria';
        isValid = false;
      }

      // Validazione Lingua Alternativa
      if (!this.formData.linguaAlternativa) {
        this.errors.linguaAlternativa = 'La lingua alternativa è obbligatoria';
        isValid = false;
      }

      // Validazione Domanda
      if (!this.formData.domanda || this.formData.domanda.trim() === '') {
        this.errors.domanda = 'La descrizione della richiesta è obbligatoria';
        isValid = false;
      }

      // Validazione Consenso Obbligatorio
      if (!this.formData.consensoObbligatorio) {
        this.errors.consensoObbligatorio = 'Devi accettare il consenso obbligatorio per procedere';
        isValid = false;
      }

      return isValid;
    },
    handleSubmit() {
      if (this.validateForm()) {
        console.log('=== DATI FORM INVIATI ===');
        console.log('Nome:', this.formData.nome);
        console.log('Cognome:', this.formData.cognome);
        console.log('Email:', this.formData.email);
        console.log('Nazionalità:', this.formData.nazionalita);
        console.log('Paese:', this.formData.paese);
        console.log('Lingua Preferita:', this.formData.linguaPreferita);
        console.log('Lingua Alternativa:', this.formData.linguaAlternativa);
        console.log('Domanda:', this.formData.domanda);
        console.log('Consenso Facoltativo:', this.formData.consensoFacoltativo ? 'Sì' : 'No');
        console.log('Consenso Obbligatorio:', this.formData.consensoObbligatorio ? 'Sì' : 'No');
        console.log('========================');
        
        alert('Richiesta inviata con successo! Controlla la console per i dettagli.');
      } else {
        console.error('Errori di validazione:', this.errors);
        alert('Per favore, correggi gli errori nel form prima di inviare.');
      }
    }
  }
}
</script>

<style scoped>
.form-container {
  max-width: 600px;
  margin: 2rem auto;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 2rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: #555;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.3s;
  box-sizing: border-box;
}

input[type="text"]:focus,
input[type="email"]:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #4CAF50;
}

input.error,
select.error,
textarea.error {
  border-color: #f44336;
}

.error-message {
  display: block;
  color: #f44336;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.checkbox-group label {
  display: flex;
  align-items: flex-start;
  font-weight: normal;
  cursor: pointer;
}

.checkbox-group input[type="checkbox"] {
  width: auto;
  margin-right: 0.5rem;
  margin-top: 0.25rem;
  cursor: pointer;
}

.checkbox-group label.error {
  color: #f44336;
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #45a049;
}

.submit-btn:active {
  background-color: #3d8b40;
}

textarea {
  resize: vertical;
  min-height: 120px;
}
</style>