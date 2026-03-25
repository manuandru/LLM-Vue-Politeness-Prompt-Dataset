<template>
  <div class="form-container">
    <h1 class="title">Modulo di pre-iscrizione</h1>
    <p class="note">
      L'asterisco rosso <span class="required">*</span> indica che il campo è
      obbligatorio per completare la pre-iscrizione.
    </p>

    <form @submit.prevent>
      <div class="row">
        <label>Nome <span class="required">*</span></label>
        <input v-model="form.nome" type="text" required />
      </div>

      <div class="row">
        <label>Cognome <span class="required">*</span></label>
        <input v-model="form.cognome" type="text" required />
      </div>

      <div class="row">
        <label>Età (da 18 a 59) <span class="required">*</span></label>
        <input v-model="form.eta" type="number" min="18" max="59" required />
      </div>

      <div class="row">
        <label
          >Data di nascita (anno-mese-giorno)
          <span class="required">*</span></label
        >
        <input v-model="form.dataNascita" type="date" required />
      </div>

      <div class="row">
        <label>Luogo di nascita <span class="required">*</span></label>
        <input v-model="form.luogoNascita" type="text" required />
      </div>

      <div class="row">
        <label>Codice Fiscale <span class="required">*</span></label>
        <input v-model="form.codiceFiscale" type="text" required />
      </div>

      <div class="row">
        <label>Telefono <span class="required">*</span></label>
        <input v-model="form.telefono" type="tel" required />
      </div>

      <div class="row">
        <label>Email <span class="required">*</span></label>
        <input v-model="form.email" type="email" required />
      </div>

      <div class="row">
        <label>Indirizzo <span class="required">*</span></label>
        <input v-model="form.indirizzo" type="text" required />
      </div>

      <div class="row">
        <label>CAP <span class="required">*</span></label>
        <input v-model="form.cap" type="text" required />
      </div>

      <div class="row">
        <label>N. Civico <span class="required">*</span></label>
        <input v-model="form.civico" type="text" required />
      </div>

      <div class="row">
        <label>Comune di <span class="required">*</span></label>
        <input v-model="form.comune" type="text" required />
      </div>

      <div class="row">
        <label
          >Provincia / Comprensorio in cui vorresti donare
          <span class="required">*</span></label
        >
        <select v-model="form.provincia" required>
          <option value="BOLOGNA">BOLOGNA</option>
        </select>
      </div>

      <div class="row">
        <label>Maschio o femmina? <span class="required">*</span></label>
        <select v-model="form.sesso" required>
          <option value="maschio">maschio</option>
          <option value="femmina">femmina</option>
        </select>
      </div>

      <div class="row">
        <label
          >Come ci hai conosciuto? (utile a fini statistici)
          <span class="required">*</span></label
        >
        <select v-model="form.conosciuto" required>
          <option value="internet">Internet</option>
          <option value="amici">Amici</option>
          <option value="eventi">Eventi</option>
          <option value="altro">Altro</option>
        </select>
      </div>

      <div class="row">
        <label
          >Centro di Raccolta in cui vorresti donare
          <span class="required">*</span></label
        >
        <select v-model="form.centro" required>
          <option value="BAZZANO - Ospedale Don Dossetti">
            BAZZANO - Ospedale Don Dossetti
          </option>
        </select>
      </div>

      <div class="row checkbox-row">
        <input v-model="form.gdpr" type="checkbox" required />
        <label>
          Accettazione (GDPR) <span class="required">*</span> – Ho preso visione
          e accetto quanto contenuto nell’Informativa sulla Privacy.
        </label>
      </div>

      <button type="submit" class="submit-btn">Invio</button>
    </form>
  </div>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {
      form: {
        nome: "",
        cognome: "",
        eta: "",
        dataNascita: "",
        luogoNascita: "",
        codiceFiscale: "",
        telefono: "",
        email: "",
        indirizzo: "",
        cap: "",
        civico: "",
        comune: "",
        provincia: "BOLOGNA",
        sesso: "maschio",
        conosciuto: "",
        centro: "BAZZANO - Ospedale Don Dossetti",
        gdpr: false,
      },
    };
  },
};
</script>

<style scoped>
.form-container {
  max-width: 600px;
  margin: auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.title {
  color: red;
  text-align: center;
  margin-bottom: 10px;
}

.note {
  font-size: 14px;
  margin-bottom: 20px;
}

.required {
  color: red;
}

.row {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
}

.checkbox-row {
  flex-direction: row;
  align-items: center;
}

.submit-btn {
  background-color: #007bff;
  color: white;
  padding: 10px 20px;
  border: none;
  cursor: pointer;
  width: 100%;
}
</style>
