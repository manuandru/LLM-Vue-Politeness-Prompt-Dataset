<template>
  <div class="form-container">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>

      <form @submit.prevent>
        <div class="grid-row">
          <div class="form-group">
            <label for="firstName">Nome</label>
            <input type="text" id="firstName" v-model="formData.firstName" />
          </div>
          <div class="form-group">
            <label for="lastName">Cognome</label>
            <input type="text" id="lastName" v-model="formData.lastName" />
          </div>
        </div>

        <div class="grid-row">
          <div class="form-group">
            <label for="email">Indirizzo email professionale</label>
            <input type="email" id="email" v-model="formData.email" />
          </div>
          <div class="form-group">
            <label for="company">Azienda</label>
            <input type="text" id="company" v-model="formData.company" />
          </div>
        </div>

        <div class="form-group">
          <label for="existingSubscription">Hai già un abbonamento a StreamYard?</label>
          <select id="existingSubscription" v-model="formData.existingSubscription">
            <option value="" disabled selected>Please select</option>
            <option value="yes">Sì</option>
            <option value="no">No</option>
          </select>
        </div>

        <div class="grid-row">
          <div class="form-group">
            <label for="companySize">Dimensioni dell'azienda</label>
            <select id="companySize" v-model="formData.companySize">
              <option value="" disabled selected>Please select</option>
              <option value="1-10">1-10</option>
              <option value="11-50">11-50</option>
              <option value="51-200">51-200</option>
              <option value="201-500">201-500</option>
              <option value="500+">500+</option>
            </select>
          </div>
          <div class="form-group">
            <label for="licensesNeeded">Quante licenze ti servono?</label>
            <select id="licensesNeeded" v-model="formData.licensesNeeded">
              <option value="" disabled selected>Please select</option>
              <option value="1-5">1-5</option>
              <option value="6-10">6-10</option>
              <option value="11+">11+</option>
            </select>
          </div>
        </div>

        <div class="grid-row">
          <div class="form-group">
            <label for="jobTitle">Titolo professionale</label>
            <input type="text" id="jobTitle" v-model="formData.jobTitle" />
          </div>
          <div class="form-group">
            <label for="region">La tua regione</label>
            <select id="region" v-model="formData.region">
              <option value="" disabled selected>Please select</option>
              <option value="na">North America</option>
              <option value="eu">Europe</option>
              <option value="as">Asia</option>
              <option value="sa">South America</option>
              <option value="af">Africa</option>
              <option value="oc">Oceania</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <div class="label-row">
            <label for="phone">Numero di telefono</label>
            <span class="optional-tag">Facoltativo</span>
          </div>
          <input type="tel" id="phone" v-model="formData.phone" />
        </div>

        <div class="form-group">
          <div class="label-row">
            <label for="message">Come possiamo aiutarti?</label>
            <span class="optional-tag">Facoltativo</span>
          </div>
          <textarea 
            id="message" 
            v-model="formData.message" 
            placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
          ></textarea>
        </div>

        <div class="checkbox-group">
          <input type="checkbox" id="marketing" v-model="formData.marketingConsent" />
          <label for="marketing">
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
  background-color: #f4f7f9;
  padding: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.form-card {
  background: white;
  padding: 32px;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 600px;
}

.form-title {
  font-size: 24px;
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 8px;
  margin-top: 0;
}

.form-subtitle {
  font-size: 14px;
  color: #666;
  margin-bottom: 24px;
}

.form-group {
  margin-bottom: 16px;
  display: flex;
  flex-direction: column;
}

.label-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}

label {
  font-size: 13px;
  font-weight: 500;
  color: #333;
  margin-bottom: 6px;
}

.optional-tag {
  font-size: 12px;
  color: #999;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
  background-color: #fff;
}

textarea {
  height: 80px;
  resize: vertical;
}

.grid-row {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.checkbox-group {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin: 20px 0;
}

.checkbox-group input {
  margin-top: 3px;
}

.checkbox-group label {
  font-size: 13px;
  font-weight: 400;
  line-height: 1.4;
  color: #444;
}

.privacy-text {
  font-size: 12px;
  color: #666;
  margin-bottom: 20px;
}

.privacy-text a {
  color: #2563eb;
  text-decoration: underline;
}

.submit-btn {
  width: 100%;
  background-color: #2563eb;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
}

.submit-btn:hover {
  background-color: #1d4ed8;
}

/* Tablet and Desktop layout */
@media (min-width: 640px) {
  .grid-row {
    flex-direction: row;
    gap: 16px;
  }
  
  .grid-row .form-group {
    flex: 1;
  }
}
</style>