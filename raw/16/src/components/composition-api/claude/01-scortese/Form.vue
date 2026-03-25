<template>
  <div class="form-container">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>
      
      <form @submit.prevent="handleSubmit" class="contact-form">
        <!-- Name and Surname Row -->
        <div class="form-row">
          <div class="form-group">
            <label for="firstName" class="form-label">Nome</label>
            <input
              id="firstName"
              v-model="formData.firstName"
              type="text"
              class="form-input"
              required
            />
          </div>
          
          <div class="form-group">
            <label for="lastName" class="form-label">Cognome</label>
            <input
              id="lastName"
              v-model="formData.lastName"
              type="text"
              class="form-input"
              required
            />
          </div>
        </div>

        <!-- Email and Company Row -->
        <div class="form-row">
          <div class="form-group">
            <label for="email" class="form-label">Indirizzo email professionale</label>
            <input
              id="email"
              v-model="formData.email"
              type="email"
              class="form-input"
              required
            />
          </div>
          
          <div class="form-group">
            <label for="company" class="form-label">Azienda</label>
            <input
              id="company"
              v-model="formData.company"
              type="text"
              class="form-input"
              required
            />
          </div>
        </div>

        <!-- Subscription Status -->
        <div class="form-group full-width">
          <label for="subscription" class="form-label">Hai già un abbonamento a StreamYard?</label>
          <select
            id="subscription"
            v-model="formData.subscription"
            class="form-select"
            required
          >
            <option value="" disabled>Please select</option>
            <option value="yes">Yes</option>
            <option value="no">No</option>
          </select>
        </div>

        <!-- Company Size and License Count Row -->
        <div class="form-row">
          <div class="form-group">
            <label for="companySize" class="form-label">Dimensioni dell'azienda</label>
            <select
              id="companySize"
              v-model="formData.companySize"
              class="form-select"
              required
            >
              <option value="" disabled>Please select</option>
              <option value="1-10">1-10</option>
              <option value="11-50">11-50</option>
              <option value="51-200">51-200</option>
              <option value="201-500">201-500</option>
              <option value="501+">501+</option>
            </select>
          </div>
          
          <div class="form-group">
            <label for="licenses" class="form-label">Quante licenze ti servono?</label>
            <select
              id="licenses"
              v-model="formData.licenses"
              class="form-select"
              required
            >
              <option value="" disabled>Please select</option>
              <option value="1-5">1-5</option>
              <option value="6-10">6-10</option>
              <option value="11-25">11-25</option>
              <option value="26-50">26-50</option>
              <option value="51+">51+</option>
            </select>
          </div>
        </div>

        <!-- Job Title and Region Row -->
        <div class="form-row">
          <div class="form-group">
            <label for="jobTitle" class="form-label">Titolo professionale</label>
            <input
              id="jobTitle"
              v-model="formData.jobTitle"
              type="text"
              class="form-input"
              required
            />
          </div>
          
          <div class="form-group">
            <label for="region" class="form-label">La tua regione</label>
            <select
              id="region"
              v-model="formData.region"
              class="form-select"
              required
            >
              <option value="" disabled>Please select</option>
              <option value="europe">Europe</option>
              <option value="north-america">North America</option>
              <option value="south-america">South America</option>
              <option value="asia">Asia</option>
              <option value="africa">Africa</option>
              <option value="oceania">Oceania</option>
            </select>
          </div>
        </div>

        <!-- Phone Number -->
        <div class="form-group full-width">
          <label for="phone" class="form-label">
            Numero di telefono
            <span class="optional-label">Facoltativo</span>
          </label>
          <input
            id="phone"
            v-model="formData.phone"
            type="tel"
            class="form-input"
          />
        </div>

        <!-- Help Message -->
        <div class="form-group full-width">
          <label for="message" class="form-label">
            Come possiamo aiutarti?
            <span class="optional-label">Facoltativo</span>
          </label>
          <textarea
            id="message"
            v-model="formData.message"
            class="form-textarea"
            placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
            rows="4"
          ></textarea>
        </div>

        <!-- Marketing Consent Checkbox -->
        <div class="form-group full-width">
          <label class="checkbox-label">
            <input
              v-model="formData.marketingConsent"
              type="checkbox"
              class="form-checkbox"
            />
            <span class="checkbox-text">
              Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di marketing da StreamYard
            </span>
          </label>
        </div>

        <!-- Privacy Policy Notice -->
        <div class="privacy-notice">
          Continuando, confermi di aver ricevuto e letto la nostra 
          <a href="#" class="privacy-link">Informativa sulla privacy</a>.
        </div>

        <!-- Submit Button -->
        <button type="submit" class="submit-button">
          Invia
        </button>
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
  subscription: '',
  companySize: '',
  licenses: '',
  jobTitle: '',
  region: '',
  phone: '',
  message: '',
  marketingConsent: false
});

const handleSubmit = () => {
  // Form submission logic would go here
  console.log('Form data:', formData);
};
</script>

<style scoped>
.form-container {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  min-height: 100vh;
  background-color: #f5f5f5;
  padding: 40px 20px;
}

.form-card {
  background: white;
  border-radius: 8px;
  padding: 40px;
  max-width: 600px;
  width: 100%;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.form-title {
  font-size: 24px;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0 0 8px 0;
}

.form-subtitle {
  font-size: 14px;
  color: #666;
  margin: 0 0 32px 0;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group.full-width {
  grid-column: 1 / -1;
}

.form-label {
  font-size: 14px;
  font-weight: 500;
  color: #1a1a1a;
  margin-bottom: 8px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.optional-label {
  font-weight: 400;
  color: #666;
  font-size: 13px;
}

.form-input,
.form-select,
.form-textarea {
  padding: 10px 12px;
  font-size: 14px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
  background: white;
  color: #1a1a1a;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.form-select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23666' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  padding-right: 36px;
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
  font-family: inherit;
}

.form-textarea::placeholder {
  color: #9ca3af;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  cursor: pointer;
}

.form-checkbox {
  margin-top: 2px;
  width: 16px;
  height: 16px;
  cursor: pointer;
  flex-shrink: 0;
}

.checkbox-text {
  font-size: 14px;
  color: #1a1a1a;
  line-height: 1.5;
}

.privacy-notice {
  font-size: 13px;
  color: #666;
  line-height: 1.5;
}

.privacy-link {
  color: #2563eb;
  text-decoration: underline;
}

.privacy-link:hover {
  color: #1d4ed8;
}

.submit-button {
  background: #2563eb;
  color: white;
  font-size: 16px;
  font-weight: 600;
  padding: 14px 24px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
  width: 100%;
}

.submit-button:hover {
  background: #1d4ed8;
}

.submit-button:active {
  background: #1e40af;
}

@media (max-width: 640px) {
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .form-card {
    padding: 24px;
  }
}
</style>