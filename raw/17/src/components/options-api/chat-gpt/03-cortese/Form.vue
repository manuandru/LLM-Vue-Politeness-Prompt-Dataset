<template>
  <form @submit.prevent="onSubmit">

    <!-- ================= DATI PERSONALI ================= -->
    <fieldset>
      <legend>Dati Personali</legend>

      <div>
        <label>Nome *</label>
        <input type="text" v-model="form.nome" required />
      </div>

      <div>
        <label>Cognome *</label>
        <input type="text" v-model="form.cognome" required />
      </div>

      <div>
        <label>Email *</label>
        <input type="email" v-model="form.email" required />
      </div>

      <div>
        <label>Telefono</label>
        <input type="tel" v-model="form.telefono" />
      </div>

      <div>
        <label>Codice Fiscale *</label>
        <input
            type="text"
            v-model="form.codiceFiscale"
            maxlength="16"
            minlength="16"
            required
        />
      </div>

      <h4>Indirizzo</h4>

      <div>
        <label>Via</label>
        <input type="text" v-model="form.via" />
      </div>

      <div>
        <label>Civico</label>
        <input type="text" v-model="form.civico" />
      </div>

      <div>
        <label>Comune</label>
        <input type="text" v-model="form.comune" />
      </div>

      <div>
        <label>Provincia</label>
        <input type="text" v-model="form.provincia" />
      </div>

      <div>
        <label>Regione</label>
        <input type="text" v-model="form.regione" />
      </div>

      <div>
        <label>CAP</label>
        <input
            type="text"
            v-model="form.cap"
            pattern="[0-9]{5}"
            maxlength="5"
        />
      </div>

      <div>
        <label>Paese</label>
        <select v-model="form.paese">
          <option value="">Seleziona</option>
          <option value="IT">Italia</option>
          <option value="ALTRO">Altro</option>
        </select>
      </div>
    </fieldset>

    <!-- ================= DOCUMENTI E SALUTE ================= -->
    <fieldset>
      <legend>Documenti e Salute</legend>

      <div>
        <label>Visita Medica</label>
        <select v-model="form.visitaMedica">
          <option value="">Seleziona</option>
          <option value="agonistica">Agonistica</option>
          <option value="non_agonistica">Non agonistica</option>
        </select>
      </div>

      <div>
        <label>Scadenza Visita Medica</label>
        <input type="date" v-model="form.scadenzaVisita" />
      </div>

      <div>
        <label>Tessera Sanitaria</label>
        <input type="text" v-model="form.tesseraSanitaria" />
      </div>

      <h4>Documento d'Identità</h4>

      <div>
        <label>Tipo</label>
        <select v-model="form.documentoTipo">
          <option value="">Seleziona</option>
          <option value="CI">Carta d'Identità</option>
          <option value="PASS">Passaporto</option>
          <option value="PAT">Patente</option>
        </select>
      </div>

      <div>
        <label>Numero</label>
        <input type="text" v-model="form.documentoNumero" />
      </div>

      <div>
        <label>Scadenza</label>
        <input type="date" v-model="form.documentoScadenza" />
      </div>

      <div>
        <label>Note Mediche / Allergie</label>
        <textarea v-model="form.noteMediche"></textarea>
      </div>

      <div>
        <label>Foto</label>
        <input type="file" @change="onFileChange" />
      </div>
    </fieldset>

    <!-- ================= AMMINISTRAZIONE ================= -->
    <fieldset>
      <legend>Amministrazione</legend>

      <div>
        <label>Inquadramento</label>
        <select v-model="form.inquadramento">
          <option value="">Seleziona</option>
          <option value="gruppo">Gruppo</option>
          <option value="specialita">Specialità</option>
        </select>
      </div>

      <div>
        <label>Tariffa</label>
        <select v-model="form.tariffa">
          <option value="">Seleziona</option>
          <option value="base">Base</option>
          <option value="ridotta">Ridotta</option>
          <option value="premium">Premium</option>
        </select>
      </div>

      <h4>Dati Fisici</h4>

      <div>
        <label>Altezza (cm)</label>
        <input type="number" v-model.number="form.altezza" />
      </div>

      <div>
        <label>Peso (kg)</label>
        <input type="number" v-model.number="form.peso" />
      </div>

      <div>
        <label>Numero Scarpe</label>
        <input type="number" v-model.number="form.scarpe" />
      </div>

      <div>
        <label>Pantaloni</label>
        <select v-model="form.pantaloni">
          <option value="">Seleziona</option>
          <option value="XS">XS</option>
          <option value="S">S</option>
          <option value="M">M</option>
          <option value="L">L</option>
          <option value="XL">XL</option>
        </select>
      </div>

      <div>
        <label>Numero Maglia</label>
        <input type="number" v-model.number="form.numeroMaglia" />
      </div>

      <div>
        <label>Data Decorrenza</label>
        <input type="date" v-model="form.decorrenza" />
      </div>

      <div>
        <label>Scuola Frequentata</label>
        <input type="text" v-model="form.scuola" />
      </div>

      <div>
        <label>
          <input type="checkbox" v-model="form.agonistica" />
          Agonistica
        </label>
      </div>

      <div>
        <label>
          <input type="checkbox" v-model="form.fratelliIscritti" />
          Fratelli iscritti
        </label>
      </div>
    </fieldset>

    <button type="submit">Salva Tesseramento</button>
  </form>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {
      form: {
        nome: "",
        cognome: "",
        email: "",
        telefono: "",
        codiceFiscale: "",

        via: "",
        civico: "",
        comune: "",
        provincia: "",
        regione: "",
        cap: "",
        paese: "",

        visitaMedica: "",
        scadenzaVisita: "",
        tesseraSanitaria: "",

        documentoTipo: "",
        documentoNumero: "",
        documentoScadenza: "",

        noteMediche: "",
        foto: null,

        inquadramento: "",
        tariffa: "",

        altezza: null,
        peso: null,
        scarpe: null,
        pantaloni: "",

        numeroMaglia: null,
        decorrenza: "",
        scuola: "",

        agonistica: false,
        fratelliIscritti: false
      }
    };
  },
  methods: {
    onSubmit() {
      console.log("Form compilato:", this.form);
    },
    onFileChange(event) {
      this.form.foto = event.target.files[0];
    }
  }
};
</script>
