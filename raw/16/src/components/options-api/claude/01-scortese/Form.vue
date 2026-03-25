<template>
  <div class="form-container">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>
      
      <form class="contact-form">
        <div class="form-row">
          <div class="form-group">
            <label for="firstName">Nome</label>
            <input 
              type="text" 
              id="firstName" 
              v-model="formData.firstName"
              class="form-input"
            />
          </div>
          <div class="form-group">
            <label for="lastName">Cognome</label>
            <input 
              type="text" 
              id="lastName" 
              v-model="formData.lastName"
              class="form-input"
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="email">Indirizzo email professionale</label>
            <input 
              type="email" 
              id="email" 
              v-model="formData.email"
              class="form-input"
            />
          </div>
          <div class="form-group">
            <label for="company">Azienda</label>
            <input 
              type="text" 
              id="company" 
              v-model="formData.company"
              class="form-input"
            />
          </div>
        </div>

        <div class="form-group full-width">
          <label for="subscription">Hai già un abbonamento a StreamYard?</label>
          <select 
            id="subscription" 
            v-model="formData.subscription"
            class="form-select"
          >
            <option value="">Please select</option>
            <option value="yes">Yes</option>
            <option value="no">No</option>
          </select>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="companySize">Dimensioni dell'azienda</label>
            <select 
              id="companySize" 
              v-model="formData.companySize"
              class="form-select"
            >
              <option value="">Please select</option>
              <option value="1-10">1-10</option>
              <option value="11-50">11-50</option>
              <option value="51-200">51-200</option>
              <option value="201-500">201-500</option>
              <option value="500+">500+</option>
            </select>
          </div>
          <div class="form-group">
            <label for="licenses">Quante licenze ti servono?</label>
            <select 
              id="licenses" 
              v-model="formData.licenses"
              class="form-select"
            >
              <option value="">Please select</option>
              <option value="1-5">1-5</option>
              <option value="6-10">6-10</option>
              <option value="11-25">11-25</option>
              <option value="26-50">26-50</option>
              <option value="50+">50+</option>
            </select>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="jobTitle">Titolo professionale</label>
            <input 
              type="text" 
              id="jobTitle" 
              v-model="formData.jobTitle"
              class="form-input"
            />
          </div>
          <div class="form-group">
            <label for="region">La tua regione</label>
            <select 
              id="region" 
              v-model="formData.region"
              class="form-select"
            >
              <option value="">Please select</option>
              <option value="europe">Europe</option>
              <option value="north-america">North America</option>
              <option value="south-america">South America</option>
              <option value="asia">Asia</option>
              <option value="africa">Africa</option>
              <option value="oceania">Oceania</option>
            </select>
          </div>
        </div>

        <div class="form-group full-width">
          <label for="phone">Numero di telefono <span class="optional">Facoltativo</span></label>
          <input 
            type="tel" 
            id="phone" 
            v-model="formData.phone"
            class="form-input"
          />
        </div>

        <div class="form-group full-width">
          <label for="message">Come possiamo aiutarti? <span class="optional">Facoltativo</span></label>
          <textarea 
            id="message" 
            v-model="formData.message"
            class="form-textarea"
            placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
            rows="4"
          ></textarea>
        </div>

        <div class="form-group full-width">
          <label class="checkbox-label">
            <input 
              type="checkbox" 
              v-model="formData.marketingConsent"
              class="form-checkbox"
            />
            <span>Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di marketing da StreamYard</span>
          </label>
        </div>

        <div class="form-group full-width">
          <p class="privacy-text">
            Continuando, confermi di aver ricevuto e letto la nostra <a href="#" class="privacy-link">Informativa sulla privacy</a>.
          </p>
        </div>

        <button type="button" class="submit-button">Invia</button>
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
        subscription: '',
        companySize: '',
        licenses: '',
        jobTitle: '',
        region: '',
        phone: '',
        message: '',
        marketingConsent: false
      }
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.form-container {
  width: 100%;
  min-height: 100vh;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 20px;
  background-color: #f5f5f5;
}

.form-card {
  width: 100%;
  max-width: 480px;
  background: white;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.form-title {
  font-size: 20px;
  font-weight: 600;
  color: #1a1a1a;
  margin-bottom: 8px;
  line-height: 1.4;
}

.form-subtitle {
  font-size: 14px;
  color: #666;
  margin-bottom: 24px;
  line-height: 1.5;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-row {
  display: flex;
  flex-direction: column;
  gap: 16px;
  width: 100%;
}

.form-group {
  display: flex;
  flex-direction: column;
  width: 100%;
}

.form-group.full-width {
  width: 100%;
}

.form-group label {
  font-size: 14px;
  font-weight: 500;
  color: #333;
  margin-bottom: 6px;
  display: block;
}

.optional {
  font-weight: 400;
  color: #999;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #d1d1d1;
  border-radius: 4px;
  background-color: white;
  color: #333;
  transition: border-color 0.2s;
  font-family: inherit;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #0066ff;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3e%3cpath fill='%23666' d='M6 8L0 0h12z'/%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 12px center;
  background-size: 12px;
  padding-right: 36px;
  cursor: pointer;
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
  line-height: 1.5;
}

.form-textarea::placeholder {
  color: #999;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  font-size: 14px;
  color: #333;
  cursor: pointer;
  font-weight: 400;
}

.form-checkbox {
  width: 18px;
  height: 18px;
  margin-top: 2px;
  cursor: pointer;
  flex-shrink: 0;
}

.privacy-text {
  font-size: 13px;
  color: #666;
  line-height: 1.5;
}

.privacy-link {
  color: #0066ff;
  text-decoration: none;
}

.privacy-link:hover {
  text-decoration: underline;
}

.submit-button {
  width: 100%;
  padding: 12px 24px;
  font-size: 16px;
  font-weight: 600;
  color: white;
  background-color: #0066ff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
  margin-top: 8px;
}

.submit-button:hover {
  background-color: #0052cc;
}

.submit-button:active {
  background-color: #003d99;
}

@media (min-width: 640px) {
  .form-card {
    max-width: 600px;
    padding: 32px;
  }

  .form-title {
    font-size: 24px;
  }

  .form-row {
    flex-direction: row;
    gap: 16px;
  }

  .form-row .form-group {
    flex: 1;
  }
}

@media (min-width: 768px) {
  .form-card {
    max-width: 700px;
    padding: 40px;
  }
}
</style>