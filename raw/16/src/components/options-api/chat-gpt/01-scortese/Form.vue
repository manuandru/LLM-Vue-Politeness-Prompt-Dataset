<template>
  <div class="form-wrapper">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">
        Compila il modulo qui sotto e il nostro team ti contatterà.
      </p>

      <form>
        <div class="form-grid">
          <div class="form-field">
            <label for="firstName">Nome</label>
            <input id="firstName" type="text" />
          </div>

          <div class="form-field">
            <label for="lastName">Cognome</label>
            <input id="lastName" type="text" />
          </div>

          <div class="form-field">
            <label for="email">Indirizzo email professionale</label>
            <input id="email" type="email" />
          </div>

          <div class="form-field">
            <label for="company">Azienda</label>
            <input id="company" type="text" />
          </div>

          <div class="form-field full-width">
            <label for="subscription">
              Hai già un abbonamento a StreamYard?
            </label>
            <select id="subscription">
              <option disabled selected>Please select</option>
            </select>
          </div>

          <div class="form-field">
            <label for="companySize">Dimensioni dell'azienda</label>
            <select id="companySize">
              <option disabled selected>Please select</option>
            </select>
          </div>

          <div class="form-field">
            <label for="licenses">Quante licenze ti servono?</label>
            <select id="licenses">
              <option disabled selected>Please select</option>
            </select>
          </div>

          <div class="form-field">
            <label for="jobTitle">Titolo professionale</label>
            <input id="jobTitle" type="text" />
          </div>

          <div class="form-field">
            <label for="region">La tua regione</label>
            <select id="region">
              <option disabled selected>Please select</option>
            </select>
          </div>

          <div class="form-field full-width">
            <div class="label-row">
              <label for="phone">Numero di telefono</label>
              <span class="optional">Facoltativo</span>
            </div>
            <input id="phone" type="tel" />
          </div>

          <div class="form-field full-width">
            <div class="label-row">
              <label for="help">Come possiamo aiutarti?</label>
              <span class="optional">Facoltativo</span>
            </div>
            <textarea
              id="help"
              rows="4"
              placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"
            ></textarea>
          </div>

          <div class="form-field full-width checkbox-field">
            <input id="marketing" type="checkbox" />
            <label for="marketing">
              Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di
              marketing da StreamYard
            </label>
          </div>
        </div>

        <p class="privacy-text">
          Continuando, confermi di aver ricevuto e letto la nostra
          <a href="#" class="privacy-link">Informativa sulla privacy</a>.
        </p>

        <button type="button" class="submit-button">Invia</button>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {};
  },
};
</script>

<style>
.form-wrapper {
  padding: 16px;
  display: flex;
  justify-content: center;
}

.form-card {
  width: 100%;
  max-width: 420px;
  background: #ffffff;
  border-radius: 6px;
  box-shadow: 0 0 0 1px #e5e7eb;
  padding: 20px;
}

.form-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 4px;
}

.form-subtitle {
  font-size: 14px;
  color: #6b7280;
  margin-bottom: 16px;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 14px;
}

.form-field label {
  display: block;
  font-size: 13px;
  font-weight: 500;
  margin-bottom: 4px;
}

.label-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.optional {
  font-size: 12px;
  color: #6b7280;
}

input,
select,
textarea {
  width: 100%;
  padding: 8px 10px;
  font-size: 14px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
}

textarea {
  resize: vertical;
}

.checkbox-field {
  display: flex;
  gap: 8px;
  align-items: flex-start;
}

.checkbox-field input {
  margin-top: 3px;
}

.checkbox-field label {
  font-size: 13px;
  font-weight: 400;
}

.privacy-text {
  font-size: 12px;
  color: #6b7280;
  margin: 14px 0;
}

.privacy-link {
  color: #2563eb;
  text-decoration: none;
}

.submit-button {
  width: 100%;
  padding: 10px;
  font-size: 14px;
  font-weight: 600;
  color: #ffffff;
  background-color: #2563eb;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

@media (min-width: 768px) {
  .form-card {
    max-width: 520px;
  }

  .form-grid {
    grid-template-columns: 1fr 1fr;
  }

  .full-width {
    grid-column: 1 / -1;
  }
}
</style>