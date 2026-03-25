<template>
  <div class="form-container">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>

      <form @submit.prevent>
        <div class="form-row">
          <div class="form-group">
            <label for="firstName">Nome</label>
            <input type="text" id="firstName" v-model="formData.firstName" />
          </div>
          <div class="form-group">
            <label for="lastName">Cognome</label>
            <input type="text" id="lastName" v-model="formData.lastName" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="workEmail">Indirizzo email professionale</label>
            <input type="email" id="workEmail" v-model="formData.workEmail" />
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
            <option value="yes">Yes</option>
            <option value="no">No</option>
          </select>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="companySize">Dimensioni dell'azienda</label>
            <select id="companySize" v-model="formData.companySize">
              <option value="" disabled selected>Please select</option>
              <option value="1-10">1-10</option>
              <option value="11-50">11-50</option>
              <option value="51-200">51-200</option>
              <option value="201-500">201-500</option>
              <option value="501+">501+</option>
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

        <div class="form-row">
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
              <option value="asia">Asia</option>
              <option value="other">Other</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <div class="label-with-optional">
            <label for="phoneNumber">Numero di telefono</label>
            <span class="optional-tag">Facoltativo</span>
          </div>
          <input type="tel" id="phoneNumber" v-model="formData.phoneNumber" />
        </div>

        <div class="form-group">
          <div class="label-with-optional">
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
          <input type="checkbox" id="marketingOptIn" v-model="formData.marketingOptIn" />
          <label for="marketingOptIn">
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

<script>
export default {
  name: 'StreamYardContactForm',
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        workEmail: '',
        company: '',
        hasSubscription: '',
        companySize: '',
        licensesNeeded: '',
        jobTitle: '',
        region: '',
        phoneNumber: '',
        message: '',
        marketingOptIn: false
      }
    };
  }
};
</script>

<style scoped>
.form-container {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  padding: 20px;
  background-color: transparent;
  display: flex;
  justify-content: center;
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
  font-size: 22px;
  font-weight: 700;
  margin-bottom: 8px;
  color: #1a1a1a;
}

.form-subtitle {
  font-size: 14px;
  color: #666;
  margin-bottom: 24px;
}

.form-row {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-group {
  margin-bottom: 16px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

label {
  font-size: 13px;
  font-weight: 500;
  margin-bottom: 6px;
  color: #333;
}

.label-with-optional {
  display: flex;
  justify-content: space-between;
  align-items: center;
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
}

textarea {
  height: 100px;
  resize: vertical;
}

.checkbox-group {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-bottom: 20px;
}

.checkbox-group input {
  margin-top: 3px;
}

.checkbox-group label {
  font-size: 13px;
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
  padding: 12px;
  background-color: #2563eb;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
}

/* Desktop layout */
@media (min-width: 600px) {
  .form-row {
    flex-direction: row;
  }
}
</style>