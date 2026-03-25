<template>
  <div class="form-container">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>

      <form @submit.prevent>
        <div class="row">
          <div class="form-group">
            <label for="firstName">Nome</label>
            <input type="text" id="firstName" v-model="formData.firstName" />
          </div>
          <div class="form-group">
            <label for="lastName">Cognome</label>
            <input type="text" id="lastName" v-model="formData.lastName" />
          </div>
        </div>

        <div class="row">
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
          <label for="hasSubscription">Hai già un abbonamento a StreamYard?</label>
          <select id="hasSubscription" v-model="formData.hasSubscription">
            <option value="" disabled selected>Please select</option>
            <option value="yes">Sì</option>
            <option value="no">No</option>
          </select>
        </div>

        <div class="row">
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

        <div class="row">
          <div class="form-group">
            <label for="jobTitle">Titolo professionale</label>
            <input type="text" id="jobTitle" v-model="formData.jobTitle" />
          </div>
          <div class="form-group">
            <label for="region">La tua regione</label>
            <select id="region" v-model="formData.region">
              <option value="" disabled selected>Please select</option>
              <option value="EMEA">EMEA</option>
              <option value="AMER">AMER</option>
              <option value="APAC">APAC</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <label for="phoneNumber">Numero di telefono <span class="optional">Facoltativo</span></label>
          <input type="tel" id="phoneNumber" v-model="formData.phoneNumber" />
        </div>

        <div class="form-group">
          <label for="helpMessage">Come possiamo aiutarti? <span class="optional">Facoltativo</span></label>
          <textarea 
            id="helpMessage" 
            v-model="formData.helpMessage" 
            placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
          ></textarea>
        </div>

        <div class="checkbox-group">
          <input type="checkbox" id="marketingConsent" v-model="formData.marketingConsent" />
          <label for="marketingConsent">
            Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di marketing da StreamYard
          </label>
        </div>

        <p class="privacy-text">
          Continuando, confermi di aver ricevuto e letto la nostra 
          <a href="#">Informativa sulla privacy</a>.
        </p>

        <button type="submit" class="submit-button">Invia</button>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        email: '',
        company: '',
        hasSubscription: '',
        companySize: '',
        licensesNeeded: '',
        jobTitle: '',
        region: '',
        phoneNumber: '',
        helpMessage: '',
        marketingConsent: false
      }
    };
  }
};
</script>

<style scoped>
.form-container {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background-color: #f5f5f5;
  font-family: Arial, sans-serif;
}

.form-card {
  background: #ffffff;
  padding: 32px;
  border-radius: 4px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 600px;
}

.form-title {
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 8px;
  color: #1a1a1a;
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

.form-group label {
  font-size: 13px;
  font-weight: 500;
  margin-bottom: 6px;
  color: #333;
}

.optional {
  float: right;
  color: #999;
  font-weight: normal;
  font-size: 11px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
  box-sizing: border-box;
}

textarea {
  height: 80px;
  resize: vertical;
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
  color: #444;
  line-height: 1.4;
}

.privacy-text {
  font-size: 12px;
  color: #666;
  margin-bottom: 24px;
}

.privacy-text a {
  color: #2563eb;
  text-decoration: underline;
}

.submit-button {
  width: 100%;
  background-color: #2563eb;
  color: white;
  padding: 12px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

/* Mobile First - Stacked Layout */
.row {
  display: flex;
  flex-direction: column;
  gap: 0;
}

/* Desktop - Two Column Layout */
@media (min-width: 600px) {
  .row {
    flex-direction: row;
    gap: 16px;
  }
  
  .row .form-group {
    flex: 1;
  }
}
</style>