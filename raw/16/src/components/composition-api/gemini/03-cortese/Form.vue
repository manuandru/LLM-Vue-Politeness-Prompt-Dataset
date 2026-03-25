<template>
  <div class="form-container">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>

      <form @submit.prevent>
        <div class="row">
          <div class="field">
            <label for="firstName">Nome</label>
            <input type="text" id="firstName" v-model="formData.firstName" />
          </div>
          <div class="field">
            <label for="lastName">Cognome</label>
            <input type="text" id="lastName" v-model="formData.lastName" />
          </div>
        </div>

        <div class="row">
          <div class="field">
            <label for="email">Indirizzo email professionale</label>
            <input type="email" id="email" v-model="formData.email" />
          </div>
          <div class="field">
            <label for="company">Azienda</label>
            <input type="text" id="company" v-model="formData.company" />
          </div>
        </div>

        <div class="field">
          <label for="existingSubscription">Hai già un abbonamento a StreamYard?</label>
          <select id="existingSubscription" v-model="formData.existingSubscription">
            <option value="" disabled selected>Please select</option>
            <option value="yes">Sì</option>
            <option value="no">No</option>
          </select>
        </div>

        <div class="row">
          <div class="field">
            <label for="companySize">Dimensioni dell'azienda</label>
            <select id="companySize" v-model="formData.companySize">
              <option value="" disabled selected>Please select</option>
              <option value="1-10">1-10</option>
              <option value="11-50">11-50</option>
              <option value="51-200">51-200</option>
              <option value="201+">201+</option>
            </select>
          </div>
          <div class="field">
            <label for="licensesNeeded">Quante licenze ti servono?</label>
            <select id="licensesNeeded" v-model="formData.licensesNeeded">
              <option value="" disabled selected>Please select</option>
              <option value="1-5">1-5</option>
              <option value="6-10">6-10</option>
              <option value="11+">11+</option>
            </select>
          </div>
        </div>

        <div class="row">
          <div class="field">
            <label for="jobTitle">Titolo professionale</label>
            <input type="text" id="jobTitle" v-model="formData.jobTitle" />
          </div>
          <div class="field">
            <label for="region">La tua regione</label>
            <select id="region" v-model="formData.region">
              <option value="" disabled selected>Please select</option>
              <option value="emea">EMEA</option>
              <option value="americas">Americas</option>
              <option value="apac">APAC</option>
            </select>
          </div>
        </div>

        <div class="field">
          <div class="label-with-hint">
            <label for="phone">Numero di telefono</label>
            <span class="hint">Facoltativo</span>
          </div>
          <input type="tel" id="phone" v-model="formData.phone" />
        </div>

        <div class="field">
          <div class="label-with-hint">
            <label for="message">Come possiamo aiutarti?</label>
            <span class="hint">Facoltativo</span>
          </div>
          <textarea 
            id="message" 
            v-model="formData.message" 
            placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
          ></textarea>
        </div>

        <div class="checkbox-container">
          <input type="checkbox" id="marketingConsent" v-model="formData.marketingConsent" />
          <label for="marketingConsent">
            Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di marketing da StreamYard
          </label>
        </div>

        <p class="privacy-text">
          Continuando, confermi di aver ricevuto e letto la nostra 
          <a href="#">Informativa sulla privacy</a>.
        </p>

        <button type="submit" class="submit-btn">Invia</button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const formData = reactive({
  firstName: '',
  lastName: '',
  email: '',
  company: '',
  existingSubscription: '',
  companySize: '',
  licensesNeeded: '',
  jobTitle: '',
  region: '',
  phone: '',
  message: '',
  marketingConsent: false
});
</script>

<style scoped>
.form-container {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #f5f5f5;
  padding: 20px;
  display: flex;
  justify-content: center;
}

.form-card {
  background: #ffffff;
  padding: 32px;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 600px;
}

.form-title {
  font-size: 1.5rem;
  color: #1a1a1a;
  margin-bottom: 8px;
  margin-top: 0;
}

.form-subtitle {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 24px;
}

.row {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 16px;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 16px;
  flex: 1;
}

.field label {
  font-size: 0.85rem;
  margin-bottom: 6px;
  color: #333;
}

.label-with-hint {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.hint {
  font-size: 0.75rem;
  color: #999;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.95rem;
  width: 100%;
  box-sizing: border-box;
}

textarea {
  height: 100px;
  resize: vertical;
}

.checkbox-container {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-bottom: 16px;
}

.checkbox-container input {
  margin-top: 4px;
}

.checkbox-container label {
  font-size: 0.85rem;
  color: #444;
  line-height: 1.4;
}

.privacy-text {
  font-size: 0.8rem;
  color: #666;
  margin-bottom: 24px;
}

.privacy-text a {
  color: #2563eb;
  text-decoration: underline;
}

.submit-btn {
  width: 100%;
  background-color: #2563eb;
  color: white;
  padding: 12px;
  border: none;
  border-radius: 4px;
  font-weight: bold;
  font-size: 1rem;
  cursor: pointer;
}

.submit-btn:hover {
  background-color: #1d4ed8;
}

/* Tablet and Desktop layouts */
@media (min-width: 640px) {
  .row {
    flex-direction: row;
  }
}
</style>