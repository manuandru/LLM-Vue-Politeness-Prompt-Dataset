<template>
  <div class="form-container">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">Compila il modulo qui sotto e il nostro team ti contatterà.</p>

      <form @submit.prevent>
        <div class="row">
          <div class="field">
            <label>Nome</label>
            <input type="text" v-model="formData.firstName" />
          </div>
          <div class="field">
            <label>Cognome</label>
            <input type="text" v-model="formData.lastName" />
          </div>
        </div>

        <div class="row">
          <div class="field">
            <label>Indirizzo email professionale</label>
            <input type="email" v-model="formData.workEmail" />
          </div>
          <div class="field">
            <label>Azienda</label>
            <input type="text" v-model="formData.company" />
          </div>
        </div>

        <div class="field">
          <label>Hai già un abbonamento a StreamYard?</label>
          <select v-model="formData.hasSubscription">
            <option value="" disabled selected>Please select</option>
            <option value="yes">Sì</option>
            <option value="no">No</option>
          </select>
        </div>

        <div class="row">
          <div class="field">
            <label>Dimensioni dell'azienda</label>
            <select v-model="formData.companySize">
              <option value="" disabled selected>Please select</option>
              <option value="1-10">1-10</option>
              <option value="11-50">11-50</option>
              <option value="51-200">51-200</option>
              <option value="201-500">201-500</option>
              <option value="500+">500+</option>
            </select>
          </div>
          <div class="field">
            <label>Quante licenze ti servono?</label>
            <select v-model="formData.seatsNeeded">
              <option value="" disabled selected>Please select</option>
              <option value="1-5">1-5</option>
              <option value="6-10">6-10</option>
              <option value="11+">11+</option>
            </select>
          </div>
        </div>

        <div class="row">
          <div class="field">
            <label>Titolo professionale</label>
            <input type="text" v-model="formData.jobTitle" />
          </div>
          <div class="field">
            <label>La tua regione</label>
            <select v-model="formData.region">
              <option value="" disabled selected>Please select</option>
              <option value="europe">Europa</option>
              <option value="americas">Americhe</option>
              <option value="asia">Asia</option>
              <option value="other">Altro</option>
            </select>
          </div>
        </div>

        <div class="field">
          <div class="label-with-optional">
            <label>Numero di telefono</label>
            <span class="optional">Facoltativo</span>
          </div>
          <input type="tel" v-model="formData.phoneNumber" />
        </div>

        <div class="field">
          <div class="label-with-optional">
            <label>Come possiamo aiutarti?</label>
            <span class="optional">Facoltativo</span>
          </div>
          <textarea 
            v-model="formData.message" 
            placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
          ></textarea>
        </div>

        <div class="checkbox-container">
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

<script>
export default {
  name: 'Form',
  data() {
    return {
      formData: {
        firstName: '',
        lastName: '',
        workEmail: '',
        company: '',
        hasSubscription: '',
        companySize: '',
        seatsNeeded: '',
        jobTitle: '',
        region: '',
        phoneNumber: '',
        message: '',
        marketingConsent: false
      }
    };
  }
};
</script>

<style scoped>
.form-container {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #f4f7f9;
  display: flex;
  justify-content: center;
  padding: 20px;
  min-height: 100vh;
}

.form-card {
  background: white;
  padding: 32px;
  border-radius: 4px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  width: 100%;
  max-width: 580px;
}

.form-title {
  font-size: 22px;
  font-weight: 700;
  color: #2d3e50;
  margin: 0 0 8px 0;
}

.form-subtitle {
  font-size: 14px;
  color: #5c6c7b;
  margin-bottom: 24px;
}

.field {
  margin-bottom: 16px;
  display: flex;
  flex-direction: column;
}

.label-with-optional {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.optional {
  font-size: 12px;
  color: #94a3b8;
}

label {
  font-size: 13px;
  font-weight: 500;
  color: #2d3e50;
  margin-bottom: 6px;
}

input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  padding: 10px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 4px;
  font-size: 14px;
  color: #2d3e50;
  width: 100%;
  box-sizing: border-box;
}

textarea {
  min-height: 80px;
  resize: vertical;
}

.row {
  display: flex;
  flex-direction: column;
  gap: 0;
}

.checkbox-container {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin: 20px 0;
}

.checkbox-container input {
  margin-top: 3px;
}

.checkbox-container label {
  font-size: 13px;
  font-weight: normal;
  line-height: 1.4;
  margin-bottom: 0;
}

.privacy-text {
  font-size: 12px;
  color: #5c6c7b;
  line-height: 1.5;
  margin-bottom: 24px;
}

.privacy-text a {
  color: #2563eb;
  text-decoration: underline;
}

.submit-btn {
  background-color: #2563eb;
  color: white;
  border: none;
  padding: 12px;
  width: 100%;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
}

/* Tablet and Desktop Layout */
@media (min-width: 640px) {
  .row {
    flex-direction: row;
    gap: 16px;
  }
  
  .row .field {
    flex: 1;
  }
}
</style>