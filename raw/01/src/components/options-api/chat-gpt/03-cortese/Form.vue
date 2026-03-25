<template>
  <div class="form-wrapper">
    <!-- Header -->
    <header class="header">
      <h1><strong>PASSIONE</strong>BEAUTY</h1>
    </header>

    <!-- Titolo -->
    <h2 class="title">INVIA UNA RICHIESTA</h2>

    <!-- Form -->
    <form @submit.prevent>
      <!-- Email -->
      <div class="form-group">
        <label for="email">E-mail *</label>
        <input
          id="email"
          type="email"
          v-model="form.email"
          required
        />
      </div>

      <!-- Nome e Cognome -->
      <div class="form-row">
        <div class="form-group">
          <label for="nome">Nome *</label>
          <input
            id="nome"
            type="text"
            v-model="form.nome"
            required
          />
        </div>

        <div class="form-group">
          <label for="cognome">Cognome *</label>
          <input
            id="cognome"
            type="text"
            v-model="form.cognome"
            required
          />
        </div>
      </div>

      <!-- Numero di telefono -->
      <div class="form-group">
        <label>Numero di telefono</label>
        <div class="phone-row">
          <select v-model="form.country">
            <option value="IT">Italy (Italia)</option>
          </select>

          <span class="prefix">+39</span>

          <input
            type="tel"
            v-model="form.telefono"
          />
        </div>
      </div>

      <!-- Numero d'ordine -->
      <div class="form-group">
        <label for="ordine">Numero d'ordine</label>
        <input
          id="ordine"
          type="text"
          v-model="form.ordine"
          placeholder="Inserire solo numeri (senza caratteri aggiuntivi)"
        />
      </div>

      <!-- Oggetto -->
      <div class="form-group">
        <label for="oggetto">Oggetto della richiesta *</label>
        <input
          id="oggetto"
          type="text"
          v-model="form.oggetto"
          required
        />
      </div>

      <!-- Descrizione -->
      <div class="form-group">
        <label for="descrizione">Descrizione</label>
        <textarea
          id="descrizione"
          rows="5"
          v-model="form.descrizione"
          placeholder="Scrivi la richiesta. Un agente dell’assistenza risponderà appena possibile."
        ></textarea>
      </div>

      <!-- Allegati -->
      <div class="form-group">
        <label for="allegati">Allegati</label>
        <input
          id="allegati"
          type="file"
        />
      </div>

      <!-- Bottone -->
      <button type="submit" class="submit-button">
        INVIA
      </button>
    </form>
  </div>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {
      form: {
        email: "",
        nome: "",
        cognome: "",
        country: "IT",
        telefono: "",
        ordine: "",
        oggetto: "",
        descrizione: ""
      }
    };
  }
};
</script>

<style scoped>
.form-wrapper {
  max-width: 900px;
  margin: 0 auto;
  padding: 24px;
  font-family: Arial, sans-serif;
}

.header {
  text-align: center;
  margin-bottom: 32px;
}

.title {
  margin-bottom: 24px;
  font-size: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.form-row {
  display: flex;
  gap: 16px;
}

.form-row .form-group {
  flex: 1;
}

label {
  margin-bottom: 6px;
  font-size: 14px;
}

input,
textarea,
select {
  padding: 8px;
  font-size: 14px;
  border: 1px solid #000;
}

.phone-row {
  display: flex;
  gap: 8px;
  align-items: center;
}

.phone-row select {
  min-width: 160px;
}

.prefix {
  padding: 8px;
  border: 1px solid #000;
}

.submit-button {
  margin-top: 24px;
  padding: 10px 24px;
  background-color: #000;
  color: #fff;
  border: none;
  cursor: pointer;
}
</style>

