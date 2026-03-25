<template>
  <div class="form-container">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>
      
      <form @submit.prevent="handleSubmit" class="contact-form">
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
              <option value="501+">501+</option>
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
              <option value="51+">51+</option>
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
              <option value="north-america">North America</option>
              <option value="europe">Europe</option>
              <option value="asia">Asia</option>
              <option value="south-america">South America</option>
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
            Continuando, confermi di aver ricevuto e letto la nostra 
            <a href="#" class="privacy-link">Informativa sulla privacy</a>.
          </p>
        </div>

        <button type="submit" class="submit-button">Invia</button>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ContactForm',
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
  },
  methods: {
    handleSubmit() {
      // Form submission logic would go here
      console.log('Form submitted:', this.formData);
    }
  }
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.form-container {
  width: 100%;
  padding: 1rem;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

.form-card {
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  max-width: 600px;
  margin: 0 auto;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.form-title {
  font-size: 1.25rem;
  font-weight: 600;
  margin: 0 0 0.5rem 0;
  color: #1a1a1a;
}

.form-subtitle {
  font-size: 0.875rem;
  color: #666;
  margin: 0 0 1.5rem 0;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-row {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.375rem;
}

.form-group.full-width {
  width: 100%;
}

label {
  font-size: 0.875rem;
  font-weight: 500;
  color: #1a1a1a;
}

.optional {
  font-weight: 400;
  color: #666;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 0.625rem 0.75rem;
  border: 1px solid #d1d5db;
  border-radius: 4px;
  font-size: 0.875rem;
  font-family: inherit;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #2563eb;
}

.form-select {
  background-color: white;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23333' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 0.75rem center;
  background-size: 12px;
  padding-right: 2.5rem;
  appearance: none;
  cursor: pointer;
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
}

.form-textarea::placeholder {
  color: #9ca3af;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  font-size: 0.875rem;
  font-weight: 400;
  color: #1a1a1a;
  cursor: pointer;
}

.form-checkbox {
  margin-top: 0.125rem;
  width: 1rem;
  height: 1rem;
  cursor: pointer;
  flex-shrink: 0;
}

.privacy-text {
  font-size: 0.875rem;
  color: #666;
  margin: 0;
}

.privacy-link {
  color: #2563eb;
  text-decoration: none;
}

.privacy-link:hover {
  text-decoration: underline;
}

.submit-button {
  width: 100%;
  padding: 0.75rem 1.5rem;
  background-color: #2563eb;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 0.9375rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
  margin-top: 0.5rem;
}

.submit-button:hover {
  background-color: #1d4ed8;
}

.submit-button:active {
  background-color: #1e40af;
}

@media (min-width: 640px) {
  .form-container {
    padding: 2rem;
  }

  .form-card {
    padding: 2rem;
  }

  .form-title {
    font-size: 1.5rem;
  }

  .form-row {
    flex-direction: row;
    gap: 1rem;
  }

  .form-row .form-group {
    flex: 1;
  }
}

@media (min-width: 768px) {
  .form-card {
    padding: 2.5rem;
  }
}
</style>