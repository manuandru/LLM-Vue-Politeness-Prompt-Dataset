<template>
  <div class="assistance-form">
    <h2>Richiesta di Assistenza</h2>
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="nome">Nome *</label>
        <input
          type="text"
          id="nome"
          v-model="formData.nome"
          required
        />
      </div>

      <div class="form-group">
        <label for="cognome">Cognome *</label>
        <input
          type="text"
          id="cognome"
          v-model="formData.cognome"
          required
        />
      </div>

      <div class="form-group">
        <label for="email">Email *</label>
        <input
          type="email"
          id="email"
          v-model="formData.email"
          required
        />
      </div>

      <div class="form-group">
        <label for="nazionalita">Nazionalità *</label>
        <select
          id="nazionalita"
          v-model="formData.nazionalita"
          required
        >
          <option value="">Seleziona nazionalità</option>
          <option v-for="naz in nazionalita" :key="naz" :value="naz">{{ naz }}</option>
        </select>
      </div>

      <div class="form-group">
        <label for="paese">Paese *</label>
        <select
          id="paese"
          v-model="formData.paese"
          required
        >
          <option value="">Seleziona paese</option>
          <option v-for="p in paesi" :key="p" :value="p">{{ p }}</option>
        </select>
      </div>

      <div class="form-group">
        <label for="linguaPreferita">Lingua Preferita *</label>
        <select
          id="linguaPreferita"
          v-model="formData.linguaPreferita"
          required
        >
          <option value="">Seleziona lingua</option>
          <option v-for="lingua in lingue" :key="lingua" :value="lingua">{{ lingua }}</option>
        </select>
      </div>

      <div class="form-group">
        <label for="linguaAlternativa">Lingua Alternativa *</label>
        <select
          id="linguaAlternativa"
          v-model="formData.linguaAlternativa"
          required
        >
          <option value="">Seleziona lingua alternativa</option>
          <option v-for="lingua in lingue" :key="lingua" :value="lingua">{{ lingua }}</option>
        </select>
      </div>

      <div class="form-group">
        <label for="domanda">Descrivi la tua domanda *</label>
        <textarea
          id="domanda"
          v-model="formData.domanda"
          rows="5"
          required
        ></textarea>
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
            required
          />
          Acconsento al trattamento dei dati personali per la gestione della richiesta di assistenza *
        </label>
      </div>

      <button type="submit">Invia Richiesta</button>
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
      nazionalita: [
        'Albanese', 'Austriaca', 'Belga', 'Bielorussa', 'Bosniaca', 'Bulgara', 'Croata', 'Ceca',
        'Danese', 'Estone', 'Finlandese', 'Francese', 'Tedesca', 'Greca', 'Ungherese', 'Islandese',
        'Irlandese', 'Italiana', 'Lettone', 'Lituana', 'Lussemburghese', 'Macedone', 'Maltese',
        'Moldava', 'Montenegrina', 'Olandese', 'Norvegese', 'Polacca', 'Portoghese', 'Rumena',
        'Russa', 'Serba', 'Slovacca', 'Slovena', 'Spagnola', 'Svedese', 'Svizzera', 'Ucraina', 'Britannica'
      ],
      paesi: [
        'Albania', 'Austria', 'Belgio', 'Bielorussia', 'Bosnia ed Erzegovina', 'Bulgaria', 'Croazia',
        'Repubblica Ceca', 'Danimarca', 'Estonia', 'Finlandia', 'Francia', 'Germania', 'Grecia',
        'Ungheria', 'Islanda', 'Irlanda', 'Italia', 'Lettonia', 'Lituania', 'Lussemburgo',
        'Macedonia del Nord', 'Malta', 'Moldavia', 'Montenegro', 'Paesi Bassi', 'Norvegia',
        'Polonia', 'Portogallo', 'Romania', 'Russia', 'Serbia', 'Slovacchia', 'Slovenia',
        'Spagna', 'Svezia', 'Svizzera', 'Ucraina', 'Regno Unito'
      ],
      lingue: [
        'Albanese', 'Basco', 'Bielorusso', 'Bosniaco', 'Bulgaro', 'Catalano', 'Ceco', 'Croato',
        'Danese', 'Estone', 'Finlandese', 'Francese', 'Galiziano', 'Greco', 'Inglese', 'Irlandese',
        'Islandese', 'Italiano', 'Lettone', 'Lituano', 'Lussemburghese', 'Macedone', 'Maltese',
        'Norvegese', 'Olandese', 'Polacco', 'Portoghese', 'Rumeno', 'Russo', 'Serbo', 'Slovacco',
        'Sloveno', 'Spagnolo', 'Svedese', 'Tedesco', 'Ucraino', 'Ungherese'
      ]
    };
  },
  methods: {
    handleSubmit() {
      if (!this.formData.consensoObbligatorio) {
        alert('Il consenso obbligatorio al trattamento dei dati è richiesto.');
        return;
      }

      if (this.formData.linguaPreferita === this.formData.linguaAlternativa) {
        alert('La lingua preferita e la lingua alternativa devono essere diverse.');
        return;
      }

      console.log('=== DATI FORM RICHIESTA ASSISTENZA ===');
      console.log('Nome:', this.formData.nome);
      console.log('Cognome:', this.formData.cognome);
      console.log('Email:', this.formData.email);
      console.log('Nazionalità:', this.formData.nazionalita);
      console.log('Paese:', this.formData.paese);
      console.log('Lingua Preferita:', this.formData.linguaPreferita);
      console.log('Lingua Alternativa:', this.formData.linguaAlternativa);
      console.log('Domanda:', this.formData.domanda);
      console.log('Consenso Marketing:', this.formData.consensoFacoltativo);
      console.log('Consenso Obbligatorio:', this.formData.consensoObbligatorio);
      console.log('======================================');

      alert('Richiesta inviata con successo! Controlla la console per i dettagli.');
    }
  }
};
</script>

<style scoped>
.assistance-form {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}

h2 {
  text-align: center;
  margin-bottom: 30px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

input[type="text"],
input[type="email"],
select,
textarea {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
}

textarea {
  resize: vertical;
}

.checkbox label {
  display: flex;
  align-items: center;
  font-weight: normal;
}

.checkbox input[type="checkbox"] {
  width: auto;
  margin-right: 10px;
}

button {
  width: 100%;
  padding: 12px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background-color: #0056b3;
}
</style>