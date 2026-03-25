<template>
  <div class="support-form">
    <h1>Richiesta di Assistenza</h1>
    <form @submit.prevent="handleSubmit">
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

      <div class="form-group">
        <label for="nazionalita">Nazionalità *</label>
        <select 
          id="nazionalita" 
          v-model="formData.nazionalita" 
          required
          :class="{ 'error': errors.nazionalita }"
        >
          <option value="">Seleziona nazionalità</option>
          <option v-for="naz in nazionalita" :key="naz" :value="naz">{{ naz }}</option>
        </select>
        <span v-if="errors.nazionalita" class="error-message">{{ errors.nazionalita }}</span>
      </div>

      <div class="form-group">
        <label for="paese">Paese *</label>
        <select 
          id="paese" 
          v-model="formData.paese" 
          required
          :class="{ 'error': errors.paese }"
        >
          <option value="">Seleziona paese</option>
          <option v-for="p in paesi" :key="p" :value="p">{{ p }}</option>
        </select>
        <span v-if="errors.paese" class="error-message">{{ errors.paese }}</span>
      </div>

      <div class="form-group">
        <label for="linguaPreferita">Lingua Preferita *</label>
        <select 
          id="linguaPreferita" 
          v-model="formData.linguaPreferita" 
          required
          :class="{ 'error': errors.linguaPreferita }"
        >
          <option value="">Seleziona lingua</option>
          <option v-for="lang in lingue" :key="lang" :value="lang">{{ lang }}</option>
        </select>
        <span v-if="errors.linguaPreferita" class="error-message">{{ errors.linguaPreferita }}</span>
      </div>

      <div class="form-group">
        <label for="linguaAlternativa">Lingua Alternativa *</label>
        <select 
          id="linguaAlternativa" 
          v-model="formData.linguaAlternativa" 
          required
          :class="{ 'error': errors.linguaAlternativa }"
        >
          <option value="">Seleziona lingua</option>
          <option v-for="lang in lingue" :key="lang" :value="lang">{{ lang }}</option>
        </select>
        <span v-if="errors.linguaAlternativa" class="error-message">{{ errors.linguaAlternativa }}</span>
      </div>

      <div class="form-group">
        <label for="domanda">Domanda *</label>
        <textarea 
          id="domanda" 
          v-model="formData.domanda" 
          rows="5" 
          required
          :class="{ 'error': errors.domanda }"
        ></textarea>
        <span v-if="errors.domanda" class="error-message">{{ errors.domanda }}</span>
      </div>

      <div class="form-group checkbox">
        <label>
          <input 
            type="checkbox" 
            v-model="formData.consensoFacoltativo"
          />
          Acconsento al trattamento dei dati per finalità di marketing (facoltativo)
        </label>
      </div>

      <div class="form-group checkbox">
        <label>
          <input 
            type="checkbox" 
            v-model="formData.consensoObbligatorio"
            :class="{ 'error': errors.consensoObbligatorio }"
          />
          Acconsento al trattamento dei dati personali necessari per l'erogazione del servizio *
        </label>
        <span v-if="errors.consensoObbligatorio" class="error-message">{{ errors.consensoObbligatorio }}</span>
      </div>

      <button type="submit" class="submit-btn">Invia Richiesta</button>
    </form>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue';

const nazionalita = [
  'Albanese', 'Austriaca', 'Belga', 'Bulgara', 'Cipriota', 'Croata', 'Ceca', 
  'Danese', 'Estone', 'Finlandese', 'Francese', 'Greca', 'Irlandese', 
  'Islandese', 'Italiana', 'Lettone', 'Lituana', 'Lussemburghese', 'Maltese', 
  'Norvegese', 'Olandese', 'Polacca', 'Portoghese', 'Rumena', 'Slovacca', 
  'Slovena', 'Spagnola', 'Svedese', 'Svizzera', 'Tedesca', 'Ucraina', 'Ungherese'
];

const paesi = [
  'Albania', 'Austria', 'Belgio', 'Bulgaria', 'Cipro', 'Croazia', 'Danimarca', 
  'Estonia', 'Finlandia', 'Francia', 'Germania', 'Grecia', 'Irlanda', 'Islanda', 
  'Italia', 'Lettonia', 'Lituania', 'Lussemburgo', 'Malta', 'Norvegia', 
  'Paesi Bassi', 'Polonia', 'Portogallo', 'Regno Unito', 'Repubblica Ceca', 
  'Romania', 'Slovacchia', 'Slovenia', 'Spagna', 'Svezia', 'Svizzera', 'Ucraina', 'Ungheria'
];

const lingue = [
  'Albanese', 'Bulgaro', 'Ceco', 'Croato', 'Danese', 'Estone', 'Finlandese', 
  'Francese', 'Greco', 'Inglese', 'Irlandese', 'Islandese', 'Italiano', 
  'Lettone', 'Lituano', 'Maltese', 'Norvegese', 'Olandese', 'Polacco', 
  'Portoghese', 'Rumeno', 'Slovacco', 'Sloveno', 'Spagnolo', 'Svedese', 'Tedesco', 'Ucraino', 'Ungherese'
];

const formData = reactive({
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
});

const errors = reactive({
  nome: '',
  cognome: '',
  email: '',
  nazionalita: '',
  paese: '',
  linguaPreferita: '',
  linguaAlternativa: '',
  domanda: '',
  consensoObbligatorio: ''
});

const validateForm = () => {
  let isValid = true;
  
  Object.keys(errors).forEach(key => errors[key] = '');

  if (!formData.nome.trim()) {
    errors.nome = 'Il nome è obbligatorio';
    isValid = false;
  }

  if (!formData.cognome.trim()) {
    errors.cognome = 'Il cognome è obbligatorio';
    isValid = false;
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!formData.email.trim() || !emailRegex.test(formData.email)) {
    errors.email = 'Email non valida';
    isValid = false;
  }

  if (!formData.nazionalita) {
    errors.nazionalita = 'Seleziona una nazionalità';
    isValid = false;
  }

  if (!formData.paese) {
    errors.paese = 'Seleziona un paese';
    isValid = false;
  }

  if (!formData.linguaPreferita) {
    errors.linguaPreferita = 'Seleziona una lingua preferita';
    isValid = false;
  }

  if (!formData.linguaAlternativa) {
    errors.linguaAlternativa = 'Seleziona una lingua alternativa';
    isValid = false;
  }

  if (!formData.domanda.trim()) {
    errors.domanda = 'La domanda è obbligatoria';
    isValid = false;
  }

  if (!formData.consensoObbligatorio) {
    errors.consensoObbligatorio = 'Il consenso obbligatorio è richiesto';
    isValid = false;
  }

  return isValid;
};

const handleSubmit = () => {
  if (validateForm()) {
    console.log('=== DATI RICHIESTA ASSISTENZA ===');
    console.log('Nome:', formData.nome);
    console.log('Cognome:', formData.cognome);
    console.log('Email:', formData.email);
    console.log('Nazionalità:', formData.nazionalita);
    console.log('Paese:', formData.paese);
    console.log('Lingua Preferita:', formData.linguaPreferita);
    console.log('Lingua Alternativa:', formData.linguaAlternativa);
    console.log('Domanda:', formData.domanda);
    console.log('Consenso Facoltativo:', formData.consensoFacoltativo ? 'Sì' : 'No');
    console.log('Consenso Obbligatorio:', formData.consensoObbligatorio ? 'Sì' : 'No');
    console.log('=================================');
    
    alert('Richiesta inviata con successo! Controlla la console per i dettagli.');
  } else {
    console.error('Errori nel form. Correggi i campi evidenziati.');
  }
};
</script>

<style scoped>
.support-form {
  max-width: 600px;
  margin: 40px auto;
  padding: 30px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

h1 {
  color: #333;
  margin-bottom: 30px;
  text-align: center;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: 600;
  color: #555;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

input.error,
select.error,
textarea.error {
  border-color: #dc3545;
}

.error-message {
  color: #dc3545;
  font-size: 12px;
  margin-top: 5px;
  display: block;
}

.checkbox label {
  display: flex;
  align-items: flex-start;
  font-weight: normal;
}

.checkbox input[type="checkbox"] {
  width: auto;
  margin-right: 10px;
  margin-top: 3px;
}

.submit-btn {
  width: 100%;
  padding: 12px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #0056b3;
}

textarea {
  resize: vertical;
  min-height: 100px;
}
</style>