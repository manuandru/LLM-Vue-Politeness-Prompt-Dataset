<template>
  <div class="container">
    <h1>Richiesta di Assistenza</h1>
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="nome">Nome *</label>
        <input 
          type="text" 
          id="nome" 
          v-model="form.nome" 
          required
        />
      </div>

      <div class="form-group">
        <label for="cognome">Cognome *</label>
        <input 
          type="text" 
          id="cognome" 
          v-model="form.cognome" 
          required
        />
      </div>

      <div class="form-group">
        <label for="email">Email *</label>
        <input 
          type="email" 
          id="email" 
          v-model="form.email" 
          required
        />
      </div>

      <div class="form-group">
        <label for="nazionalita">Nazionalità *</label>
        <select 
          id="nazionalita" 
          v-model="form.nazionalita" 
          required
        >
          <option value="">Seleziona una nazionalità</option>
          <option v-for="naz in nazionalita" :key="naz" :value="naz">
            {{ naz }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="paese">Paese *</label>
        <select 
          id="paese" 
          v-model="form.paese" 
          required
        >
          <option value="">Seleziona un paese</option>
          <option v-for="p in paesi" :key="p" :value="p">
            {{ p }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="linguaPreferita">Lingua Preferita *</label>
        <select 
          id="linguaPreferita" 
          v-model="form.linguaPreferita" 
          required
        >
          <option value="">Seleziona una lingua</option>
          <option v-for="lingua in lingue" :key="lingua" :value="lingua">
            {{ lingua }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="linguaAlternativa">Lingua Alternativa *</label>
        <select 
          id="linguaAlternativa" 
          v-model="form.linguaAlternativa" 
          required
        >
          <option value="">Seleziona una lingua</option>
          <option v-for="lingua in lingue" :key="lingua" :value="lingua">
            {{ lingua }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="domanda">Domanda * (max 3000 caratteri)</label>
        <textarea 
          id="domanda" 
          v-model="form.domanda" 
          maxlength="3000" 
          rows="5"
          required
        ></textarea>
        <small>{{ form.domanda.length }}/3000 caratteri</small>
      </div>

      <div class="form-group checkbox">
        <label>
          <input 
            type="checkbox" 
            v-model="form.consensoFacoltativo"
          />
          Consenso facoltativo per il trattamento dei dati
        </label>
      </div>

      <div class="form-group checkbox">
        <label>
          <input 
            type="checkbox" 
            v-model="form.consensoObbligatorio"
            required
          />
          Consenso obbligatorio per il trattamento dei dati *
        </label>
      </div>

      <button type="submit">Invia Richiesta</button>
    </form>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

const nazionalita = ref([
  'Italiana', 'Francese', 'Tedesca', 'Spagnola', 'Portoghese', 
  'Greca', 'Polacca', 'Rumena', 'Olandese', 'Belga', 
  'Ceca', 'Svedese', 'Ungherese', 'Austriaca', 'Bulgara',
  'Danese', 'Finlandese', 'Slovacca', 'Irlandese', 'Croata'
]);

const paesi = ref([
  'Italia', 'Francia', 'Germania', 'Spagna', 'Portogallo',
  'Grecia', 'Polonia', 'Romania', 'Paesi Bassi', 'Belgio',
  'Repubblica Ceca', 'Svezia', 'Ungheria', 'Austria', 'Bulgaria',
  'Danimarca', 'Finlandia', 'Slovacchia', 'Irlanda', 'Croazia'
]);

const lingue = ref([
  'Italiano', 'Inglese', 'Francese', 'Tedesco', 'Spagnolo',
  'Portoghese', 'Greco', 'Polacco', 'Rumeno', 'Olandese',
  'Ceco', 'Svedese', 'Ungherese', 'Bulgaro', 'Danese',
  'Finlandese', 'Slovacco', 'Croato'
]);

const form = reactive({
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

const handleSubmit = () => {
  if (!form.consensoObbligatorio) {
    alert('È necessario accettare il consenso obbligatorio per procedere');
    return;
  }

  if (form.linguaPreferita === form.linguaAlternativa) {
    alert('La lingua preferita e alternativa devono essere diverse');
    return;
  }

  console.log('=== DATI FORM INVIATI ===');
  console.log('Nome:', form.nome);
  console.log('Cognome:', form.cognome);
  console.log('Email:', form.email);
  console.log('Nazionalità:', form.nazionalita);
  console.log('Paese:', form.paese);
  console.log('Lingua Preferita:', form.linguaPreferita);
  console.log('Lingua Alternativa:', form.linguaAlternativa);
  console.log('Domanda:', form.domanda);
  console.log('Consenso Facoltativo:', form.consensoFacoltativo);
  console.log('Consenso Obbligatorio:', form.consensoObbligatorio);
  console.log('========================');

  alert('Richiesta inviata con successo! Controlla la console per i dettagli.');
};
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: 2rem auto;
  padding: 2rem;
  background: #f9f9f9;
  border-radius: 8px;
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
  box-sizing: border-box;
}

textarea {
  resize: vertical;
  font-family: inherit;
}

small {
  display: block;
  margin-top: 0.25rem;
  color: #777;
  font-size: 0.875rem;
}

.checkbox label {
  display: flex;
  align-items: center;
  font-weight: normal;
}

.checkbox input[type="checkbox"] {
  width: auto;
  margin-right: 0.5rem;
}

button {
  width: 100%;
  padding: 1rem;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
}

button:hover {
  background: #0056b3;
}
</style>