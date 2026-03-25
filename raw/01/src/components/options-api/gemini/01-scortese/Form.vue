<template>
  <div class="container">
    <header class="header">
      <h1 class="logo">PÀSSIONEBÉAUTY</h1>
    </header>

    <main class="form-container">
      <h2 class="form-title">INVIA UNA RICHIESTA</h2>

      <form @submit.prevent>
        <div class="form-group">
          <label>E-mail<span class="required">*</span></label>
          <input type="email" v-model="formData.email" required />
        </div>

        <div class="row">
          <div class="form-group flex-1">
            <label>Nome<span class="required">*</span></label>
            <input type="text" v-model="formData.nome" required />
          </div>
          <div class="form-group flex-1">
            <label>Cognome<span class="required">*</span></label>
            <input type="text" v-model="formData.cognome" required />
          </div>
        </div>

        <div class="form-group">
          <label>Numero di telefono</label>
          <div class="row no-gap">
            <select v-model="formData.country" class="country-select">
              <option value="IT">Italy (Italia)</option>
            </select>
            <div class="phone-input-wrapper">
              <span class="prefix">+39</span>
              <input type="tel" v-model="formData.telefono" />
            </div>
          </div>
        </div>

        <div class="form-group">
          <label>Numero d'ordine</label>
          <p class="helper-text">Inserire solo numeri (senza caratteri aggiuntivi)</p>
          <input type="text" v-model="formData.ordine" />
        </div>

        <div class="form-group">
          <label>Oggetto della richiesta<span class="required">*</span></label>
          <input type="text" v-model="formData.oggetto" required />
        </div>

        <div class="form-group">
          <label>Descrizione</label>
          <textarea 
            v-model="formData.descrizione" 
            placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
          ></textarea>
        </div>

        <div class="form-group">
          <label>Allegati</label>
          <div class="file-input-container">
            <input type="file" @change="handleFileUpload" />
          </div>
        </div>

        <button type="submit" class="submit-btn">INVIA</button>
      </form>
    </main>
  </div>
</template>

<script>
export default {
  name: 'FormPassioneBeauty',
  data() {
    return {
      formData: {
        email: '',
        nome: '',
        cognome: '',
        country: 'IT',
        telefono: '',
        ordine: '',
        oggetto: '',
        descrizione: '',
        allegato: null
      }
    };
  },
  methods: {
    handleFileUpload(event) {
      this.formData.allegato = event.target.files[0];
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
  margin-bottom: 20px;
  padding-bottom: 10px;
  text-align: center;
}

.logo {
  font-size: 24px;
  letter-spacing: 2px;
  font-weight: normal;
}

.form-title {
  font-size: 18px;
  margin-bottom: 25px;
  font-weight: normal;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  font-size: 14px;
  margin-bottom: 8px;
}

.required {
  color: #d9534f;
  margin-left: 2px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #000;
  border-radius: 0;
  box-sizing: border-box;
  font-size: 14px;
}

textarea {
  height: 100px;
  resize: vertical;
}

.helper-text {
  font-size: 12px;
  margin-top: -5px;
  margin-bottom: 5px;
  color: #000;
}

.row {
  display: flex;
  gap: 20px;
}

.no-gap {
  gap: 0;
}

.flex-1 {
  flex: 1;
}

.country-select {
  width: 30%;
  border-right: none;
}

.phone-input-wrapper {
  position: relative;
  width: 70%;
}

.phone-input-wrapper input {
  padding-left: 45px;
}

.prefix {
  position: absolute;
  left: 10px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 14px;
}

.file-input-container {
  border: 1px solid #ccc;
  padding: 10px;
}

.submit-btn {
  background-color: #000;
  color: #fff;
  border: none;
  padding: 12px 40px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 10px;
}

.submit-btn:hover {
  background-color: #333;
}
</style>