<template>
  <div class="container">
    <header class="header">
      <h1 class="logo">PÀSSIONEBEAUTY</h1>
    </header>

    <main class="form-wrapper">
      <h2 class="title">INVIA UNA RICHIESTA</h2>

      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <label for="email">E-mail<span class="required">*</span></label>
          <input type="email" id="email" v-model="formData.email" required />
        </div>

        <div class="row">
          <div class="form-group half">
            <label for="nome">Nome<span class="required">*</span></label>
            <input type="text" id="nome" v-model="formData.nome" required />
          </div>
          <div class="form-group half">
            <label for="cognome">Cognome<span class="required">*</span></label>
            <input type="text" id="cognome" v-model="formData.cognome" required />
          </div>
        </div>

        <div class="form-group">
          <label>Numero di telefono</label>
          <div class="phone-input">
            <select v-model="formData.countryCode" class="country-select">
              <option value="+39">Italy (Italia)</option>
              </select>
            <input 
              type="tel" 
              v-model="formData.telefono" 
              placeholder="+39" 
              class="tel-field"
            />
          </div>
        </div>

        <div class="form-group">
          <label for="ordine">Numero d'ordine</label>
          <p class="instruction">Inserire solo numeri (senza caratteri aggiuntivi)</p>
          <input type="text" id="ordine" v-model="formData.ordine" @input="filterNumbers" />
        </div>

        <div class="form-group">
          <label for="oggetto">Oggetto della richiesta<span class="required">*</span></label>
          <input type="text" id="oggetto" v-model="formData.oggetto" required />
        </div>

        <div class="form-group">
          <label for="descrizione">Descrizione</label>
          <textarea 
            id="descrizione" 
            v-model="formData.descrizione" 
            placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
          ></textarea>
        </div>

        <div class="form-group">
          <label>Allegati</label>
          <div class="file-upload-wrapper">
            <input type="file" @change="handleFileUpload" id="allegati" />
          </div>
        </div>

        <button type="submit" class="btn-submit">INVIA</button>
      </form>
    </main>
  </div>
</template>

<script>
export default {
  name: 'PassioneBeautyForm',
  data() {
    return {
      formData: {
        email: '',
        nome: '',
        cognome: '',
        countryCode: '+39',
        telefono: '',
        ordine: '',
        oggetto: '',
        descrizione: '',
        allegato: null
      }
    };
  },
  methods: {
    filterNumbers() {
      // Rimuove tutto ciò che non è un numero per il campo ordine
      this.formData.ordine = this.formData.ordine.replace(/\D/g, '');
    },
    handleFileUpload(event) {
      this.formData.allegato = event.target.files[0];
    },
    handleSubmit() {
      // Logica di invio non implementata come richiesto
      console.log('Dati del form:', this.formData);
      alert('Richiesta pronta per l\'invio (vedi console)');
    }
  }
};
</script>

<style scoped>
.container {
  font-family: Arial, sans-serif;
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  color: #333;
}

.header {
  border-bottom: 1px solid #000;
  padding-bottom: 10px;
  margin-bottom: 30px;
  text-align: center;
}

.logo {
  font-size: 24px;
  letter-spacing: 2px;
  font-weight: normal;
}

.title {
  font-size: 18px;
  font-weight: normal;
  margin-bottom: 25px;
}

.form-group {
  margin-bottom: 20px;
}

.row {
  display: flex;
  gap: 20px;
}

.half {
  flex: 1;
}

label {
  display: block;
  font-size: 14px;
  margin-bottom: 8px;
}

.required {
  color: #ff4d4d;
  margin-left: 2px;
}

.instruction {
  font-size: 12px;
  color: #666;
  margin-bottom: 5px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
textarea,
select {
  width: 100%;
  padding: 10px;
  border: 1px solid #000;
  box-sizing: border-box;
  font-size: 14px;
}

textarea {
  height: 100px;
  resize: vertical;
}

.phone-input {
  display: flex;
  gap: 10px;
}

.country-select {
  flex: 0 0 30%;
}

.tel-field {
  flex: 1;
}

.file-upload-wrapper {
  border: 1px solid #000;
  padding: 10px;
}

.btn-submit {
  background-color: #000;
  color: #fff;
  border: none;
  padding: 12px 30px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 10px;
}

.btn-submit:hover {
  background-color: #333;
}
</style>