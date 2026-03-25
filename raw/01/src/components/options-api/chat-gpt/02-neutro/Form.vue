<template>
  <div class="container">
    <!-- Header -->
    <header class="header">
      <h1><strong>PASSIONE</strong>BEAUTY</h1>
    </header>

    <h2>INVIA UNA RICHIESTA</h2>

    <!-- Form -->
    <form>
      <!-- Email -->
      <div class="form-group">
        <label for="email">E-mail*</label>
        <input id="email" type="email" />
      </div>

      <!-- Nome e Cognome -->
      <div class="form-row">
        <div class="form-group">
          <label for="nome">Nome*</label>
          <input id="nome" type="text" />
        </div>

        <div class="form-group">
          <label for="cognome">Cognome*</label>
          <input id="cognome" type="text" />
        </div>
      </div>

      <!-- Numero di telefono -->
      <div class="form-group">
        <label>Numero di telefono</label>
        <div class="phone-row">
          <select>
            <option>Italy (Italia)</option>
          </select>
          <input type="text" placeholder="+39" />
        </div>
      </div>

      <!-- Numero ordine -->
      <div class="form-group">
        <label for="ordine">Numero d'ordine</label>
        <small>Inserire solo numeri (senza caratteri aggiuntivi)</small>
        <input id="ordine" type="text" />
      </div>

      <!-- Oggetto -->
      <div class="form-group">
        <label for="oggetto">Oggetto della richiesta*</label>
        <input id="oggetto" type="text" />
      </div>

      <!-- Descrizione -->
      <div class="form-group">
        <label for="descrizione">Descrizione</label>
        <textarea
          id="descrizione"
          rows="5"
          placeholder="Scrivi la richiesta. Un agente dell’assistenza risponderà appena possibile."
        ></textarea>
      </div>

      <!-- Allegati -->
      <div class="form-group">
        <label>Allegati</label>
        <input type="file" />
      </div>

      <!-- Bottone -->
      <button type="button" class="submit-btn">
        INVIA
      </button>
    </form>
  </div>
</template>

<script>
export default {
  name: "Form"
  // Nessuna logica JS richiesta:
  // niente data, methods o submit
};
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 0 auto;
  font-family: Arial, sans-serif;
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

h1 {
  letter-spacing: 2px;
}

h2 {
  margin-bottom: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.form-row {
  display: flex;
  gap: 20px;
}

.form-row .form-group {
  flex: 1;
}

label {
  font-weight: bold;
  margin-bottom: 5px;
}

small {
  margin-bottom: 5px;
  color: #666;
  font-size: 12px;
}

input,
select,
textarea {
  padding: 10px;
  border: 1px solid #000;
  font-size: 14px;
}

.phone-row {
  display: flex;
  gap: 10px;
}

.submit-btn {
  background-color: #000;
  color: #fff;
  padding: 12px 30px;
  border: none;
  cursor: pointer;
  font-weight: bold;
}

.submit-btn:hover {
  opacity: 0.9;
}
</style>
