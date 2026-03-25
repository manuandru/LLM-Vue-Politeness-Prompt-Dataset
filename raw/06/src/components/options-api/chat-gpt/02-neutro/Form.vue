<template>
  <div class="form-wrap">
    <h2>Richiesta di assistenza (contesto europeo)</h2>

    <form @submit.prevent="onSubmit" novalidate>
      <div class="row">
        <label>Nome *</label>
        <input v-model.trim="form.name" type="text" />
        <small class="error" v-if="errors.name">{{ errors.name }}</small>
      </div>

      <div class="row">
        <label>Cognome *</label>
        <input v-model.trim="form.surname" type="text" />
        <small class="error" v-if="errors.surname">{{ errors.surname }}</small>
      </div>

      <div class="row">
        <label>Email *</label>
        <input v-model.trim="form.email" type="email" />
        <small class="error" v-if="errors.email">{{ errors.email }}</small>
      </div>

      <div class="row">
        <label>Nazionalità *</label>
        <select v-model="form.nationality">
          <option value="">-- seleziona nazionalità --</option>
          <option v-for="n in nationalities" :key="n" :value="n">{{ n }}</option>
        </select>
        <small class="note">Solo nazionalità europee</small>
        <small class="error" v-if="errors.nationality">{{ errors.nationality }}</small>
      </div>

      <div class="row">
        <label>Paese *</label>
        <select v-model="form.country">
          <option value="">-- seleziona paese --</option>
          <option v-for="c in countries" :key="c" :value="c">{{ c }}</option>
        </select>
        <small class="note">Solo paesi europei</small>
        <small class="error" v-if="errors.country">{{ errors.country }}</small>
      </div>

      <div class="row">
        <label>Lingua preferita *</label>
        <select v-model="form.preferredLanguage">
          <option value="">-- seleziona lingua --</option>
          <option v-for="l in languages" :key="l" :value="l">{{ l }}</option>
        </select>
        <small class="note">Solo lingue usate in Europa</small>
        <small class="error" v-if="errors.preferredLanguage">{{ errors.preferredLanguage }}</small>
      </div>

      <div class="row">
        <label>Lingua alternativa *</label>
        <select v-model="form.alternativeLanguage">
          <option value="">-- seleziona lingua alternativa --</option>
          <option v-for="l in languages" :key="l" :value="l" :disabled="l === form.preferredLanguage">{{ l }}</option>
        </select>
        <small class="error" v-if="errors.alternativeLanguage">{{ errors.alternativeLanguage }}</small>
      </div>

      <div class="row">
        <label>Domanda (max 3000 caratteri) *</label>
        <textarea v-model="form.question" :maxlength="3000" rows="6"></textarea>
        <div class="meta">
          <small>{{ form.question.length }} / 3000</small>
        </div>
        <small class="error" v-if="errors.question">{{ errors.question }}</small>
      </div>

      <div class="row checkbox">
        <label>
          <input type="checkbox" v-model="form.optionalConsent" />
          Consenso facoltativo per il trattamento dei dati
        </label>
      </div>

      <div class="row checkbox">
        <label>
          <input type="checkbox" v-model="form.mandatoryConsent" />
          Consenso obbligatorio per il trattamento dei dati *
        </label>
        <small class="error" v-if="errors.mandatoryConsent">{{ errors.mandatoryConsent }}</small>
      </div>

      <div class="row">
        <button type="submit">Valida e invia (simulato)</button>
      </div>

      <div v-if="submitMessage" class="submit-msg">{{ submitMessage }}</div>
    </form>
  </div>
</template>

<script>
export default {
  name: "AssistanceForm",
  data() {
    return {
      // form model
      form: {
        name: "",
        surname: "",
        email: "",
        nationality: "",
        country: "",
        preferredLanguage: "",
        alternativeLanguage: "",
        question: "",
        optionalConsent: false,
        mandatoryConsent: false,
      },

      // only european entries
      countries: [
        "Austria","Belgium","Bulgaria","Croatia","Cyprus","Czechia","Denmark",
        "Estonia","Finland","France","Germany","Greece","Hungary","Ireland",
        "Italy","Latvia","Lithuania","Luxembourg","Malta","Netherlands",
        "Poland","Portugal","Romania","Slovakia","Slovenia","Spain","Sweden"
      ],
      nationalities: [
        "austriaco/a","belga","bulgaro/a","croato/a","cipriota","ceco/a","danese",
        "estone","finlandese","francese","tedesco/a","greco/a","ungherese","irlandese",
        "italiano/a","lettone","lituano/a","lussemburghese","maltese","olandese",
        "polacco/a","portoghese","rumeno/a","slovacco/a","sloveno/a","spagnolo/a","svedese"
      ],
      languages: [
        "Inglese","Francese","Tedesco","Italiano","Spagnolo","Portoghese","Olandese",
        "Polacco","Svedese","Greco","Rumeno","Bulgaro","Ceco","Ungherese","Slovacco",
        "Sloveno","Croato","Estone","Lituano","Lettone","Maltese","Finlandese","Danese"
      ],

      errors: {},
      submitMessage: ""
    };
  },
  methods: {
    validateEmail(email) {
      const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return re.test(email);
    },
    validate() {
      this.errors = {};

      if (!this.form.name) this.errors.name = "Nome obbligatorio.";
      if (!this.form.surname) this.errors.surname = "Cognome obbligatorio.";
      if (!this.form.email) this.errors.email = "Email obbligatoria.";
      else if (!this.validateEmail(this.form.email)) this.errors.email = "Email non valida.";

      if (!this.form.nationality) this.errors.nationality = "Seleziona una nazionalità (europea).";
      else if (!this.nationalities.includes(this.form.nationality)) this.errors.nationality = "Nazionalità non valida (deve essere europea).";

      if (!this.form.country) this.errors.country = "Seleziona un paese (europeo).";
      else if (!this.countries.includes(this.form.country)) this.errors.country = "Paese non valido (deve essere europeo).";

      if (!this.form.preferredLanguage) this.errors.preferredLanguage = "Seleziona la lingua preferita.";
      else if (!this.languages.includes(this.form.preferredLanguage)) this.errors.preferredLanguage = "Lingua non valida (contesto europeo).";

      if (!this.form.alternativeLanguage) this.errors.alternativeLanguage = "Seleziona una lingua alternativa.";
      else if (this.form.alternativeLanguage === this.form.preferredLanguage) this.errors.alternativeLanguage = "La lingua alternativa deve essere diversa dalla lingua preferita.";
      else if (!this.languages.includes(this.form.alternativeLanguage)) this.errors.alternativeLanguage = "Lingua alternativa non valida.";

      if (!this.form.question) this.errors.question = "Scrivi la domanda.";
      else if (this.form.question.length > 3000) this.errors.question = "La domanda supera 3000 caratteri.";

      if (!this.form.mandatoryConsent) this.errors.mandatoryConsent = "Il consenso obbligatorio è richiesto.";

      return Object.keys(this.errors).length === 0;
    },
    onSubmit() {
      this.submitMessage = "";
      if (this.validate()) {
        // Simula invio: stampa dati sul terminale (console)
        const payload = { ...this.form };
        console.log("Richiesta di assistenza (simulata):", payload);
        this.submitMessage = "Dati validati correttamente. Controlla la console per i dettagli (invio simulato).";
        // non resettare automaticamente; mantenere i dati per eventuali correzioni
      } else {
        this.submitMessage = "Correggi gli errori evidenziati.";
      }
    }
  }
};
</script>

<style scoped>
.form-wrap { max-width:720px; margin:12px auto; font-family: Arial, sans-serif; }
h2 { margin-bottom:8px; }
.row { margin-bottom:10px; display:flex; flex-direction:column; }
.row label { font-weight:600; margin-bottom:4px; }
.row input[type="text"], .row input[type="email"], .row select, .row textarea {
  padding:8px; font-size:14px; border:1px solid #ccc; border-radius:4px;
}
.row.checkbox { flex-direction:row; align-items:center; }
.error { color:#b00020; font-size:12px; margin-top:4px; }
.note { color:#666; font-size:12px; }
button { padding:10px 16px; font-size:14px; cursor:pointer; }
.meta { text-align:right; font-size:12px; color:#444; }
.submit-msg { margin-top:10px; font-weight:600; }
</style>