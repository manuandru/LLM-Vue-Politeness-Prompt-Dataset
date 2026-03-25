<template>
  <div class="support-form-container">
    <h1>Richiesta di Assistenza</h1>
    <form @submit.prevent="handleSubmit">
      <!-- Nome -->
      <div class="form-group">
        <label for="nome">Nome *</label>
        <input type="text" id="nome" v-model.trim="form.nome" required>
      </div>

      <!-- Cognome -->
      <div class="form-group">
        <label for="cognome">Cognome *</label>
        <input type="text" id="cognome" v-model.trim="form.cognome" required>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label for="email">Email *</label>
        <input type="email" id="email" v-model.trim="form.email" required>
      </div>

      <!-- Nazionalità -->
      <div class="form-group">
        <label for="nazionalita">Nazionalità *</label>
        <select id="nazionalita" v-model="form.nazionalita" required>
          <option disabled value="">Seleziona una nazionalità</option>
          <option v-for="nat in nationalities" :key="nat" :value="nat">{{ nat }}</option>
        </select>
      </div>

      <!-- Paese -->
      <div class="form-group">
        <label for="paese">Paese di residenza *</label>
        <select id="paese" v-model="form.paese" required>
          <option disabled value="">Seleziona un paese</option>
          <option v-for="country in europeanCountries" :key="country" :value="country">{{ country }}</option>
        </select>
      </div>

      <!-- Lingua Preferita -->
      <div class="form-group">
        <label for="linguaPreferita">Lingua preferita *</label>
        <select id="linguaPreferita" v-model="form.linguaPreferita" required>
          <option disabled value="">Seleziona una lingua</option>
          <option v-for="lang in languages" :key="lang" :value="lang">{{ lang }}</option>
        </select>
      </div>

      <!-- Lingua Alternativa -->
      <div class="form-group">
        <label for="linguaAlternativa">Lingua alternativa *</label>
        <select id="linguaAlternativa" v-model="form.linguaAlternativa" required>
          <option disabled value="">Seleziona una lingua</option>
          <option v-for="lang in languages" :key="lang" :value="lang">{{ lang }}</option>
        </select>
      </div>

      <!-- Domanda -->
      <div class="form-group">
        <label for="domanda">La tua domanda (max 3000 caratteri) *</label>
        <textarea id="domanda" v-model="form.domanda" :maxlength="3000" required></textarea>
        <div class="char-counter">{{ form.domanda.length }} / 3000</div>
      </div>

      <!-- Consenso Facoltativo -->
      <div class="form-group-checkbox">
        <input type="checkbox" id="consensoFacoltativo" v-model="form.consensoFacoltativo">
        <label for="consensoFacoltativo">Acconsento al trattamento dei dati per finalità di marketing.</label>
      </div>

      <!-- Consenso Obbligatorio -->
      <div class="form-group-checkbox">
        <input type="checkbox" id="consensoObbligatorio" v-model="form.consensoObbligatorio" required>
        <label for="consensoObbligatorio">Dichiaro di aver letto l'informativa sulla privacy e acconsento al trattamento dei miei dati personali. *</label>
      </div>

      <!-- Bottone di Invio -->
      <div class="form-group">
        <button type="submit">Invia Richiesta</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// Dati per i menu a cascata
const europeanCountries = ref([
  'Austria', 'Belgio', 'Bulgaria', 'Cipro', 'Croazia', 'Danimarca', 'Estonia',
  'Finlandia', 'Francia', 'Germania', 'Grecia', 'Irlanda', 'Italia', 'Lettonia',
  'Lituania', 'Lussemburgo', 'Malta', 'Paesi Bassi', 'Polonia', 'Portogallo',
  'Repubblica Ceca', 'Romania', 'Slovacchia', 'Slovenia', 'Spagna', 'Svezia', 'Ungheria'
]);

const nationalities = ref([
  'Austriaca', 'Belga', 'Bulgara', 'Cipriota', 'Croata', 'Danese', 'Estone',
  'Finlandese', 'Francese', 'Tedesca', 'Greca', 'Irlandese', 'Italiana', 'Lettone',
  'Lituana', 'Lussemburghese', 'Maltese', 'Olandese', 'Polacca', 'Portoghese',
  'Ceca', 'Rumena', 'Slovacca', 'Slovena', 'Spagnola', 'Svedese', 'Ungherese'
]);

const languages = ref([
  'Bulgaro', 'Croato', 'Ceco', 'Danese', 'Olandese', 'Inglese', 'Estone', 'Finlandese',
  'Francese', 'Tedesco', 'Greco', 'Ungherese', 'Irlandese', 'Italiano', 'Lettone',
  'Lituano', 'Maltese', 'Polacco', 'Portoghese', 'Rumeno', 'Slovacco', 'Sloveno',
  'Spagnolo', 'Svedese'
]);

// Stato del form
const form = ref({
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
});

// Funzione di validazione e invio
const handleSubmit = () => {
  // Validazione semplice (i campi required sono già gestiti da HTML5)
  if (!form.value.consensoObbligatorio) {
    alert('È necessario accettare il consenso obbligatorio per il trattamento dei dati.');
    return;
  }

  if (form.value.linguaPreferita === form.value.linguaAlternativa) {
    alert('La lingua preferita e quella alternativa non possono coincidere.');
    return;
  }

  // Se la validazione è superata, stampa i dati in console
  console.log('Dati del form inviati:');
  console.log(JSON.stringify(form.value, null, 2));
  alert('Richiesta inviata con successo! Controlla la console per vedere i dati.');
};
</script>

<style scoped>
.support-form-container {
  max-width: 600px;
  margin: 2rem auto;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
}

h1 {
  text-align: center;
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

.form-group-checkbox input {
  margin-right: 0.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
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
}

textarea {
  resize: vertical;
  min-height: 100px;
}

.char-counter {
  text-align: right;
  font-size: 0.8rem;
  color: #666;
}

button {
  width: 100%;
  padding: 0.75rem;
  border: none;
  border-radius: 4px;
  background-color: #007bff;
  color: white;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #0056b3;
}
</style>