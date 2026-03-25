<template>
  <div class="form-wrapper">
    <div class="form-card">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">
        Compila il modulo qui sotto e il nostro team ti contatterà.
      </p>

      <form>
        <div class="grid two-cols">
          <div class="field">
            <label>Nome</label>
            <input type="text" />
          </div>
          <div class="field">
            <label>Cognome</label>
            <input type="text" />
          </div>
        </div>

        <div class="grid two-cols">
          <div class="field">
            <label>Indirizzo email professionale</label>
            <input type="email" />
          </div>
          <div class="field">
            <label>Azienda</label>
            <input type="text" />
          </div>
        </div>

        <div class="field">
          <label>Hai già un abbonamento a StreamYard?</label>
          <select>
            <option>Please select</option>
          </select>
        </div>

        <div class="grid two-cols">
          <div class="field">
            <label>Dimensioni dell’azienda</label>
            <select>
              <option>Please select</option>
            </select>
          </div>
          <div class="field">
            <label>Quante licenze ti servono?</label>
            <select>
              <option>Please select</option>
            </select>
          </div>
        </div>

        <div class="grid two-cols">
          <div class="field">
            <label>Titolo professionale</label>
            <input type="text" />
          </div>
          <div class="field">
            <label>La tua regione</label>
            <select>
              <option>Please select</option>
            </select>
          </div>
        </div>

        <div class="field">
          <label>Numero di telefono <span class="optional">Facoltativo</span></label>
          <input type="tel" />
        </div>

        <div class="field">
          <label>Come possiamo aiutarti? <span class="optional">Facoltativo</span></label>
          <textarea rows="4" placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"></textarea>
        </div>

        <div class="checkbox-field">
          <input type="checkbox" id="marketing" />
          <label for="marketing">
            Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di marketing da StreamYard
          </label>
        </div>

        <p class="privacy">
          Continuando, confermi di aver ricevuto e letto la nostra
          <a href="#">Informativa sulla privacy</a>.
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
  }
};
</script>

<style>
.form-wrapper {
  padding: 16px;
  display: flex;
  justify-content: center;
}

.form-card {
  background: #ffffff;
  border-radius: 6px;
  padding: 24px;
  width: 100%;
  max-width: 420px;
  box-shadow: 0 0 0 1px #e5e7eb;
}

.form-title {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 8px;
}

.form-subtitle {
  font-size: 14px;
  color: #555;
  margin-bottom: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 16px;
}

.field label {
  font-size: 14px;
  margin-bottom: 6px;
}

.field input,
.field select,
.field textarea {
  padding: 10px;
  font-size: 14px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
}

.optional {
  font-size: 12px;
  color: #6b7280;
}

.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

.checkbox-field {
  display: flex;
  gap: 8px;
  font-size: 14px;
  margin-bottom: 16px;
}

.privacy {
  font-size: 12px;
  color: #555;
  margin-bottom: 20px;
}

.privacy a {
  color: #2563eb;
  text-decoration: none;
}

.submit-button {
  width: 100%;
  padding: 12px;
  background-color: #1d4ed8;
  color: #ffffff;
  font-size: 14px;
  font-weight: 600;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

@media (min-width: 768px) {
  .form-card {
    max-width: 480px;
  }

  .grid.two-cols {
    grid-template-columns: 1fr 1fr;
  }
}
</style>
