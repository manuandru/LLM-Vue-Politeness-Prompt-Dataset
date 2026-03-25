<script setup>
import { ref } from 'vue'

const form = ref({
  email: '',
  nome: '',
  cognome: '',
  country: 'Italy (Italia)',
  phone: '',
  orderNumber: '',
  subject: '',
  description: '',
  attachment: null
})

const onFileChange = (event) => {
  form.value.attachment = event.target.files[0] || null
}
</script>

<template>
  <div class="container">
    <h1>PÀSSIONEBEAUTY</h1>

    <h2>INVIA UNA RICHIESTA</h2>

    <form @submit.prevent>
      <div class="field">
        <label>E-mail*</label>
        <input type="email" v-model="form.email" required />
      </div>

      <div class="row">
        <div class="field">
          <label>Nome*</label>
          <input type="text" v-model="form.nome" required />
        </div>

        <div class="field">
          <label>Cognome*</label>
          <input type="text" v-model="form.cognome" required />
        </div>
      </div>

      <div class="field">
        <label>Numero di telefono</label>
        <div class="phone-row">
          <select v-model="form.country">
            <option>Italy (Italia)</option>
          </select>
          <input class="prefix" type="text" value="+39" disabled />
          <input type="tel" v-model="form.phone" />
        </div>
      </div>

      <div class="field">
        <label>Numero d'ordine</label>
        <input type="text" v-model="form.orderNumber" />
        <div class="hint">
          Inserire solo numeri (senza caratteri aggiuntivi)
        </div>
      </div>

      <div class="field">
        <label>Oggetto della richiesta*</label>
        <input type="text" v-model="form.subject" required />
      </div>

      <div class="field">
        <label>Descrizione</label>
        <textarea
          v-model="form.description"
          placeholder="Scrivi la richiesta. Un agente dell'assistenza risponderà appena possibile."
        />
      </div>

      <div class="field">
        <label>Allegati</label>
        <input type="file" @change="onFileChange" />
      </div>

      <button type="submit">INVIA</button>
    </form>
  </div>
</template>

<style scoped>
.container {
  max-width: 900px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
  color: #000;
}

h1 {
  text-align: center;
  font-weight: 700;
  margin-bottom: 40px;
}

h2 {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 20px;
}

form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.field {
  display: flex;
  flex-direction: column;
}

label {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 6px;
}

input,
select,
textarea {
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

.row .field {
  flex: 1;
}

.phone-row {
  display: flex;
  gap: 10px;
}

.prefix {
  width: 80px;
}

.hint {
  font-size: 12px;
  margin-top: 4px;
}

button {
  width: 120px;
  padding: 12px;
  background: #000;
  color: #fff;
  border: none;
  cursor: pointer;
  font-size: 14px;
}
</style>
