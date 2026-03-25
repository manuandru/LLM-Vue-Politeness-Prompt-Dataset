<template>
  <form @submit.prevent="onSubmit" novalidate>
    <div>
      <label for="nome">Nome *</label>
      <input id="nome" v-model.trim="form.nome" type="text" />
      <small v-if="errors.nome" class="error">{{ errors.nome }}</small>
    </div>

    <div>
      <label for="cognome">Cognome *</label>
      <input id="cognome" v-model.trim="form.cognome" type="text" />
      <small v-if="errors.cognome" class="error">{{ errors.cognome }}</small>
    </div>

    <div>
      <label for="email">Email *</label>
      <input id="email" v-model.trim="form.email" type="email" />
      <small v-if="errors.email" class="error">{{ errors.email }}</small>
    </div>

    <div>
      <label for="nazionalita">Nazionalità *</label>
      <select id="nazionalita" v-model="form.nazionalita">
        <option value="">-- seleziona --</option>
        <option v-for="n in nationalities" :key="n" :value="n">{{ n }}</option>
      </select>
      <small v-if="errors.nazionalita" class="error">{{ errors.nazionalita }}</small>
    </div>

    <div>
      <label for="paese">Paese (residenza) *</label>
      <select id="paese" v-model="form.paese">
        <option value="">-- seleziona --</option>
        <option v-for="c in countries" :key="c" :value="c">{{ c }}</option>
      </select>
      <small v-if="errors.paese" class="error">{{ errors.paese }}</small>
    </div>

    <div>
      <label for="linguaPreferita">Lingua preferita *</label>
      <select id="linguaPreferita" v-model="form.linguaPreferita">
        <option value="">-- seleziona --</option>
        <option v-for="l in languages" :key="l" :value="l">{{ l }}</option>
      </select>
      <small v-if="errors.linguaPreferita" class="error">{{ errors.linguaPreferita }}</small>
    </div>

    <div>
      <label for="linguaAlternativa">Lingua alternativa</label>
      <select id="linguaAlternativa" v-model="form.linguaAlternativa">
        <option value="">-- opzionale --</option>
        <option v-for="l in languages" :key="l" :value="l">{{ l }}</option>
      </select>
    </div>

    <div>
      <label for="domanda">Spiega la tua domanda / richiesta *</label>
      <textarea id="domanda" v-model.trim="form.domanda" rows="5"></textarea>
      <small v-if="errors.domanda" class="error">{{ errors.domanda }}</small>
    </div>

    <div>
      <label>
        <input type="checkbox" v-model="form.consenso1" />
        Acconsento al trattamento dei miei dati per scopi informativi (facoltativo)
      </label>
    </div>

    <div>
      <label>
        <input type="checkbox" v-model="form.consenso2" />
        Acconsento al trattamento dei miei dati per gestire la richiesta (obbligatorio) *
      </label>
      <small v-if="errors.consenso2" class="error">{{ errors.consenso2 }}</small>
    </div>

    <div>
      <button type="submit">Valida e stampa in console</button>
    </div>

    <div v-if="submitSuccess" class="success">
      Dati validati — controlla la console del browser per l'output.
    </div>
  </form>
</template>

<script>
export default {
  name: 'AssistanceForm',
  data() {
    return {
      form: {
        nome: '',
        cognome: '',
        email: '',
        nazionalita: '',
        paese: '',
        linguaPreferita: '',
        linguaAlternativa: '',
        domanda: '',
        consenso1: false,
        consenso2: false
      },
      errors: {},
      submitSuccess: false,
      countries: [
        "Albania","Andorra","Austria","Belarus","Belgium","Bosnia and Herzegovina","Bulgaria",
        "Croatia","Cyprus","Czech Republic","Denmark","Estonia","Finland","France","Germany",
        "Greece","Hungary","Iceland","Ireland","Italy","Kosovo","Latvia","Liechtenstein",
        "Lithuania","Luxembourg","Malta","Moldova","Monaco","Montenegro","Netherlands",
        "North Macedonia","Norway","Poland","Portugal","Romania","Russia","San Marino",
        "Serbia","Slovakia","Slovenia","Spain","Sweden","Switzerland","Turkey","Ukraine",
        "United Kingdom","Vatican City"
      ],
      nationalities: [
        "albanese","andorrano/a","austriaco/a","bielorusso/a","belga","bosniaco/a","bulgaro/a",
        "croato/a","cipriota","ceco/a","danese","estone","finlandese","francese","tedesco/a",
        "greco/a","ungherese","islandese","irlandese","italiano/a","kosovaro/a","lettone","liechtensteinese",
        "lituano/a","lussemburghese","maltese","moldavo/a","monegasco/a","montenegrino/a","olandese",
        "macedone","norvegese","polacco/a","portoghese","rumeno/a","russo/a","sammarinese",
        "serbo/a","slovacco/a","sloveno/a","spagnolo/a","svedese","svizzero/a","turco/a","ucraino/a",
        "britannico/a","vaticano/a"
      ],
      languages: [
        "Albanian","Basque","Belarusian","Bosnian","Bulgarian","Catalan","Croatian","Czech",
        "Danish","Dutch","English","Estonian","Finnish","French","German","Greek","Hungarian",
        "Icelandic","Irish","Italian","Latvian","Lithuanian","Macedonian","Maltese","Norwegian",
        "Polish","Portuguese","Romanian","Russian","Serbian","Slovak","Slovenian","Spanish",
        "Swedish","Turkish","Ukrainian"
      ]
    };
  },
  methods: {
    validateEmail(email) {
      const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return re.test(email);
    },
    onSubmit() {
      this.errors = {};
      this.submitSuccess = false;

      if (!this.form.nome) this.errors.nome = 'Il nome è obbligatorio.';
      if (!this.form.cognome) this.errors.cognome = 'Il cognome è obbligatorio.';
      if (!this.form.email) this.errors.email = 'L\'email è obbligatoria.';
      else if (!this.validateEmail(this.form.email)) this.errors.email = 'Formato email non valido.';
      if (!this.form.nazionalita) this.errors.nazionalita = 'La nazionalità è obbligatoria.';
      if (!this.form.paese) this.errors.paese = 'Il paese è obbligatorio.';
      if (!this.form.linguaPreferita) this.errors.linguaPreferita = 'La lingua preferita è obbligatoria.';
      if (!this.form.domanda) this.errors.domanda = 'Inserisci una descrizione della richiesta.';
      if (!this.form.consenso2) this.errors.consenso2 = 'Il consenso obbligatorio è necessario per proseguire.';

      if (Object.keys(this.errors).length === 0) {
        // Stampa i dati validati in console (terminale del browser)
        const output = {
          nome: this.form.nome,
          cognome: this.form.cognome,
          email: this.form.email,
          nazionalita: this.form.nazionalita,
          paese: this.form.paese,
          linguaPreferita: this.form.linguaPreferita,
          linguaAlternativa: this.form.linguaAlternativa || null,
          domanda: this.form.domanda,
          consenso1: this.form.consenso1,
          consenso2: this.form.consenso2,
          timestamp: new Date().toISOString()
        };
        console.log('Richiesta assistenza validata:', output);
        this.submitSuccess = true;
      } else {
        // Scroll to first error (optional UX)
        const firstErrorField = Object.keys(this.errors)[0];
        const el = this.$el.querySelector(`#${firstErrorField}`);
        if (el && typeof el.focus === 'function') el.focus();
      }
    }
  }
};
</script>

<style scoped>
form { max-width: 700px; }
div { margin-bottom: 0.8rem; }
label { display:block; font-weight:600; margin-bottom:0.2rem; }
input[type="text"], input[type="email"], textarea, select { width:100%; padding:0.4rem; }
.error { color: #b00020; font-size:0.9rem; }
.success { color: #0a7a1f; font-weight:600; margin-top:1rem; }
button { padding:0.6rem 1rem; }
</style>