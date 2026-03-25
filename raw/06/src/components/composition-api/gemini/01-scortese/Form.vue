<template>
  <div class="assistance-form-container">
    <h1>Richiesta di Assistenza</h1>
    <form @submit.prevent="handleSubmit" novalidate>
      <!-- Nome e Cognome -->
      <div class="form-row">
        <div class="form-group">
          <label for="firstName">Nome</label>
          <input type="text" id="firstName" v-model.trim="formData.firstName" />
          <p v-if="errors.firstName" class="error-message">{{ errors.firstName }}</p>
        </div>
        <div class="form-group">
          <label for="lastName">Cognome</label>
          <input type="text" id="lastName" v-model.trim="formData.lastName" />
          <p v-if="errors.lastName" class="error-message">{{ errors.lastName }}</p>
        </div>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email" v-model.trim="formData.email" />
        <p v-if="errors.email" class="error-message">{{ errors.email }}</p>
      </div>

      <!-- Nazionalità e Paese -->
      <div class="form-row">
        <div class="form-group">
          <label for="nationality">Nazionalità</label>
          <select id="nationality" v-model="formData.nationality">
            <option disabled value="">Seleziona una nazionalità</option>
            <option v-for="nat in europeanData.nationalities" :key="nat" :value="nat">{{ nat }}</option>
          </select>
          <p v-if="errors.nationality" class="error-message">{{ errors.nationality }}</p>
        </div>
        <div class="form-group">
          <label for="country">Paese di residenza</label>
          <select id="country" v-model="formData.country">
            <option disabled value="">Seleziona un paese</option>
            <option v-for="country in europeanData.countries" :key="country" :value="country">{{ country }}</option>
          </select>
          <p v-if="errors.country" class="error-message">{{ errors.country }}</p>
        </div>
      </div>

      <!-- Lingue -->
      <div class="form-row">
        <div class="form-group">
          <label for="preferredLanguage">Lingua preferita</label>
          <select id="preferredLanguage" v-model="formData.preferredLanguage">
            <option disabled value="">Seleziona una lingua</option>
            <option v-for="lang in europeanData.languages" :key="lang" :value="lang">{{ lang }}</option>
          </select>
          <p v-if="errors.preferredLanguage" class="error-message">{{ errors.preferredLanguage }}</p>
        </div>
        <div class="form-group">
          <label for="alternativeLanguage">Lingua alternativa</label>
          <select id="alternativeLanguage" v-model="formData.alternativeLanguage">
            <option disabled value="">Seleziona una lingua</option>
            <option v-for="lang in europeanData.languages" :key="lang" :value="lang">{{ lang }}</option>
          </select>
           <p v-if="errors.alternativeLanguage" class="error-message">{{ errors.alternativeLanguage }}</p>
        </div>
      </div>

      <!-- Domanda -->
      <div class="form-group">
        <label for="question">La tua domanda</label>
        <textarea id="question" v-model.trim="formData.question" rows="5"></textarea>
        <p v-if="errors.question" class="error-message">{{ errors.question }}</p>
      </div>

      <!-- Consensi -->
      <div class="form-group-checkbox">
        <input type="checkbox" id="consent1" v-model="formData.optionalConsent" />
        <label for="consent1">Acconsento al trattamento dei miei dati per ricevere comunicazioni di marketing (Facoltativo).</label>
      </div>
      <div class="form-group-checkbox">
        <input type="checkbox" id="consent2" v-model="formData.mandatoryConsent" />
        <label for="consent2">Dichiaro di aver letto l'informativa sulla privacy e acconsento al trattamento dei miei dati personali per le finalità di servizio (Obbligatorio).</label>
        <p v-if="errors.mandatoryConsent" class="error-message">{{ errors.mandatoryConsent }}</p>
      </div>

      <!-- Bottone Invio -->
      <button type="submit">Invia Richiesta</button>
    </form>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue';

// Dati per i menu a cascata
const europeanData = {
  countries: [
    'Albania', 'Andorra', 'Austria', 'Bielorussia', 'Belgio', 'Bosnia ed Erzegovina', 'Bulgaria', 'Croazia', 'Cipro', 'Repubblica Ceca', 'Danimarca', 'Estonia', 'Finlandia', 'Francia', 'Germania', 'Grecia', 'Ungheria', 'Islanda', 'Irlanda', 'Italia', 'Kosovo', 'Lettonia', 'Liechtenstein', 'Lituania', 'Lussemburgo', 'Malta', 'Moldavia', 'Monaco', 'Montenegro', 'Paesi Bassi', 'Macedonia del Nord', 'Norvegia', 'Polonia', 'Portogallo', 'Romania', 'Russia', 'San Marino', 'Serbia', 'Slovacchia', 'Slovenia', 'Spagna', 'Svezia', 'Svizzera', 'Ucraina', 'Regno Unito', 'Città del Vaticano'
  ],
  nationalities: [
    'Albanese', 'Andorrana', 'Austriaca', 'Bielorussa', 'Belga', 'Bosniaca', 'Bulgara', 'Croata', 'Cipriota', 'Ceca', 'Danese', 'Estone', 'Finlandese', 'Francese', 'Tedesca', 'Greca', 'Ungherese', 'Islandese', 'Irlandese', 'Italiana', 'Kossovara', 'Lettone', 'Liechtensteinese', 'Lituana', 'Lussemburghese', 'Maltese', 'Moldava', 'Monegasca', 'Montenegrina', 'Olandese', 'Macedone', 'Norvegese', 'Polacca', 'Portoghese', 'Rumena', 'Russa', 'Sammarinese', 'Serba', 'Slovacca', 'Slovena', 'Spagnola', 'Svedese', 'Svizzera', 'Ucraina', 'Britannica', 'Vaticana'
  ],
  languages: [
    'Albanese', 'Bielorusso', 'Bosniaco', 'Bulgaro', 'Catalano', 'Croato', 'Ceco', 'Danese', 'Olandese', 'Inglese', 'Estone', 'Finlandese', 'Francese', 'Tedesco', 'Greco', 'Ungherese', 'Islandese', 'Irlandese', 'Italiano', 'Lettone', 'Lituano', 'Macedone', 'Maltese', 'Norvegese', 'Polacco', 'Portoghese', 'Rumeno', 'Russo', 'Serbo', 'Slovacco', 'Sloveno', 'Spagnolo', 'Svedese', 'Ucraino'
  ]
};

// Stato del form
const formData = reactive({
  firstName: '',
  lastName: '',
  email: '',
  nationality: '',
  country: '',
  preferredLanguage: '',
  alternativeLanguage: '',
  question: '',
  optionalConsent: false,
  mandatoryConsent: false,
});

// Stato degli errori
const errors = reactive({});

// Funzione di validazione e invio
const handleSubmit = () => {
  // Reset errori
  for (const key in errors) {
    delete errors[key];
  }

  // Validazione
  if (!formData.firstName) errors.firstName = 'Il nome è obbligatorio.';
  if (!formData.lastName) errors.lastName = 'Il cognome è obbligatorio.';
  if (!formData.email) {
    errors.email = 'L\'email è obbligatoria.';
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
    errors.email = 'Il formato dell\'email non è valido.';
  }
  if (!formData.nationality) errors.nationality = 'La nazionalità è obbligatoria.';
  if (!formData.country) errors.country = 'Il paese è obbligatorio.';
  if (!formData.preferredLanguage) errors.preferredLanguage = 'La lingua preferita è obbligatoria.';
  if (!formData.alternativeLanguage) errors.alternativeLanguage = 'La lingua alternativa è obbligatoria.';
  if (!formData.question) errors.question = 'Il campo domanda è obbligatorio.';
  if (!formData.mandatoryConsent) errors.mandatoryConsent = 'Il consenso è obbligatorio.';
  if (formData.preferredLanguage && formData.preferredLanguage === formData.alternativeLanguage) {
      errors.alternativeLanguage = 'La lingua alternativa non può essere uguale a quella preferita.'
  }


  // Se non ci sono errori, stampa i dati
  if (Object.keys(errors).length === 0) {
    console.log('--- Richiesta di Assistenza Inviata (Simulazione) ---');
    console.log(JSON.stringify(formData, null, 2));
    alert('Richiesta valida. Controlla la console del browser per vedere i dati.');
  } else {
    console.error('--- Validazione Fallita ---');
    console.error(errors);
  }
};
</script>

<style>
.assistance-form-container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 1.5rem;
}

.form-row {
  display: flex;
  gap: 1rem;
  width: 100%;
}

.form-row .form-group {
  flex: 1;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group-checkbox {
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
}

.form-group-checkbox input {
  margin-right: 0.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  color: #555;
  font-weight: bold;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
  font-size: 1rem;
}

textarea {
  resize: vertical;
}

button[type="submit"] {
  width: 100%;
  padding: 0.85rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.2s;
}

button[type="submit"]:hover {
  background-color: #0056b3;
}

.error-message {
  color: #d93025;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}
</style>