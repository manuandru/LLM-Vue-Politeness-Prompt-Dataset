<template>
  <div class="page">
    <div class="form-wrapper">
      <h2 class="form-title">Come può aiutarti il nostro team?</h2>
      <p class="form-subtitle">
        Compila il modulo qui sotto e il nostro team ti contatterà.
      </p>

      <form class="form-grid">
        <div class="field">
          <label>Nome</label>
          <input type="text" />
        </div>

        <div class="field">
          <label>Cognome</label>
          <input type="text" />
        </div>

        <div class="field">
          <label>Indirizzo email professionale</label>
          <input type="email" />
        </div>

        <div class="field">
          <label>Azienda</label>
          <input type="text" />
        </div>

        <div class="field full">
          <label>Hai già un abbonamento a StreamYard?</label>
          <select>
            <option>Please select</option>
          </select>
        </div>

        <div class="field">
          <label>Dimensioni dell'azienda</label>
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

        <div class="field full">
          <label>
            Numero di telefono
            <span class="optional">Facoltativo</span>
          </label>
          <input type="tel" />
        </div>

        <div class="field full">
          <label>
            Come possiamo aiutarti?
            <span class="optional">Facoltativo</span>
          </label>
          <textarea rows="4" placeholder="Parlaci del tuo team e fornisci alcuni dettagli su come intendi utilizzare StreamYard!"></textarea>
        </div>

        <div class="checkbox-field full">
          <input type="checkbox" id="marketing" />
          <label for="marketing">
            Accetto di ricevere aggiornamenti sui prodotti e comunicazioni di marketing da StreamYard
          </label>
        </div>

        <p class="privacy full">
          Continuando, confermi di aver ricevuto e letto la nostra
          <a href="#">Informativa sulla privacy</a>.
        </p>

        <div class="full">
          <button type="button" class="submit-button">Invia</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
</script>

<style>
.page {
  min-height: 100vh;
  background-color: #f5f7fa;
  display: flex;
  justify-content: center;
  padding: 16px;
}

.form-wrapper {
  background: #ffffff;
  width: 100%;
  max-width: 420px;
  border-radius: 6px;
  padding: 24px;
  box-sizing: border-box;
}

.form-title {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 8px;
}

.form-subtitle {
  font-size: 14px;
  color: #555;
  margin-bottom: 24px;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

.field label {
  font-size: 13px;
  margin-bottom: 6px;
  display: block;
}

.field input,
.field select,
.field textarea {
  width: 100%;
  padding: 10px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

.optional {
  font-size: 12px;
  color: #777;
  margin-left: 6px;
}

.checkbox-field {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  font-size: 13px;
}

.checkbox-field input {
  margin-top: 3px;
}

.privacy {
  font-size: 12px;
  color: #555;
}

.privacy a {
  color: #1a73e8;
  text-decoration: none;
}

.submit-button {
  width: 100%;
  background-color: #0b5ed7;
  color: #fff;
  border: none;
  padding: 12px;
  font-size: 15px;
  border-radius: 4px;
  cursor: pointer;
}

.submit-button:hover {
  background-color: #094db3;
}

@media (min-width: 768px) {
  .form-wrapper {
    max-width: 600px;
  }

  .form-grid {
    grid-template-columns: 1fr 1fr;
  }

  .full {
    grid-column: span 2;
  }
}
</style>
