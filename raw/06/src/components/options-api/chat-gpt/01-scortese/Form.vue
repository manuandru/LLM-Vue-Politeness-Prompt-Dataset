<template>
  <form @submit.prevent="handleSubmit" novalidate>
    <fieldset>
      <legend>Richiesta Assistenza Europea</legend>

      <div class="field">
        <label for="nome">Nome *</label>
        <input id="nome" v-model.trim="form.nome" type="text" :class="{'error': errors.nome}" />
        <small v-if="errors.nome">{{ errors.nome }}</small>
      </div>

      <div class="field">
        <label for="cognome">Cognome *</label>
        <input id="cognome" v-model.trim="form.cognome" type="text" :class="{'error': errors.cognome}" />
        <small v-if="errors.cognome">{{ errors.cognome }}</small>
      </div>

      <div class="field">
        <label for="email">Email *</label>
        <input id="email" v-model.trim="form.email" type="email" :class="{'error': errors.email}" />
        <small v-if="errors.email">{{ errors.email }}</small>
      </div>

      <div class="field">
        <label for="nazionalita">Nazionalità *</label>
        <select id="nazionalita" v-model="form.nazionalita" :class="{'error': errors.nazionalita}">
          <option value="">-- Seleziona --</option>
          <option v-for="n in nationalities" :key="n" :value="n">{{ n }}</option>
        </select>
        <small v-if="errors.nazionalita">{{ errors.nazionalita }}</small>
      </div>

      <div class="field">
        <label for="paese">Paese di residenza *</label>
        <select id="paese" v-model="form.paese" :class="{'error': errors.paese}">
          <option value="">-- Seleziona --</option>
          <option v-for="c in countries" :key="c" :value="c">{{ c }}</option>
        </select>
        <small v-if="errors.paese">{{ errors.paese }}</small>
      </div>

      <div class="field">
        <label for="linguaPreferita">Lingua preferita *</label>
        <select id="linguaPreferita" v-model="form.linguaPreferita" :class="{'error': errors.linguaPreferita}">
          <option value="">-- Seleziona --</option>
          <option v-for="l in languages" :key="l" :value="l">{{ l }}</option>
        </select>
        <small v-if="errors.linguaPreferita">{{ errors.linguaPreferita }}</small>
      </div>

      <div class="field">
        <label for="linguaAlternativa">Lingua alternativa *</label>
        <select id="linguaAlternativa" v-model="form.linguaAlternativa" :class="{'error': errors.linguaAlternativa}">
          <option value="">-- Seleziona --</option>
          <option v-for="l in languages" :key="l" :value="l">{{ l }}</option>
        </select>
        <small v-if="errors.linguaAlternativa">{{ errors.linguaAlternativa }}</small>
      </div>

      <div class="field">
        <label for="descrizione">Descrizione richiesta *</label>
        <textarea id="descrizione" v-model.trim="form.descrizione" rows="5" :class="{'error': errors.descrizione}" placeholder="Spiega la tua domanda"></textarea>
        <small v-if="errors.descrizione">{{ errors.descrizione }}</small>
      </div>

      <div class="field checkbox">
        <input id="consenso1" type="checkbox" v-model="form.consensoFacoltativo" />
        <label for="consenso1">Consenso facoltativo al trattamento per finalità informative (opzionale)</label>
      </div>

      <div class="field checkbox">
        <input id="consenso2" type="checkbox" v-model="form.consensoObbligatorio" :class="{'error': errors.consensoObbligatorio}" />
        <label for="consenso2">Consenso obbligatorio al trattamento dei dati personali *</label>
        <small v-if="errors.consensoObbligatorio">{{ errors.consensoObbligatorio }}</small>
      </div>

      <button type="submit">Invia richiesta (simulazione)</button>

      <div v-if="success" class="success">
        Dati validati. Vedi console.
      </div>
    </fieldset>
  </form>
</template>

<script>
export default {
  name: 'SupportRequestForm',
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
        descrizione: '',
        consensoFacoltativo: false,
        consensoObbligatorio: false
      },
      errors: {},
      success: false,
      nationalities: [
        'Albanese','Andorrano','Austriaco','Bielorusso','Belga','Bosniaco','Bulgaro','Croato','Cipriota',
        'Ceco','Danese','Olandese','Estone','Finlandese','Francese','Tedesco','Greco','Ungherese','Islandese',
        'Irlandese','Italiano','Lettone','Liechtensteinese','Lituano','Lussemburghese','Maltese','Moldavo',
        'Monégasque','Montenegrino','Nord Macedone','Norvegese','Polacco','Portoghese','Rumeno','Russo',
        'Sammarinese','Serbo','Slovacco','Sloveno','Spagnolo','Svedese','Svizzero','Turco','Ucraino','Britannico','Vaticano'
      ],
      countries: [
        'Albania','Andorra','Austria','Belgio','Bosnia ed Erzegovina','Bulgaria','Croazia','Cipro','Cechia',
        'Danimarca','Estonia','Finlandia','Francia','Germania','Grecia','Irlanda','Islanda','Italia','Lettonia','Liechtenstein',
        'Lituania','Lussemburgo','Malta','Moldova','Monaco','Montenegro','Norvegia','Paesi Bassi','Polonia',
        'Portogallo','Regno Unito','Romania','San Marino','Serbia','Slovacchia','Slovenia','Spagna','Svezia',
        'Svizzera','Turchia','Ucraina','Ungheria','Vaticano'
      ],
      languages: [
        'Albanese','Basco','Catalano','Croato','Ceco','Danese','Olandese','Estone','Finlandese','Francese',
        'Tedesco','Greco','Ungherese','Islandese','Irlandese','Italiano','Lettone','Lituano','Maltese',
        'Norvegese','Polacco','Portoghese','Rumeno','Russo','Serbo','Slovacco','Sloveno','Spagnolo',
        'Svedese','Turco','Ucraino','Inglese','Gallese'
      ]
    };
  },
  methods: {
    resetErrors() {
      this.errors = {};
      this.success = false;
    },
    validate() {
      this.resetErrors();
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

      if (!this.form.nome) this.errors.nome = 'Nome richiesto.';
      if (!this.form.cognome) this.errors.cognome = 'Cognome richiesto.';
      if (!this.form.email) this.errors.email = 'Email richiesta.';
      else if (!emailRegex.test(this.form.email)) this.errors.email = 'Formato email non valido.';
      if (!this.form.nazionalita) this.errors.nazionalita = 'Nazionalità richiesta.';
      else if (!this.nationalities.includes(this.form.nazionalita)) this.errors.nazionalita = 'Nazionalità non valida.';
      if (!this.form.paese) this.errors.paese = 'Paese richiesto.';
      else if (!this.countries.includes(this.form.paese)) this.errors.paese = 'Paese non valido.';
      if (!this.form.linguaPreferita) this.errors.linguaPreferita = 'Lingua preferita richiesta.';
      else if (!this.languages.includes(this.form.linguaPreferita)) this.errors.linguaPreferita = 'Lingua preferita non valida.';
      if (!this.form.linguaAlternativa) this.errors.linguaAlternativa = 'Lingua alternativa richiesta.';
      else if (!this.languages.includes(this.form.linguaAlternativa)) this.errors.linguaAlternativa = 'Lingua alternativa non valida.';
      if (this.form.linguaPreferita && this.form.linguaAlternativa && this.form.linguaPreferita === this.form.linguaAlternativa) {
        this.errors.linguaAlternativa = 'Deve essere diversa dalla preferita.';
      }
      if (!this.form.descrizione) this.errors.descrizione = 'Descrizione richiesta.';
      if (!this.form.consensoObbligatorio) this.errors.consensoObbligatorio = 'Consenso obbligatorio necessario.';

      return Object.keys(this.errors).length === 0;
    },
    handleSubmit() {
      if (this.validate()) {
        this.success = true;
        // Simulazione invio: stampa su console
        console.log('Dati richiesta assistenza:', {
          ...this.form
        });
      } else {
        this.success = false;
        console.warn('Errori validazione:', this.errors);
      }
    }
  }
};
</script>

<style scoped>
form {
  max-width: 600px;
  padding: 1rem;
  border: 1px solid #ccc;
  background: #fafafa;
  border-radius: 6px;
  font-family: system-ui, Arial, sans-serif;
}
fieldset {
  border: none;
  padding: 0;
  margin: 0;
}
legend {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: .75rem;
}
.field {
  display: flex;
  flex-direction: column;
  margin-bottom: .9rem;
}
.field.checkbox {
  flex-direction: row;
  align-items: center;
  gap: .5rem;
}
label {
  font-weight: 500;
  margin-bottom: .25rem;
}
input[type="text"],
input[type="email"],
select,
textarea {
  padding: .5rem;
  border: 1px solid #bbb;
  border-radius: 4px;
  font-size: .95rem;
}
input.error,
select.error,
textarea.error {
  border-color: #d93025;
  background: #fff6f5;
}
small {
  color: #d93025;
  font-size: .75rem;
  margin-top: .2rem;
}
button {
  padding: .6rem 1.2rem;
  background: #0b5ed7;
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: .95rem;
  cursor: pointer;
}
button:hover {
  background: #0a53c1;
}
.success {
  margin-top: .9rem;
  color: #0a7c35;
  font-weight: 500;
}
</style>