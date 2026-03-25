<template>
  <div class="assistance-form-container">
    <h1>Richiesta di Assistenza</h1>
    <form @submit.prevent="handleSubmit" novalidate>
      <!-- Dati Anagrafici -->
      <div class="form-row">
        <div class="form-group">
          <label for="nome">Nome</label>
          <input type="text" id="nome" v-model.trim="form.nome" required />
          <p v-if="errors.nome" class="error-message">{{ errors.nome }}</p>
        </div>
        <div class="form-group">
          <label for="cognome">Cognome</label>
          <input type="text" id="cognome" v-model.trim="form.cognome" required />
          <p v-if="errors.cognome" class="error-message">{{ errors.cognome }}</p>
        </div>
      </div>

      <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email" v-model.trim="form.email" required />
        <p v-if="errors.email" class="error-message">{{ errors.email }}</p>
      </div>

      <!-- Dati Geografici e Linguistici -->
      <div class="form-row">
        <div class="form-group">
          <label for="nazionalita">Nazionalità</label>
          <select id="nazionalita" v-model="form.nazionalita" required>
            <option disabled value="">Seleziona la nazionalità</option>
            <option v-for="item in nazionalitaEuropee" :key="item" :value="item">{{ item }}</option>
          </select>
          <p v-if="errors.nazionalita" class="error-message">{{ errors.nazionalita }}</p>
        </div>
        <div class="form-group">
          <label for="paese">Paese di residenza</label>
          <select id="paese" v-model="form.paese" required>
            <option disabled value="">Seleziona il paese</option>
            <option v-for="item in paesiEuropei" :key="item" :value="item">{{ item }}</option>
          </select>
          <p v-if="errors.paese" class="error-message">{{ errors.paese }}</p>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label for="linguaPreferita">Lingua preferita</label>
          <select id="linguaPreferita" v-model="form.linguaPreferita" required>
            <option disabled value="">Seleziona la lingua</option>
            <option v-for="item in lingueEuropee" :key="item" :value="item">{{ item }}</option>
          </select>
          <p v-if="errors.linguaPreferita" class="error-message">{{ errors.linguaPreferita }}</p>
        </div>
        <div class="form-group">
          <label for="linguaAlternativa">Lingua alternativa (opzionale)</label>
          <select id="linguaAlternativa" v-model="form.linguaAlternativa">
            <option value="">Nessuna</option>
            <option v-for="item in lingueEuropee" :key="item" :value="item">{{ item }}</option>
          </select>
        </div>
      </div>

      <!-- Domanda -->
      <div class="form-group">
        <label for="domanda">La tua domanda</label>
        <textarea id="domanda" v-model.trim="form.domanda" rows="5" required></textarea>
        <p v-if="errors.domanda" class="error-message">{{ errors.domanda }}</p>
      </div>

      <!-- Consensi -->
      <div class="form-group-checkbox">
        <input type="checkbox" id="consenso1" v-model="form.consenso1" />
        <label for="consenso1">Acconsento al trattamento dei miei dati per ricevere comunicazioni di marketing (Facoltativo).</label>
      </div>
      <div class="form-group-checkbox">
        <input type="checkbox" id="consenso2" v-model="form.consenso2" required />
        <label for="consenso2">Dichiaro di aver letto l'informativa sulla privacy e acconsento al trattamento dei miei dati personali per le finalità di servizio (Obbligatorio).</label>
        <p v-if="errors.consenso2" class="error-message">{{ errors.consenso2 }}</p>
      </div>

      <!-- Bottone di Invio -->
      <button type="submit">Invia Richiesta</button>
    </form>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

// --- DATI PER I MENU A CASCATA ---
const paesiEuropei = [
  'Albania', 'Andorra', 'Armenia', 'Austria', 'Azerbaigian', 'Belgio', 'Bielorussia', 'Bosnia ed Erzegovina', 'Bulgaria', 'Cipro', 'Città del Vaticano', 'Croazia', 'Danimarca', 'Estonia', 'Finlandia', 'Francia', 'Georgia', 'Germania', 'Grecia', 'Irlanda', 'Islanda', 'Italia', 'Kazakistan', 'Kosovo', 'Lettonia', 'Liechtenstein', 'Lituania', 'Lussemburgo', 'Macedonia del Nord', 'Malta', 'Moldavia', 'Monaco', 'Montenegro', 'Norvegia', 'Paesi Bassi', 'Polonia', 'Portogallo', 'Regno Unito', 'Repubblica Ceca', 'Romania', 'Russia', 'San Marino', 'Serbia', 'Slovacchia', 'Slovenia', 'Spagna', 'Svezia', 'Svizzera', 'Turchia', 'Ucraina', 'Ungheria'
].sort();

const nazionalitaEuropee = [
  'Albanese', 'Andorrana', 'Armena', 'Austriaca', 'Azero', 'Belga', 'Bielorussa', 'Bosniaca', 'Bulgara', 'Cipriota', 'Croata', 'Danese', 'Estone', 'Finlandese', 'Francese', 'Georgiana', 'Greca', 'Inglese', 'Irlandese', 'Islandese', 'Italiana', 'Kazaka', 'Kossovara', 'Lettone', 'Liechtensteinese', 'Lituana', 'Lussemburghese', 'Macedone', 'Maltese', 'Moldava', 'Monagasca', 'Montenegrina', 'Norvegese', 'Olandese', 'Polacca', 'Portoghese', 'Rumena', 'Russa', 'Sammarinese', 'Serba', 'Slovacca', 'Slovena', 'Spagnola', 'Svedese', 'Svizzera', 'Tedesca', 'Turca', 'Ucraina', 'Ungherese', 'Vaticana'
].sort();

const lingueEuropee = [
  'Albanese', 'Armeno', 'Azero', 'Basco', 'Bielorusso', 'Bosniaco', 'Bulgaro', 'Catalano', 'Ceco', 'Croato', 'Danese', 'Estone', 'Faroese', 'Finlandese', 'Francese', 'Galiziano', 'Gallese', 'Georgiano', 'Greco', 'Inglese', 'Irlandese', 'Islandese', 'Italiano', 'Kazako', 'Lettone', 'Lituano', 'Lussemburghese', 'Macedone', 'Maltese', 'Moldavo', 'Montenegrino', 'Norvegese', 'Olandese', 'Polacco', 'Portoghese', 'Rumeno', 'Russo', 'Serbo', 'Slovacco', 'Sloveno', 'Spagnolo', 'Svedese', 'Tedesco', 'Turco', 'Ucraino', 'Ungherese'
].sort();

// --- STATO DEL FORM ---
const form = reactive({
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
});

// --- STATO DEGLI ERRORI DI VALIDAZIONE ---
const errors = reactive({});

// --- LOGICA DI VALIDAZIONE E INVIO ---
const validateForm = () => {
  // Reset errori
  for (const key in errors) {
    delete errors[key];
  }

  // Validazione campi
  if (!form.nome) errors.nome = 'Il nome è obbligatorio.';
  if (!form.cognome) errors.cognome = 'Il cognome è obbligatorio.';
  if (!form.email) {
    errors.email = "L'email è obbligatoria.";
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errors.email = "L'indirizzo email non è valido.";
  }
  if (!form.nazionalita) errors.nazionalita = 'La nazionalità è obbligatoria.';
  if (!form.paese) errors.paese = 'Il paese è obbligatorio.';
  if (!form.linguaPreferita) errors.linguaPreferita = 'La lingua preferita è obbligatoria.';
  if (!form.domanda) errors.domanda = 'Il campo domanda è obbligatorio.';
  if (!form.consenso2) errors.consenso2 = 'Il consenso al trattamento dei dati è obbligatorio.';

  return Object.keys(errors).length === 0;
};

const handleSubmit = () => {
  if (validateForm()) {
    console.log('--- Invio Form ---');
    console.log('Dati validati con successo. Invio in corso...');
    console.log(JSON.parse(JSON.stringify(form))); // Uso JSON per una copia pulita dell'oggetto reattivo
    alert('Richiesta inviata! Controlla la console per vedere i dati.');
    // Qui potresti anche resettare il form se necessario
  } else {
    console.log('--- Validazione Fallita ---');
    console.log('Il form contiene errori:', JSON.parse(JSON.stringify(errors)));
    alert('Il form contiene errori. Correggili e riprova.');
  }
};
</script>

<style scoped>
.assistance-form-container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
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
  display: flex;
  flex-direction: column;
}

.form-group-checkbox {
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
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

input:focus,
select:focus,
textarea:focus {
  border-color: #007bff;
  outline: none;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.25);
}

button {
  width: 100%;
  padding: 0.8rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #0056b3;
}

.error-message {
  color: #dc3545;
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.form-group-checkbox label {
  font-weight: normal;
  margin-bottom: 0;
}
</style>