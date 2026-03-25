<template>
  <div class="form-wrapper">
    <h1 class="brand">PASSIONE<span>BEAUTY</span></h1>

    <h2 class="title">INVIA UNA RICHIESTA</h2>

    <form>
      <!-- Email -->
      <div class="field">
        <label>E-mail*</label>
        <input type="email" v-model="form.email" required />
      </div>

      <!-- Nome / Cognome -->
      <div class="row">
        <div class="field">
          <label>Nome*</label>
          <input type="text" v-model="form.nome" required />
        </div>

        <div class="field">
          <label>Cognome*</label>
          <input type="text" v-model="form.cognome" required />
        </div>
      </div>

      <!-- Telefono -->
      <div class="field">
        <label>Numero di telefono</label>
        <div class="phone-row">
          <select v-model="form.country">
            <option value="IT">Italy (Italia)</option>
          </select>
          <input type="text" value="+39" disabled />
          <input
            type="tel"
            v-model="form.telefono"
            placeholder=""
          />
        </div>
      </div>

      <!-- Numero ordine -->
      <div class="field">
        <label>Numero d'ordine</label>
        <small>Inserire solo numeri (senza caratteri aggiuntivi)</small>
        <input type="text" v-model="form.ordine" />
      </div>

      <!-- Oggetto -->
      <div class="field">
        <label>Oggetto della richiesta*</label>
        <input type="text" v-model="form.oggetto" required />
      </div>

      <!-- Descrizione -->
      <div class="field">
        <label>Descrizione</label>
        <textarea
          v-model="form.descrizione"
          placeholder="Scrivi la richiesta. Un agente dell’assistenza risponderà appena possibile."
        ></textarea>
      </div>

      <!-- Allegati -->
      <div class="field">
        <label>Allegati</label>
        <input type="file" />
      </div>

      <!-- Invio -->
      <button type="button" class="submit">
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
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

.brand {
  text-align: center;
  font-weight: bold;
  letter-spacing: 2px;
}

.brand span {
  font-weight: normal;
}

.title {
  margin: 40px 0 20px;
  font-size: 18px;
}

.field {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 6px;
  font-size: 14px;
}

small {
  display: block;
  margin-bottom: 6px;
  font-size: 12px;
  color: #555;
}

input,
textarea,
select {
  width: 100%;
  padding: 10px;
  border: 1px solid #000;
  box-sizing: border-box;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

.row {
  display: flex;
  gap: 20px;
}

.phone-row {
  display: flex;
  gap: 10px;
}

.phone-row select {
  width: 200px;
}

.phone-row input[disabled] {
  width: 80px;
  background: #f5f5f5;
}

.submit {
  margin-top: 30px;
  background: #000;
  color: #fff;
  border: none;
  padding: 12px 30px;
  cursor: pointer;
}
</style>

