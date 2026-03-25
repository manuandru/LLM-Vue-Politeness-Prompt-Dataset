<template>
  <form>
    <!-- ================= ANAGRAFICA ================= -->
    <fieldset>
      <legend>Anagrafica</legend>

      <input type="text" placeholder="Nome" v-model="form.nome" required />
      <input type="text" placeholder="Cognome" v-model="form.cognome" required />

      <input type="email" placeholder="Email" v-model="form.email" />

      <input type="tel" placeholder="Telefono" v-model="form.telefono" />

      <input
          type="text"
          placeholder="Codice Fiscale"
          v-model="form.codiceFiscale"
          maxlength="16"
      />

      <input type="text" placeholder="Via" v-model="form.indirizzo.via" />
      <input type="text" placeholder="Civico" v-model="form.indirizzo.civico" />
      <input type="text" placeholder="Comune" v-model="form.indirizzo.comune" />
      <input type="text" placeholder="Provincia" v-model="form.indirizzo.provincia" />
      <input type="text" placeholder="Regione" v-model="form.indirizzo.regione" />

      <input
          type="text"
          placeholder="CAP"
          v-model="form.indirizzo.cap"
          maxlength="5"
          pattern="[0-9]{5}"
      />

      <select v-model="form.indirizzo.paese">
        <option disabled value="">Paese</option>
        <option>Italia</option>
        <option>Altro</option>
      </select>
    </fieldset>

    <!-- ================= DOCUMENTI ================= -->
    <fieldset>
      <legend>Documenti</legend>

      <select v-model="form.visitaMedica.tipo">
        <option disabled value="">Visita Medica</option>
        <option>Agonistica</option>
        <option>Non agonistica</option>
        <option>No</option>
      </select>

      <input type="date" v-model="form.visitaMedica.scadenza" />

      <input
          type="text"
          placeholder="ID Tessera Sanitaria"
          v-model="form.tesseraSanitaria"
      />

      <select v-model="form.documento.tipo">
        <option disabled value="">Documento Identità</option>
        <option>Patente</option>
        <option>CI</option>
        <option>Passaporto</option>
      </select>

      <input
          type="text"
          placeholder="Numero Documento"
          v-model="form.documento.numero"
      />

      <input
          type="date"
          v-model="form.documento.scadenza"
      />

      <textarea
          placeholder="Note mediche (Allergie / Intolleranze)"
          v-model="form.noteMediche"
      ></textarea>

      <input type="file" @change="onFotoChange" />
    </fieldset>

    <!-- ================= TECNICA ================= -->
    <fieldset>
      <legend>Tecnica</legend>

      <select v-model="form.tecnica.gruppo">
        <option disabled value="">Gruppo</option>
        <option>Base</option>
        <option>Avanzato</option>
      </select>

      <select v-model="form.tecnica.specialita">
        <option disabled value="">Specialità</option>
        <option>Portiere</option>
        <option>Difensore</option>
        <option>Centrocampista</option>
        <option>Attaccante</option>
      </select>

      <input type="number" placeholder="Altezza (cm)" v-model.number="form.fisico.altezza" />
      <input type="number" placeholder="Peso (kg)" v-model.number="form.fisico.peso" />
      <input type="number" placeholder="Scarpa" v-model.number="form.fisico.scarpa" />

      <select v-model="form.fisico.pantaloni">
        <option disabled value="">Pantaloni</option>
        <option>XS</option>
        <option>S</option>
        <option>M</option>
        <option>L</option>
        <option>XL</option>
        <option>XXL</option>
      </select>

      <input
          type="number"
          placeholder="Numero Maglia"
          v-model.number="form.squadra.numeroMaglia"
      />

      <input
          type="date"
          v-model="form.squadra.decorrenza"
      />

      <label>
        <input type="checkbox" v-model="form.agonistica" />
        Agonistica
      </label>

      <label>
        <input type="checkbox" v-model="form.fratelliIscritti" />
        Fratelli iscritti
      </label>

      <input
          type="text"
          placeholder="Scuola frequentata"
          v-model="form.scuola"
      />

      <input
          type="number"
          placeholder="Credito"
          v-model.number="form.contabilita.credito"
      />

      <select v-model="form.contabilita.tariffa">
        <option disabled value="">Tariffa</option>
        <option>Mensile</option>
        <option>Trimestrale</option>
        <option>Annuale</option>
      </select>

      <textarea
          placeholder="Note aggiuntive"
          v-model="form.noteAggiuntive"
      ></textarea>
    </fieldset>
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

        indirizzo: {
          via: "",
          civico: "",
          comune: "",
          provincia: "",
          regione: "",
          cap: "",
          paese: ""
        },

        visitaMedica: {
          tipo: "",
          scadenza: ""
        },

        tesseraSanitaria: "",

        documento: {
          tipo: "",
          numero: "",
          scadenza: ""
        },

        noteMediche: "",
        fotoProfilo: null,

        tecnica: {
          gruppo: "",
          specialita: ""
        },

        fisico: {
          altezza: null,
          peso: null,
          scarpa: null,
          pantaloni: ""
        },

        squadra: {
          numeroMaglia: null,
          decorrenza: ""
        },

        agonistica: false,
        fratelliIscritti: false,

        scuola: "",

        contabilita: {
          credito: 0,
          tariffa: ""
        },

        noteAggiuntive: ""
      }
    };
  },
  methods: {
    onFotoChange(event) {
      this.form.fotoProfilo = event.target.files[0] || null;
    }
  }
};
</script>
