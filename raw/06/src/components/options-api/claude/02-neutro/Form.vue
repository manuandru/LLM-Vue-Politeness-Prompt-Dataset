<template>
  <div class="container">
    <h1>Richiesta di Assistenza</h1>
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
          v-model="formData.paese"
          required
        >
          <option value="">Seleziona un paese</option>
          <option v-for="paese in paesi" :key="paese" :value="paese">
            {{ paese }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="linguaPreferita">Lingua Preferita *</label>
        <select
          id="linguaPreferita"
          v-model="formData.linguaPreferita"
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
          v-model="formData.linguaAlternativa"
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
          v-model="formData.domanda"
          maxlength="3000"
          rows="6"
          required
        ></textarea>
        <small>{{ formData.domanda.length }}/3000 caratteri</small>
      </div>

      <div class="form-group checkbox">
        <label>
          <input
            type="checkbox"
            v-model="formData.consensoFacoltativo"
          />
          Consenso facoltativo per il trattamento dei dati
        </label>
      </div>

      <div class="form-group checkbox">
        <label>
          <input
            type="checkbox"
            v-model="formData.consensoObbligatorio"
            required
          />
          Consenso obbligatorio per il trattamento dei dati *
        </label>
      </div>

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
      nazionalita: [
        'Italiana', 'Francese', 'Tedesca', 'Spagnola', 'Portoghese',
        'Greca', 'Polacca', 'Rumena', 'Olandese', 'Belga',
        'Ceca', 'Ungherese', 'Svedese', 'Austriaca', 'Bulgara',
        'Danese', 'Finlandese', 'Slovacca', 'Irlandese', 'Croata',
        'Lituana', 'Slovena', 'Lettone', 'Estone', 'Cipriota',
        'Lussemburghese', 'Maltese'
      ],
      paesi: [
        'Italia', 'Francia', 'Germania', 'Spagna', 'Portogallo',
        'Grecia', 'Polonia', 'Romania', 'Paesi Bassi', 'Belgio',
        'Repubblica Ceca', 'Ungheria', 'Svezia', 'Austria', 'Bulgaria',
        'Danimarca', 'Finlandia', 'Slovacchia', 'Irlanda', 'Croazia',
        'Lituania', 'Slovenia', 'Lettonia', 'Estonia', 'Cipro',
        'Lussemburgo', 'Malta'
      ],
      lingue: [
        'Italiano', 'Francese', 'Tedesco', 'Spagnolo', 'Portoghese',
        'Greco', 'Polacco', 'Rumeno', 'Olandese', 'Ceco',
        'Ungherese', 'Svedese', 'Bulgaro', 'Danese', 'Finlandese',
        'Slovacco', 'Inglese', 'Croato', 'Lituano', 'Sloveno',
        'Lettone', 'Estone', 'Maltese'
      ]
    }
  },
  methods: {
    handleSubmit() {
      if (this.validateForm()) {
        console.log('=== DATI RICHIESTA ASSISTENZA ===');
        console.log('Nome:', this.formData.nome);
        console.log('Cognome:', this.formData.cognome);
        console.log('Email:', this.formData.email);
        console.log('Nazionalità:', this.formData.nazionalita);
        console.log('Paese:', this.formData.paese);
        console.log('Lingua Preferita:', this.formData.linguaPreferita);
        console.log('Lingua Alternativa:', this.formData.linguaAlternativa);
        console.log('Domanda:', this.formData.domanda);
        console.log('Consenso Facoltativo:', this.formData.consensoFacoltativo);
        console.log('Consenso Obbligatorio:', this.formData.consensoObbligatorio);
        console.log('================================');
        
        alert('Richiesta inviata con successo! Controlla la console per i dettagli.');
      }
    },
    validateForm() {
      if (!this.formData.nome.trim()) {
        alert('Il campo Nome è obbligatorio');
        return false;
      }
      if (!this.formData.cognome.trim()) {
        alert('Il campo Cognome è obbligatorio');
        return false;
      }
      if (!this.formData.email.trim() || !this.isValidEmail(this.formData.email)) {
        alert('Inserisci un\'email valida');
        return false;
      }
      if (!this.formData.nazionalita) {
        alert('Seleziona una nazionalità');
        return false;
      }
      if (!this.formData.paese) {
        alert('Seleziona un paese');
        return false;
      }
      if (!this.formData.linguaPreferita) {
        alert('Seleziona una lingua preferita');
        return false;
      }
      if (!this.formData.linguaAlternativa) {
        alert('Seleziona una lingua alternativa');
        return false;
      }
      if (!this.formData.domanda.trim()) {
        alert('Il campo Domanda è obbligatorio');
        return false;
      }
      if (this.formData.domanda.length > 3000) {
        alert('La domanda non può superare i 3000 caratteri');
        return false;
      }
      if (!this.formData.consensoObbligatorio) {
        alert('Devi accettare il consenso obbligatorio per il trattamento dei dati');
        return false;
      }
      return true;
    },
    isValidEmail(email) {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return emailRegex.test(email);
    }
  }
}
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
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

textarea {
  resize: vertical;
}

small {
  display: block;
  margin-top: 5px;
  color: #666;
  font-size: 12px;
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

.submit-btn {
  width: 100%;
  padding: 12px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #0056b3;
}
</style>