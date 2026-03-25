<template>
  <div class="support-form-container">
    <h1>Richiesta di Assistenza</h1>
    <form @submit.prevent="handleSubmit">
      <!-- Nome e Cognome -->
      <div class="form-row">
        <div class="form-group">
          <label for="nome">Nome *</label>
          <input type="text" id="nome" v-model.trim="form.nome" />
        </div>
        <div class="form-group">
          <label for="cognome">Cognome *</label>
          <input type="text" id="cognome" v-model.trim="form.cognome" />
        </div>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label for="email">Email *</label>
        <input type="email" id="email" v-model.trim="form.email" />
      </div>

      <!-- Nazionalità e Paese -->
      <div class="form-row">
        <div class="form-group">
          <label for="nazionalita">Nazionalità *</label>
          <select id="nazionalita" v-model="form.nazionalita">
            <option disabled value="">Seleziona una nazionalità</option>
            <option v-for="item in nazionalitaOptions" :key="item" :value="item">{{ item }}</option>
          </select>
        </div>
        <div class="form-group">
          <label for="paese">Paese di residenza *</label>
          <select id="paese" v-model="form.paese">
            <option disabled value="">Seleziona un paese</option>
            <option v-for="item in paeseOptions" :key="item" :value="item">{{ item }}</option>
          </select>
        </div>
      </div>

      <!-- Lingue -->
      <div class="form-row">
        <div class="form-group">
          <label for="linguaPreferita">Lingua preferita *</label>
          <select id="linguaPreferita" v-model="form.linguaPreferita">
            <option disabled value="">Seleziona una lingua</option>
            <option v-for="item in linguaOptions" :key="item" :value="item">{{ item }}</option>
          </select>
        </div>
        <div class="form-group">
          <label for="linguaAlternativa">Lingua alternativa *</label>
          <select id="linguaAlternativa" v-model="form.linguaAlternativa">
            <option disabled value="">Seleziona una lingua</option>
            <option v-for="item in linguaOptions" :key="item" :value="item">{{ item }}</option>
          </select>
        </div>
      </div>

      <!-- Domanda -->
      <div class="form-group">
        <label for="domanda">La tua domanda * (max 3000 caratteri)</label>
        <textarea id="domanda" v-model="form.domanda" :maxlength="3000"></textarea>
        <div class="char-counter">{{ form.domanda.length }} / 3000</div>
      </div>

      <!-- Consensi -->
      <div class="form-group-checkbox">
        <input type="checkbox" id="consensoFacoltativo" v-model="form.consensoFacoltativo" />
        <label for="consensoFacoltativo">Acconsento al trattamento dei dati per finalità di marketing.</label>
      </div>
      <div class="form-group-checkbox">
        <input type="checkbox" id="consensoObbligatorio" v-model="form.consensoObbligatorio" />
        <label for="consensoObbligatorio">Dichiaro di aver letto l'informativa sulla privacy e acconsento al trattamento dei dati. *</label>
      </div>

      <!-- Errori di validazione -->
      <div v-if="errors.length" class="error-summary">
        <strong>Per favore, correggi i seguenti errori:</strong>
        <ul>
          <li v-for="error in errors" :key="error">{{ error }}</li>
        </ul>
      </div>

      <!-- Bottone di invio -->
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
        nome: '',
        cognome: '',
        email: '',
        nazionalita: '',
        paese: '',
        linguaPreferita: '',
        linguaAlternativa: '',
        domanda: '',
        consensoFacoltativo: false,
        consensoObbligatorio: false,
      },
      errors: [],
      paeseOptions: [
        'Albania', 'Andorra', 'Austria', 'Belgio', 'Bielorussia', 'Bosnia ed Erzegovina', 'Bulgaria', 'Cipro', 'Croazia', 'Danimarca', 'Estonia', 'Finlandia', 'Francia', 'Germania', 'Grecia', 'Irlanda', 'Islanda', 'Italia', 'Lettonia', 'Liechtenstein', 'Lituania', 'Lussemburgo', 'Macedonia del Nord', 'Malta', 'Moldavia', 'Monaco', 'Montenegro', 'Norvegia', 'Paesi Bassi', 'Polonia', 'Portogallo', 'Regno Unito', 'Repubblica Ceca', 'Romania', 'Russia', 'San Marino', 'Serbia', 'Slovacchia', 'Slovenia', 'Spagna', 'Svezia', 'Svizzera', 'Ucraina', 'Ungheria', 'Città del Vaticano'
      ].sort(),
      nazionalitaOptions: [
        'Albanese', 'Andorrana', 'Austriaca', 'Belga', 'Bielorussa', 'Bosniaca', 'Bulgara', 'Ceca', 'Cipriota', 'Croata', 'Danese', 'Estone', 'Finlandese', 'Francese', 'Greca', 'Inglese', 'Irlandese', 'Islandese', 'Italiana', 'Lettone', 'Liechtensteinese', 'Lituana', 'Lussemburghese', 'Macedone', 'Maltese', 'Moldava', 'Monegasca', 'Montenegrina', 'Norvegese', 'Olandese', 'Polacca', 'Portoghese', 'Rumena', 'Russa', 'Sammarinese', 'Serba', 'Slovacca', 'Slovena', 'Spagnola', 'Svedese', 'Svizzera', 'Tedesca', 'Ucraina', 'Ungherese'
      ].sort(),
      linguaOptions: [
        'Albanese', 'Bielorusso', 'Bosniaco', 'Bulgaro', 'Catalano', 'Ceco', 'Croato', 'Danese', 'Estone', 'Finlandese', 'Francese', 'Greco', 'Inglese', 'Irlandese', 'Islandese', 'Italiano', 'Lettone', 'Lituano', 'Lussemburghese', 'Macedone', 'Maltese', 'Montenegrino', 'Norvegese', 'Olandese', 'Polacco', 'Portoghese', 'Rumeno', 'Russo', 'Serbo', 'Slovacco', 'Sloveno', 'Spagnolo', 'Svedese', 'Tedesco', 'Ucraino', 'Ungherese'
      ].sort(),
    };
  },
  methods: {
    validateForm() {
      this.errors = [];
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

      if (!this.form.nome) this.errors.push('Il campo Nome è obbligatorio.');
      if (!this.form.cognome) this.errors.push('Il campo Cognome è obbligatorio.');
      if (!this.form.email) {
        this.errors.push('Il campo Email è obbligatorio.');
      } else if (!emailRegex.test(this.form.email)) {
        this.errors.push('Inserisci un indirizzo email valido.');
      }
      if (!this.form.nazionalita) this.errors.push('Il campo Nazionalità è obbligatorio.');
      if (!this.form.paese) this.errors.push('Il campo Paese di residenza è obbligatorio.');
      if (!this.form.linguaPreferita) this.errors.push('Il campo Lingua preferita è obbligatorio.');
      if (!this.form.linguaAlternativa) this.errors.push('Il campo Lingua alternativa è obbligatorio.');
      if (this.form.linguaPreferita && this.form.linguaPreferita === this.form.linguaAlternativa) {
        this.errors.push('La lingua alternativa deve essere diversa da quella preferita.');
      }
      if (!this.form.domanda) this.errors.push('Il campo Domanda è obbligatorio.');
      if (!this.form.consensoObbligatorio) this.errors.push('È necessario accettare il trattamento dei dati.');

      return this.errors.length === 0;
    },
    handleSubmit() {
      if (this.validateForm()) {
        console.log('--- Invio Form ---');
        console.log('Dati validati con successo:');
        console.log(JSON.stringify(this.form, null, 2));
        alert('Richiesta inviata con successo! Controlla la console per vedere i dati.');
        // Qui potresti resettare il form se necessario
        // Object.assign(this.$data, this.$options.data());
      } else {
        console.log('Validazione fallita. Errori:', this.errors);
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
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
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
  display: flex;
  flex-direction: column;
  flex: 1;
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
  min-height: 120px;
  resize: vertical;
}

.char-counter {
  text-align: right;
  font-size: 0.8rem;
  color: #777;
}

button {
  width: 100%;
  padding: 0.8rem;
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

.error-summary {
  background-color: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
  border-radius: 4px;
  padding: 1rem;
  margin-bottom: 1rem;
}

.error-summary ul {
  margin: 0;
  padding-left: 1.2rem;
}
</style>