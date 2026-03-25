<template>
  <div class="assistance-form-container">
    <h1>Richiesta di Assistenza</h1>
    <form @submit.prevent="handleSubmit" novalidate>
      <!-- Nome -->
      <div class="form-group">
        <label for="nome">Nome</label>
        <input type="text" id="nome" v-model.trim="form.nome" />
        <p v-if="errors.nome" class="error-message">{{ errors.nome }}</p>
      </div>

      <!-- Cognome -->
      <div class="form-group">
        <label for="cognome">Cognome</label>
        <input type="text" id="cognome" v-model.trim="form.cognome" />
        <p v-if="errors.cognome" class="error-message">{{ errors.cognome }}</p>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email" v-model.trim="form.email" />
        <p v-if="errors.email" class="error-message">{{ errors.email }}</p>
      </div>

      <!-- Nazionalità -->
      <div class="form-group">
        <label for="nazionalita">Nazionalità</label>
        <select id="nazionalita" v-model="form.nazionalita">
          <option disabled value="">Seleziona la nazionalità</option>
          <option v-for="naz in nazionalitaEuropee" :key="naz" :value="naz">{{ naz }}</option>
        </select>
        <p v-if="errors.nazionalita" class="error-message">{{ errors.nazionalita }}</p>
      </div>

      <!-- Paese -->
      <div class="form-group">
        <label for="paese">Paese di residenza</label>
        <select id="paese" v-model="form.paese">
          <option disabled value="">Seleziona il paese</option>
          <option v-for="p in paesiEuropei" :key="p" :value="p">{{ p }}</option>
        </select>
        <p v-if="errors.paese" class="error-message">{{ errors.paese }}</p>
      </div>

      <!-- Lingua Preferita -->
      <div class="form-group">
        <label for="linguaPreferita">Lingua preferita</label>
        <select id="linguaPreferita" v-model="form.linguaPreferita">
          <option disabled value="">Seleziona la lingua</option>
          <option v-for="lang in lingueEuropee" :key="lang" :value="lang">{{ lang }}</option>
        </select>
        <p v-if="errors.linguaPreferita" class="error-message">{{ errors.linguaPreferita }}</p>
      </div>

      <!-- Lingua Alternativa -->
      <div class="form-group">
        <label for="linguaAlternativa">Lingua alternativa (opzionale)</label>
        <select id="linguaAlternativa" v-model="form.linguaAlternativa">
          <option value="">Nessuna</option>
          <option v-for="lang in lingueEuropee" :key="lang" :value="lang">{{ lang }}</option>
        </select>
      </div>

      <!-- Domanda -->
      <div class="form-group">
        <label for="domanda">La tua domanda</label>
        <textarea id="domanda" v-model.trim="form.domanda" rows="5"></textarea>
        <p v-if="errors.domanda" class="error-message">{{ errors.domanda }}</p>
      </div>

      <!-- Consensi -->
      <div class="form-group-checkbox">
        <input type="checkbox" id="consenso1" v-model="form.consenso1" />
        <label for="consenso1">Acconsento al trattamento dei dati per finalità di marketing (facoltativo).</label>
      </div>

      <div class="form-group-checkbox">
        <input type="checkbox" id="consenso2" v-model="form.consenso2" />
        <label for="consenso2">Dichiaro di aver letto l'informativa sulla privacy e acconsento al trattamento dei dati (obbligatorio).</label>
        <p v-if="errors.consenso2" class="error-message">{{ errors.consenso2 }}</p>
      </div>

      <!-- Bottone Invio -->
      <button type="submit">Invia Richiesta</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'AssistanceForm',
  data() {
    return {
      form: {
        nome: '',
        cognome: '',
        email: '',
        nazionalita: '',
        paese: '',
        linguaPreferita: '',
        linguaAlternativa: '',
        domanda: '',
        consenso1: false,
        consenso2: false,
      },
      errors: {},
      paesiEuropei: [
        'Albania', 'Andorra', 'Austria', 'Belgio', 'Bielorussia', 'Bosnia ed Erzegovina', 'Bulgaria', 'Cipro', 'Croazia', 'Danimarca', 'Estonia', 'Finlandia', 'Francia', 'Germania', 'Grecia', 'Irlanda', 'Islanda', 'Italia', 'Lettonia', 'Liechtenstein', 'Lituania', 'Lussemburgo', 'Macedonia del Nord', 'Malta', 'Moldavia', 'Monaco', 'Montenegro', 'Norvegia', 'Paesi Bassi', 'Polonia', 'Portogallo', 'Regno Unito', 'Repubblica Ceca', 'Romania', 'Russia', 'San Marino', 'Serbia', 'Slovacchia', 'Slovenia', 'Spagna', 'Svezia', 'Svizzera', 'Ucraina', 'Ungheria', 'Vaticano'
      ],
      nazionalitaEuropee: [
        'Albanese', 'Andorrana', 'Austriaca', 'Belga', 'Bielorussa', 'Bosniaca', 'Bulgara', 'Ceca', 'Cipriota', 'Croata', 'Danese', 'Estone', 'Finlandese', 'Francese', 'Greca', 'Inglese', 'Irlandese', 'Islandese', 'Italiana', 'Lettone', 'Liechtensteinese', 'Lituana', 'Lussemburghese', 'Macedone', 'Maltese', 'Moldava', 'Monegasca', 'Montenegrina', 'Norvegese', 'Olandese', 'Polacca', 'Portoghese', 'Rumena', 'Russa', 'Sammarinese', 'Serba', 'Slovacca', 'Slovena', 'Spagnola', 'Svedese', 'Svizzera', 'Tedesca', 'Ucraina', 'Ungherese', 'Vaticana'
      ],
      lingueEuropee: [
        'Albanese', 'Bielorusso', 'Bosniaco', 'Bulgaro', 'Catalano', 'Ceco', 'Croato', 'Danese', 'Estone', 'Finlandese', 'Francese', 'Greco', 'Inglese', 'Irlandese', 'Islandese', 'Italiano', 'Lettone', 'Lituano', 'Macedone', 'Maltese', 'Norvegese', 'Olandese', 'Polacco', 'Portoghese', 'Rumeno', 'Russo', 'Serbo', 'Slovacco', 'Sloveno', 'Spagnolo', 'Svedese', 'Tedesco', 'Ucraino', 'Ungherese'
      ],
    };
  },
  methods: {
    validateForm() {
      this.errors = {};
      
      if (!this.form.nome) this.errors.nome = 'Il nome è obbligatorio.';
      if (!this.form.cognome) this.errors.cognome = 'Il cognome è obbligatorio.';
      
      if (!this.form.email) {
        this.errors.email = "L'email è obbligatoria.";
      } else if (!/^\w+([.-]?\w+)*@\w+([.-]?\w+)*(\.\w{2,3})+$/.test(this.form.email)) {
        this.errors.email = "L'indirizzo email non è valido.";
      }

      if (!this.form.nazionalita) this.errors.nazionalita = 'La nazionalità è obbligatoria.';
      if (!this.form.paese) this.errors.paese = 'Il paese è obbligatorio.';
      if (!this.form.linguaPreferita) this.errors.linguaPreferita = 'La lingua preferita è obbligatoria.';
      if (!this.form.domanda) this.errors.domanda = 'Il campo domanda è obbligatorio.';
      if (!this.form.consenso2) this.errors.consenso2 = 'Il consenso è obbligatorio.';

      return Object.keys(this.errors).length === 0;
    },
    handleSubmit() {
      if (this.validateForm()) {
        console.log('--- Dati Form Inviati ---');
        console.log(JSON.stringify(this.form, null, 2));
        alert('Richiesta valida. Controlla la console per i dati.');
      } else {
        console.error('--- Validazione Fallita ---');
        console.log(this.errors);
        alert('Il form contiene errori. Correggili e riprova.');
      }
    },
  },
};
</script>

<style scoped>
.assistance-form-container {
  max-width: 600px;
  margin: 2rem auto;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 1.5rem;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group-checkbox {
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  color: #555;
}

.form-group-checkbox label {
  margin-left: 0.5rem;
  font-weight: normal;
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
  padding: 0.75rem;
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
  color: #d9534f;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}
</style>