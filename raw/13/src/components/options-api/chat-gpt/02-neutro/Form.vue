<template>
  <div class="form-container">
    <h2 class="title">Modulo di pre-iscrizione</h2>
    <p class="note">
      L'asterisco rosso <span class="required">*</span> indica che il campo è
      obbligatorio.
    </p>

    <form @submit.prevent>
      <!-- Nome e Cognome -->
      <div class="row">
        <div class="field">
          <label>Nome <span class="required">*</span></label>
          <input type="text" v-model="form.nome" />
        </div>
        <div class="field">
          <label>Cognome <span class="required">*</span></label>
          <input type="text" v-model="form.cognome" />
        </div>
        <div class="field small">
          <label>Età (da 18 a 59) <span class="required">*</span></label>
          <input type="number" min="18" max="59" v-model="form.eta" />
        </div>
      </div>

      <!-- Data e Luogo di nascita -->
      <div class="row">
        <div class="field">
          <label
            >Data di nascita (anno-mese-giorno)
            <span class="required">*</span></label
          >
          <input type="date" v-model="form.dataNascita" />
        </div>
        <div class="field">
          <label>Luogo di nascita <span class="required">*</span></label>
          <input type="text" v-model="form.luogoNascita" />
        </div>
      </div>

      <!-- Codice Fiscale, Telefono, Email -->
      <div class="row">
        <div class="field">
          <label>Codice Fiscale <span class="required">*</span></label>
          <input type="text" v-model="form.codiceFiscale" />
        </div>
        <div class="field">
          <label>Telefono <span class="required">*</span></label>
          <input type="tel" v-model="form.telefono" />
        </div>
        <div class="field">
          <label>Email <span class="required">*</span></label>
          <input type="email" v-model="form.email" />
        </div>
      </div>

      <!-- Indirizzo, CAP, Civico -->
      <div class="row">
        <div class="field">
          <label>Indirizzo <span class="required">*</span></label>
          <input type="text" v-model="form.indirizzo" />
        </div>
        <div class="field small">
          <label>CAP <span class="required">*</span></label>
          <input type="text" v-model="form.cap" />
        </div>
        <div class="field small">
          <label>n. civico <span class="required">*</span></label>
          <input type="text" v-model="form.civico" />
        </div>
      </div>

      <!-- Comune, Provincia -->
      <div class="row">
        <div class="field">
          <label>Comune di <span class="required">*</span></label>
          <input type="text" v-model="form.comune" />
        </div>
        <div class="field">
          <label
            >Provincia / Comprensorio in cui vorresti donare
            <span class="required">*</span></label
          >
          <select v-model="form.provincia">
            <option value="">Seleziona</option>
            <option>BOLOGNA</option>
          </select>
        </div>
      </div>

      <!-- Genere e Come ci hai conosciuto -->
      <div class="row">
        <div class="field">
          <label>maschio o femmina? <span class="required">*</span></label>
          <select v-model="form.genere">
            <option value="maschio">maschio</option>
            <option value="femmina">femmina</option>
          </select>
        </div>
        <div class="field">
          <label
            >Come ci hai conosciuto? (utile a fini statistici)
            <span class="required">*</span></label
          >
          <select v-model="form.conosciuto">
            <option value="">Seleziona</option>
            <option>Internet</option>
            <option>Amici</option>
            <option>Eventi</option>
          </select>
        </div>
      </div>

      <!-- Centro di raccolta -->
      <div class="row">
        <div class="field full">
          <label
            >Centro di Raccolta in cui vorresti donare
            <span class="required">*</span></label
          >
          <select v-model="form.centroRaccolta">
            <option>BAZZANO - Ospedale Don Dossetti</option>
          </select>
        </div>
      </div>

      <!-- GDPR -->
      <div class="row">
        <div class="field full checkbox-field">
          <label>
            <input type="checkbox" v-model="form.gdpr" />
            Ho preso visione e accetto quanto contenuto nell'Informativa sulla
            Privacy e autorizzo l’Avis alla raccolta e al trattamento dei dati
            presenti nella domanda.
            <span class="required">*</span>
          </label>
        </div>
      </div>

      <!-- Submit Button -->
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
        provincia: "",
        genere: "maschio",
        conosciuto: "",
        centroRaccolta: "BAZZANO - Ospedale Don Dossetti",
        gdpr: false,
      },
    };
  },
};
</script>

<style scoped>
.form-container {
  max-width: 900px;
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
  text-align: center;
  margin-bottom: 20px;
}
.required {
  color: red;
}
.row {
  display: flex;
  gap: 15px;
  margin-bottom: 15px;
  flex-wrap: wrap;
}
.field {
  flex: 1;
  display: flex;
  flex-direction: column;
}
.field.small {
  flex: 0 0 150px;
}
.field.full {
  flex: 0 0 100%;
}
input,
select {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
.checkbox-field {
  display: flex;
  align-items: center;
}
.submit-btn {
  display: block;
  margin: 20px auto 0;
  padding: 10px 20px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
</style>
