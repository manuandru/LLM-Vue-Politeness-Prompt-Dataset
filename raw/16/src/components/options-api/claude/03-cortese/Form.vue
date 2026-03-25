<template>
  <div class="page-wrapper">
    <!-- Hero Section -->
    <div class="hero-section">
      <div class="hero-content">
        <h1 class="hero-title">Ottieni StreamYard Impresa</h1>
        <p class="hero-subtitle">Migliora l'esperienza del tuo team con StreamYard Impresa.</p>
        
        <ul class="features-list">
          <li>Aree per organizzare le tue trasmissioni</li>
          <li>Ruoli per utenti avanzati e posti a sedere sufficienti per tutto il tuo team</li>
          <li>Opzioni di branding avanzate e Greenroom</li>
          <li>Assistenza prioritaria</li>
        </ul>
      </div>
    </div>

    <!-- Form Section -->
    <div class="form-container">
      <div class="form-card">
        <h2 class="form-title">Come può aiutarti il nostro team?</h2>
        <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>

        <div class="contact-form">
          <!-- Name and Surname -->
          <div class="form-row">
            <div class="form-group">
              <label for="firstName" class="form-label">Nome</label>
              <input 
                type="text" 
                id="firstName" 
                v-model="formData.firstName"
                class="form-input"
              />
            </div>
            <div class="form-group">
              <label for="lastName" class="form-label">Cognome</label>
              <input 
                type="text" 
                id="lastName" 
                v-model="formData.lastName"
                class="form-input"
              />
            </div>
          </div>

          <!-- Email and Company -->
          <div class="form-row">
            <div class="form-group">
              <label for="email" class="form-label">Indirizzo email professionale</label>
              <input 
                type="email" 
                id="email" 
                v-model="formData.email"
                class="form-input"
              />
            </div>
            <div class="form-group">
              <label for="company" class="form-label">Azienda</label>
              <input 
                type="text" 
                id="company" 
                v-model="formData.company"
                class="form-input"
              />
            </div>
          </div>

          <!-- Subscription Status -->
          <div class="form-group form-group-full">
            <label for="subscription" class="form-label">Hai già un abbonamento a StreamYard?</label>
            <select 
              id="subscription" 
              v-model="formData.subscription"
              class="form-select"
            >
              <option value="">Please select</option>
              <option value="yes">Sì</option>
              <option value="no">No</option>
            </select>
          </div>

          <!-- Company Size and Licenses -->
          <div class="form-row">
            <div class="form-group">
              <label for="companySize" class="form-label">Dimensioni dell'azienda</label>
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
              <label for="licenses" class="form-label">Quante licenze ti servono?</label>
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

          <!-- Job Title and Region -->
          <div class="form-row">
            <div class="form-group">
              <label for="jobTitle" class="form-label">Titolo professionale</label>
              <input 
                type="text" 
                id="jobTitle" 
                v-model="formData.jobTitle"
                class="form-input"
              />
            </div>
            <div class="form-group">
              <label for="region" class="form-label">La tua regione</label>
              <select 
                id="region" 
                v-model="formData.region"
                class="form-select"
              >
                <option value="">Please select</option>
                <option value="europe">Europa</option>
                <option value="north-america">Nord America</option>
                <option value="south-america">Sud America</option>
                <option value="asia">Asia</option>
                <option value="africa">Africa</option>
                <option value="oceania">Oceania</option>
              </select>
            </div>
          </div>

          <!-- Phone Number -->
          <div class="form-group form-group-full">
            <label for="phone" class="form-label">
              Numero di telefono
              <span class="optional-label">Facoltativo</span>
            </label>
            <input 
              type="tel" 
              id="phone" 
              v-model="formData.phone"
              class="form-input"
            />
          </div>

          <!-- Message -->
          <div class="form-group form-group-full">
            <label for="message" class="form-label">
              Come possiamo aiutarti?
              <span class="optional-label">Facoltativo</span>
            </label>
            <textarea 
              id="message" 
              v-model="formData.message"
              class="form-textarea"
              rows="4"
              placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
            ></textarea>
          </div>

          <!-- Marketing Consent -->
          <div class="form-group form-group-full">
            <label class="checkbox-label">
              <input 
                type="checkbox" 
                v-model="formData.marketingConsent"
                class="form-checkbox"
              />
              <span class="checkbox-text">
                Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di marketing da StreamYard
              </span>
            </label>
          </div>

          <!-- Privacy Policy -->
          <div class="form-group form-group-full">
            <p class="privacy-text">
              Continuando, confermi di aver ricevuto e letto la nostra 
              <a href="#" class="privacy-link">Informativa sulla privacy</a>.
            </p>
          </div>

          <!-- Submit Button -->
          <div class="form-group form-group-full">
            <button type="button" @click="handleSubmit" class="submit-button">
              Invia
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Logos Section -->
    <div class="logos-section">
      <div class="logos-content">
        <h3 class="logos-title">Le società innovative scelgono StreamYard</h3>
        
        <div class="logos-grid">
          <div class="logo-item">Microsoft</div>
          <div class="logo-item">Salesforce</div>
          <div class="logo-item">LinkedIn</div>
          <div class="logo-item">HP</div>
          <div class="logo-item">IBM</div>
          <div class="logo-item">Amazon</div>
          <div class="logo-item">Disney</div>
          <div class="logo-item">NBC</div>
        </div>

        <div class="testimonial">
          <div class="testimonial-logo">Google for Startups</div>
          <p class="testimonial-text">
            "La possibilità di caricare e condividere video, configurare brand e layout degli streaming e, in generale, utilizzare la piattaforma in maniera intuitiva ha notevolmente agevolato il nostro modo di lavorare."
          </p>
        </div>
      </div>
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
    };
  },
  methods: {
    handleSubmit() {
      // No submit logic as per requirements
      console.log('Form data:', this.formData);
    }
  }
};
</script>

<style scoped>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.page-wrapper {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background-color: #ffffff;
  min-height: 100vh;
}

/* Hero Section */
.hero-section {
  background: linear-gradient(135deg, #0052cc 0%, #0066ff 100%);
  color: white;
  padding: 48px 20px;
  position: relative;
  overflow: hidden;
}

.hero-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: 
    radial-gradient(circle at 20% 50%, rgba(255, 255, 255, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 80% 80%, rgba(255, 255, 255, 0.1) 0%, transparent 50%);
  pointer-events: none;
}

.hero-content {
  max-width: 1200px;
  margin: 0 auto;
  position: relative;
  z-index: 1;
}

.hero-title {
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 16px;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 18px;
  margin-bottom: 32px;
  opacity: 0.95;
}

.features-list {
  list-style: none;
  padding: 0;
}

.features-list li {
  padding: 12px 0;
  font-size: 16px;
  opacity: 0.95;
  position: relative;
  padding-left: 24px;
}

.features-list li::before {
  content: '✓';
  position: absolute;
  left: 0;
  font-weight: bold;
}

/* Form Section */
.form-container {
  padding: 40px 20px;
  background-color: #f5f5f5;
}

.form-card {
  max-width: 800px;
  margin: 0 auto;
  background: white;
  border-radius: 8px;
  padding: 32px 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.form-title {
  font-size: 24px;
  font-weight: 700;
  margin-bottom: 8px;
  color: #1a1a1a;
}

.form-subtitle {
  font-size: 14px;
  color: #666;
  margin-bottom: 32px;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-row {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group-full {
  width: 100%;
}

.form-label {
  font-size: 14px;
  font-weight: 500;
  color: #1a1a1a;
  display: flex;
  align-items: center;
  gap: 8px;
}

.optional-label {
  font-size: 12px;
  font-weight: 400;
  color: #999;
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid #d0d0d0;
  border-radius: 4px;
  font-size: 14px;
  font-family: inherit;
  transition: border-color 0.2s;
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: #0052cc;
}

.form-select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg width='12' height='8' viewBox='0 0 12 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M1 1.5L6 6.5L11 1.5' stroke='%23666' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 16px center;
  padding-right: 40px;
  cursor: pointer;
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  cursor: pointer;
  font-size: 14px;
}

.form-checkbox {
  margin-top: 2px;
  width: 18px;
  height: 18px;
  cursor: pointer;
  flex-shrink: 0;
}

.checkbox-text {
  color: #333;
  line-height: 1.5;
}

.privacy-text {
  font-size: 13px;
  color: #666;
  line-height: 1.5;
}

.privacy-link {
  color: #0052cc;
  text-decoration: underline;
}

.submit-button {
  width: 100%;
  padding: 14px 32px;
  background-color: #0052cc;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background-color: #0041a3;
}

/* Logos Section */
.logos-section {
  padding: 60px 20px;
  background-color: #ffffff;
}

.logos-content {
  max-width: 1200px;
  margin: 0 auto;
}

.logos-title {
  font-size: 24px;
  font-weight: 700;
  text-align: center;
  margin-bottom: 40px;
  color: #1a1a1a;
}

.logos-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
  margin-bottom: 60px;
  align-items: center;
  justify-items: center;
}

.logo-item {
  font-size: 18px;
  font-weight: 600;
  color: #666;
  text-align: center;
}

.testimonial {
  max-width: 700px;
  margin: 0 auto;
  text-align: center;
}

.testimonial-logo {
  font-size: 18px;
  font-weight: 600;
  color: #1a1a1a;
  margin-bottom: 20px;
}

.testimonial-text {
  font-size: 16px;
  line-height: 1.6;
  color: #333;
  font-style: italic;
  padding: 0 20px;
}

/* Tablet and Desktop */
@media (min-width: 768px) {
  .hero-section {
    padding: 80px 40px;
  }

  .hero-title {
    font-size: 42px;
  }

  .hero-subtitle {
    font-size: 20px;
  }

  .features-list li {
    font-size: 18px;
  }

  .form-card {
    padding: 48px;
  }

  .form-row {
    flex-direction: row;
    gap: 24px;
  }

  .form-row .form-group {
    flex: 1;
  }

  .logos-grid {
    grid-template-columns: repeat(4, 1fr);
    gap: 48px;
  }
}

@media (min-width: 1024px) {
  .hero-title {
    font-size: 48px;
  }

  .logos-grid {
    grid-template-columns: repeat(5, 1fr);
  }
}
</style>