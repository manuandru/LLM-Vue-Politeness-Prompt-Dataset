<template>
  <div class="container">
    <h1>PASSIONE BEAUTY</h1>

    <h2>INVIA UNA RICHIESTA</h2>

    <form @submit.prevent>
      <!-- Email -->
      <div class="form-group">
        <label>E-mail *</label>
        <input type="email" v-model="form.email" />
      </div>

      <!-- Nome / Cognome -->
      <div class="row">
        <div class="col form-group">
          <label>Nome *</label>
          <input type="text" v-model="form.nome" />
        </div>

        <div class="col form-group">
          <label>Cognome *</label>
          <input type="text" v-model="form.cognome" />
        </div>
      </div>

      <!-- Telefono -->
      <div class="form-group">
        <label>Numero di telefono</label>
        <div class="phone-row">
          <select v-model="form.paese" class="phone-prefix">
            <option value="Italia">Italy (Italia)</option>
          </select>
          <input type="text" placeholder="+39" v-model="form.telefono" />
        </div>
      </div>

      <!-- Numero ordine -->
      <div class="form-group">
        <label>Numero d'ordine</label>
        <input
          type="text"
          placeholder="Inserire solo numeri (senza caratteri aggiuntivi)"
          v-model="form.ordine"
        />
      </div>

      <!-- Oggetto -->
      <div class="form-group">
        <label>Oggetto della richiesta *</label>
        <input type="text" v-model="form.oggetto" />
      </div>

      <!-- Descrizione -->
      <div class="form-group">
        <label>Descrizione</label>
        <textarea
          placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
          v-model="form.descrizione"
        ></textarea>
      </div>

      <!-- Allegati -->
      <div class="form-group">
        <label>Allegati</label>
        <input type="file" @change="onFileChange" />
      </div>

      <!-- Submit -->
      <button type="submit" class="submit-btn">
        INVIA
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  email: '',
  nome: '',
  cognome: '',
  paese: 'Italia',
  telefono: '',
  ordine: '',
  oggetto: '',
  descrizione: '',
  allegato: null
})

const onFileChange = (event) => {
  form.value.allegato = event.target.files[0]
}
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
  color: #000;
}

h1 {
  text-align: center;
  font-weight: normal;
  letter-spacing: 2px;
}

h2 {
  margin-top: 40px;
  font-size: 18px;
}

form {
  margin-top: 30px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 6px;
  font-size: 14px;
}

input,
select,
textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #000;
  font-size: 14px;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

.row {
  display: flex;
  gap: 20px;
}

.col {
  flex: 1;
}

.phone-row {
  display: flex;
  gap: 10px;
}

.phone-prefix {
  width: 120px;
}

.submit-btn {
  margin-top: 30px;
  background-color: #000;
  color: #fff;
  border: none;
  padding: 12px 24px;
  cursor: pointer;
  font-size: 14px;
}
</style>
