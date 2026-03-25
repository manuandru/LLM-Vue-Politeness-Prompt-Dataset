<template>
  <div class="container">
    <header class="header">
      <h1><strong>PASSIONE</strong>BEAUTY</h1>
    </header>

    <section class="form-wrapper">
      <h2>INVIA UNA RICHIESTA</h2>

      <form>
        <!-- Email -->
        <div class="form-group">
          <label for="email">E-mail *</label>
          <input
            id="email"
            type="email"
            v-model="form.email"
            required
          />
        </div>

        <!-- Nome e Cognome -->
        <div class="form-row">
          <div class="form-group">
            <label for="nome">Nome *</label>
            <input
              id="nome"
              type="text"
              v-model="form.nome"
              required
            />
          </div>

          <div class="form-group">
            <label for="cognome">Cognome *</label>
            <input
              id="cognome"
              type="text"
              v-model="form.cognome"
              required
            />
          </div>
        </div>

        <!-- Numero di telefono -->
        <div class="form-group">
          <label>Numero di telefono</label>
          <div class="phone-row">
            <select v-model="form.country">
              <option value="IT">Italy (Italia)</option>
            </select>

            <input
              type="tel"
              placeholder="+39"
              v-model="form.phone"
            />
          </div>
        </div>

        <!-- Numero d'ordine -->
        <div class="form-group">
          <label for="order">
            Numero d'ordine
            <small>Inserire solo numeri (senza caratteri aggiuntivi)</small>
          </label>
          <input
            id="order"
            type="text"
            v-model="form.orderNumber"
          />
        </div>

        <!-- Oggetto -->
        <div class="form-group">
          <label for="subject">Oggetto della richiesta *</label>
          <input
            id="subject"
            type="text"
            v-model="form.subject"
            required
          />
        </div>

        <!-- Descrizione -->
        <div class="form-group">
          <label for="description">Descrizione</label>
          <textarea
            id="description"
            rows="5"
            placeholder="Scrivi la richiesta. Un agente dell’assistenza risponderà appena possibile."
            v-model="form.description"
          ></textarea>
        </div>

        <!-- Allegati -->
        <div class="form-group">
          <label for="attachment">Allegati</label>
          <input
            id="attachment"
            type="file"
          />
        </div>

        <!-- Submit -->
        <button type="button" class="submit-btn">
          INVIA
        </button>
      </form>
    </section>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  email: '',
  nome: '',
  cognome: '',
  country: 'IT',
  phone: '',
  orderNumber: '',
  subject: '',
  description: ''
})
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 24px;
  font-family: Arial, sans-serif;
}

.header {
  text-align: center;
  margin-bottom: 40px;
}

.header h1 {
  font-size: 28px;
  letter-spacing: 1px;
}

.form-wrapper h2 {
  font-size: 18px;
  margin-bottom: 20px;
}

form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-size: 14px;
  margin-bottom: 6px;
}

.form-group small {
  display: block;
  font-size: 12px;
  color: #666;
  margin-top: 4px;
}

input,
select,
textarea {
  padding: 10px;
  font-size: 14px;
  border: 1px solid #000;
  width: 100%;
}

textarea {
  resize: vertical;
}

.form-row {
  display: flex;
  gap: 16px;
}

.phone-row {
  display: flex;
  gap: 10px;
}

.phone-row select {
  width: 200px;
}

.submit-btn {
  align-self: flex-start;
  padding: 10px 24px;
  background-color: #000;
  color: #fff;
  border: none;
  cursor: pointer;
  font-size: 14px;
}
</style>
