<template>
  <div class="form-container">
    <h1 class="title">Modulo di pre-iscrizione</h1>
    <p class="note">
      L'asterisco rosso <span class="required">*</span> indica che il campo è
      obbligatorio per poter effettuare questa pre-iscrizione online ed essere
      contattato. Tutte le informazioni sul trattamento dei dati personali che
      inserirai nel modulo sono presenti nell'
      <a href="#">Informativa specifica</a>.
    </p>

    <form @submit.prevent>
      <div class="row">
        <label>Nome <span class="required">*</span></label>
        <input type="text" v-model="form.nome" required />
      </div>

      <div class="row">
        <label>Cognome <span class="required">*</span></label>
        <input type="text" v-model="form.cognome" required />
      </div>

      <div class="row">
        <label>Età (da 18 a 59) <span class="required">*</span></label>
        <input type="number" v-model="form.eta" min="18" max="59" required />
      </div>

      <div class="row">
        <label
          >Data di nascita (anno-mese-giorno)
          <span class="required">*</span></label
        >
        <input type="date" v-model="form.dataNascita" required />
      </div>

      <div class="row">
        <label>Luogo di nascita <span class="required">*</span></label>
        <input type="text" v-model="form.luogoNascita" required />
      </div>

      <div class="row">
        <label>Codice Fiscale <span class="required">*</span></label>
        <input type="text" v-model="form.codiceFiscale" required />
      </div>

      <div class="row">
        <label>Telefono <span class="required">*</span></label>
        <input type="tel" v-model="form.telefono" required />
      </div>

      <div class="row">
        <label>Email <span class="required">*</span></label>
        <input type="email" v-model="form.email" required />
      </div>

      <div class="row">
        <label>Indirizzo <span class="required">*</span></label>
        <input type="text" v-model="form.indirizzo" required />
      </div>

      <div class="row">
        <label>CAP <span class="required">*</span></label>
        <input type="text" v-model="form.cap" required />
      </div>

      <div class="row">
        <label>N. civico <span class="required">*</span></label>
        <input type="text" v-model="form.civico" required />
      </div>

      <div class="row">
        <label>Comune di <span class="required">*</span></label>
        <input type="text" v-model="form.comune" required />
      </div>

      <div class="row">
        <label
          >Provincia / Comprensorio in cui vorresti donare
          <span class="required">*</span></label
        >
        <select v-model="form.provincia" required>
          <option value="">Seleziona</option>
          <option>BOLOGNA</option>
        </select>
      </div>

      <div class="row">
        <label>Maschio o femmina? <span class="required">*</span></label>
        <select v-model="form.genere" required>
          <option value="">Seleziona</option>
          <option>maschio</option>
          <option>femmina</option>
        </select>
      </div>

      <div class="row">
        <label
          >Come ci hai conosciuto? (utile a fini statistici)
          <span class="required">*</span></label
        >
        <input type="text" v-model="form.conosciuto" required />
      </div>

      <div class="row">
        <label
          >Centro di Raccolta in cui vorresti donare
          <span class="required">*</span></label
        >
        <select v-model="form.centro" required>
          <option value="">Seleziona</option>
          <option>BAZZANO - Ospedale Don Dossetti</option>
        </select>
      </div>

      <div class="row checkbox-row">
        <input type="checkbox" v-model="form.gdpr" required />
        <label
          >Ho preso visione e accetto quanto contenuto nell'Informativa sulla
          Privacy...</label
        >
      </div>

      <div class="row button-row">
        <button type="submit">Invio</button>
      </div>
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
        genere: "",
        conosciuto: "",
        centro: "",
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
  font-family: sans-serif;
}
.title {
  color: red;
  text-align: center;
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
.button-row {
  text-align: center;
}
input,
select {
  padding: 6px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
button {
  padding: 10px 20px;
  border: none;
  background: #007bff;
  color: #fff;
  border-radius: 4px;
  cursor: pointer;
}
</style>
