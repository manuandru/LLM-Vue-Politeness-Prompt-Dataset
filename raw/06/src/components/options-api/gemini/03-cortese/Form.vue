<template>
  <div class="support-form-container">
    <h1>Richiesta di Assistenza</h1>
    <form @submit.prevent="handleSubmit">
      <!-- Nome e Cognome -->
      <div class="form-row">
        <div class="form-group">
          <label for="firstName">Nome *</label>
          <input type="text" id="firstName" v-model.trim="form.firstName" />
          <p v-if="errors.firstName" class="error">{{ errors.firstName }}</p>
        </div>
        <div class="form-group">
          <label for="lastName">Cognome *</label>
          <input type="text" id="lastName" v-model.trim="form.lastName" />
          <p v-if="errors.lastName" class="error">{{ errors.lastName }}</p>
        </div>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label for="email">Email *</label>
        <input type="email" id="email" v-model.trim="form.email" />
        <p v-if="errors.email" class="error">{{ errors.email }}</p>
      </div>

      <!-- Nazionalità e Paese -->
      <div class="form-row">
        <div class="form-group">
          <label for="nationality">Nazionalità *</label>
          <select id="nationality" v-model="form.nationality">
            <option disabled value="">Seleziona una nazionalità</option>
            <option v-for="nat in nationalities" :key="nat" :value="nat">{{ nat }}</option>
          </select>
          <p v-if="errors.nationality" class="error">{{ errors.nationality }}</p>
        </div>
        <div class="form-group">
          <label for="country">Paese di residenza *</label>
          <select id="country" v-model="form.country">
            <option disabled value="">Seleziona un paese</option>
            <option v-for="c in countries" :key="c" :value="c">{{ c }}</option>
          </select>
          <p v-if="errors.country" class="error">{{ errors.country }}</p>
        </div>
      </div>

      <!-- Lingue -->
      <div class="form-row">
        <div class="form-group">
          <label for="preferredLanguage">Lingua preferita *</label>
          <select id="preferredLanguage" v-model="form.preferredLanguage">
            <option disabled value="">Seleziona una lingua</option>
            <option v-for="lang in languages" :key="lang" :value="lang">{{ lang }}</option>
          </select>
          <p v-if="errors.preferredLanguage" class="error">{{ errors.preferredLanguage }}</p>
        </div>
        <div class="form-group">
          <label for="alternativeLanguage">Lingua alternativa *</label>
          <select id="alternativeLanguage" v-model="form.alternativeLanguage">
            <option disabled value="">Seleziona una lingua</option>
            <option v-for="lang in languages" :key="lang" :value="lang">{{ lang }}</option>
          </select>
          <p v-if="errors.alternativeLanguage" class="error">{{ errors.alternativeLanguage }}</p>
        </div>
      </div>

      <!-- Domanda -->
      <div class="form-group">
        <label for="question">La tua domanda *</label>
        <textarea id="question" v-model.trim="form.question" rows="5"></textarea>
        <p v-if="errors.question" class="error">{{ errors.question }}</p>
      </div>

      <!-- Consensi -->
      <div class="form-group">
        <div class="consent-item">
          <input type="checkbox" id="consent1" v-model="form.consent1" />
          <label for="consent1">Acconsento al trattamento dei miei dati per ricevere newsletter (Facoltativo)</label>
        </div>
        <div class="consent-item">
          <input type="checkbox" id="consent2" v-model="form.consent2" />
          <label for="consent2">Dichiaro di aver letto l'informativa sulla privacy e acconsento al trattamento dei dati *</label>
        </div>
        <p v-if="errors.consent2" class="error">{{ errors.consent2 }}</p>
      </div>

      <!-- Bottone -->
      <button type="submit">Invia Richiesta</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'SupportForm',
  data() {
    return {
      form: {
        firstName: '',
        lastName: '',
        email: '',
        nationality: '',
        country: '',
        preferredLanguage: '',
        alternativeLanguage: '',
        question: '',
        consent1: false,
        consent2: false,
      },
      errors: {},
      countries: [
        'Albania', 'Andorra', 'Armenia', 'Austria', 'Azerbaigian', 'Belgio', 'Bielorussia', 'Bosnia ed Erzegovina', 
        'Bulgaria', 'Cipro', 'Croazia', 'Danimarca', 'Estonia', 'Finlandia', 'Francia', 'Georgia', 'Germania', 
        'Grecia', 'Irlanda', 'Islanda', 'Italia', 'Kazakistan', 'Lettonia', 'Liechtenstein', 'Lituania', 
        'Lussemburgo', 'Macedonia del Nord', 'Malta', 'Moldavia', 'Monaco', 'Montenegro', 'Norvegia', 'Paesi Bassi', 
        'Polonia', 'Portogallo', 'Regno Unito', 'Repubblica Ceca', 'Romania', 'Russia', 'San Marino', 'Serbia', 
        'Slovacchia', 'Slovenia', 'Spagna', 'Svezia', 'Svizzera', 'Turchia', 'Ucraina', 'Ungheria', 'Città del Vaticano'
      ],
      nationalities: [
        'Albanese', 'Andorrana', 'Armena', 'Austriaca', 'Azero', 'Belga', 'Bielorussa', 'Bosniaca', 
        'Bulgara', 'Cipriota', 'Croata', 'Danese', 'Estone', 'Finlandese', 'Francese', 'Georgiana', 'Tedesca', 
        'Greca', 'Irlandese', 'Islandese', 'Italiana', 'Kazaka', 'Lettone', 'Liechtensteinese', 'Lituana', 
        'Lussemburghese', 'Macedone', 'Maltese', 'Moldava', 'Monegasca', 'Montenegrina', 'Norvegese', 'Olandese', 
        'Polacca', 'Portoghese', 'Britannica', 'Ceca', 'Rumena', 'Russa', 'Sammarinese', 'Serba', 
        'Slovacca', 'Slovena', 'Spagnola', 'Svedese', 'Svizzera', 'Turca', 'Ucraina', 'Ungherese', 'Vaticana'
      ],
      languages: [
        'Albanese', 'Armeno', 'Azero', 'Bielorusso', 'Bosniaco', 'Bulgaro', 'Catalano', 'Croato', 'Ceco', 'Danese', 
        'Olandese', 'Inglese', 'Estone', 'Finlandese', 'Francese', 'Georgiano', 'Tedesco', 'Greco', 'Ungherese', 
        'Islandese', 'Irlandese', 'Italiano', 'Kazako', 'Lettone', 'Lituano', 'Macedone', 'Maltese', 'Moldavo', 
        'Montenegrino', 'Norvegese', 'Polacco', 'Portoghese', 'Rumeno', 'Russo', 'Serbo', 'Slovacco', 'Sloveno', 
        'Spagnolo', 'Svedese', 'Turco', 'Ucraino'
      ],
    };
  },
  methods: {
    validateForm() {
      this.errors = {};
      if (!this.form.firstName) this.errors.firstName = 'Il nome è obbligatorio.';
      if (!this.form.lastName) this.errors.lastName = 'Il cognome è obbligatorio.';
      if (!this.form.email) {
        this.errors.email = "L'email è obbligatoria.";
      } else if (!/^\S+@\S+\.\S+$/.test(this.form.email)) {
        this.errors.email = "L'email non è valida.";
      }
      if (!this.form.nationality) this.errors.nationality = 'La nazionalità è obbligatoria.';
      if (!this.form.country) this.errors.country = 'Il paese è obbligatorio.';
      if (!this.form.preferredLanguage) this.errors.preferredLanguage = 'La lingua preferita è obbligatoria.';
      if (!this.form.alternativeLanguage) this.errors.alternativeLanguage = 'La lingua alternativa è obbligatoria.';
      if (!this.form.question) this.errors.question = 'Il campo domanda è obbligatorio.';
      if (!this.form.consent2) this.errors.consent2 = 'Il consenso è obbligatorio.';

      return Object.keys(this.errors).length === 0;
    },
    handleSubmit() {
      if (this.validateForm()) {
        console.log('Dati del form validi. Invio in corso...');
        console.log(JSON.stringify(this.form, null, 2));
        alert('Richiesta inviata con successo! Controlla la console per i dati.');
        // Qui potresti resettare il form se lo desideri
        // Object.assign(this.$data, this.$options.data());
      } else {
        console.log('Validazione fallita. Correggi gli errori.');
      }
    },
  },
};
</script>

<style scoped>
.support-form-container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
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

.form-group {
  margin-bottom: 1rem;
  flex: 1;
  display: flex;
  flex-direction: column;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  color: #555;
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

button {
  width: 100%;
  padding: 0.75rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #0056b3;
}

.error {
  color: #d9534f;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.consent-item {
  display: flex;
  align-items: center;
  margin-bottom: 0.5rem;
}

.consent-item input[type="checkbox"] {
  margin-right: 0.5rem;
}

.consent-item label {
  margin-bottom: 0;
  font-weight: normal;
}
</style>