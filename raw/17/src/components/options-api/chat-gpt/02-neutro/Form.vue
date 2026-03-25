<template>
  <form class="sport-form">

    <!-- ===================== -->
    <!-- 1. ANAGRAFICA         -->
    <!-- ===================== -->
    <fieldset>
      <legend>Anagrafica</legend>

      <input v-model="form.nome" type="text" placeholder="Nome" required />
      <input v-model="form.cognome" type="text" placeholder="Cognome" required />

      <input v-model="form.email" type="email" placeholder="Email" />
      <input v-model="form.telefono" type="tel" placeholder="Telefono" />

      <input
          v-model="form.codiceFiscale"
          type="text"
          placeholder="Codice Fiscale"
          maxlength="16"
          pattern="[A-Za-z0-9]{16}"
      />

      <input v-model="form.indirizzo" type="text" placeholder="Indirizzo" />
      <input v-model="form.civico" type="number" placeholder="Civico" />

      <input
          v-model="form.cap"
          type="number"
          placeholder="CAP"
          max="99999"
      />

      <input v-model="form.comune" type="text" placeholder="Comune" />
      <input v-model="form.provincia" type="text" placeholder="Provincia" />
      <input v-model="form.regione" type="text" placeholder="Regione" />

      <select v-model="form.paese">
        <option disabled value="">Paese</option>
        <option>Italia</option>
        <option>Estero</option>
      </select>
    </fieldset>

    <!-- ===================== -->
    <!-- 2. DOCUMENTAZIONE     -->
    <!-- ===================== -->
    <fieldset>
      <legend>Documentazione</legend>

      <select v-model="form.visitaMedica">
        <option disabled value="">Visita Medica</option>
        <option>Agonistica</option>
        <option>Non agonistica</option>
        <option>Non richiesta</option>
      </select>

      <input
          v-model="form.scadenzaVisitaMedica"
          type="date"
          placeholder="Scadenza Visita Medica"
      />

      <input
          v-model="form.tesseraSanitaria"
          type="text"
          placeholder="Tessera Sanitaria"
      />

      <select v-model="form.tipoDocumento">
        <option disabled value="">Documento ID</option>
        <option>Patente</option>
        <option>CI</option>
        <option>Passaporto</option>
      </select>

      <input
          v-model="form.numeroDocumento"
          type="text"
          placeholder="Numero Documento"
      />

      <input
          v-model="form.scadenzaDocumento"
          type="date"
          placeholder="Scadenza Documento"
      />

      <textarea
          v-model="form.noteMediche"
          placeholder="Allergie / Intolleranze"
      ></textarea>

      <input
          type="file"
          @change="form.foto = $event.target.files[0]"
      />
    </fieldset>

    <!-- ===================== -->
    <!-- 3. DATI TECNICI       -->
    <!-- ===================== -->
    <fieldset>
      <legend>Dati Tecnici</legend>

      <select v-model="form.gruppo">
        <option disabled value="">Gruppo</option>
        <option>Base</option>
        <option>Avanzato</option>
        <option>Agonisti</option>
      </select>

      <select v-model="form.specialita">
        <option disabled value="">Specialità</option>
        <option>Calcio</option>
        <option>Basket</option>
        <option>Atletica</option>
      </select>

      <input v-model="form.altezza" type="number" placeholder="Altezza (cm)" />
      <input v-model="form.peso" type="number" placeholder="Peso (kg)" />
      <input v-model="form.numeroScarpa" type="number" placeholder="N. Scarpa" />

      <select v-model="form.tagliaPantaloni">
        <option disabled value="">Taglia Pantaloni</option>
        <option>XS</option>
        <option>S</option>
        <option>M</option>
        <option>L</option>
        <option>XL</option>
        <option>XXL</option>
      </select>

      <input v-model="form.numeroMaglia" type="number" placeholder="N. Maglia" />
      <input v-model="form.decorrenza" type="date" />

      <label>
        <input type="checkbox" v-model="form.agonistica" />
        Agonistica
      </label>

      <label>
        <input type="checkbox" v-model="form.fratelliIscritti" />
        Fratelli iscritti
      </label>

      <input v-model="form.scuola" type="text" placeholder="Scuola" />

      <input v-model="form.credito" type="number" placeholder="Credito" />

      <select v-model="form.tariffa">
        <option disabled value="">Tariffa</option>
        <option>Mensile</option>
        <option>Trimestrale</option>
        <option>Annuale</option>
      </select>

      <textarea v-model="form.note" placeholder="Note"></textarea>
    </fieldset>

  </form>
</template>

<script>
export default {
  name: "Form",
  data() {
    return {
      form: {
        // Anagrafica
        nome: "",
        cognome: "",
        email: "",
        telefono: "",
        codiceFiscale: "",
        indirizzo: "",
        civico: null,
        cap: null,
        comune: "",
        provincia: "",
        regione: "",
        paese: "",

        // Documentazione
        visitaMedica: "",
        scadenzaVisitaMedica: "",
        tesseraSanitaria: "",
        tipoDocumento: "",
        numeroDocumento: "",
        scadenzaDocumento: "",
        noteMediche: "",
        foto: null,

        // Dati tecnici
        gruppo: "",
        specialita: "",
        altezza: null,
        peso: null,
        numeroScarpa: null,
        tagliaPantaloni: "",
        numeroMaglia: null,
        decorrenza: "",
        agonistica: false,
        fratelliIscritti: false,
        scuola: "",
        credito: null,
        tariffa: "",
        note: ""
      }
    };
  }
};
</script>

<style scoped>
.sport-form {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

fieldset {
  border: 1px solid #ccc;
  padding: 1rem;
}

input,
select,
textarea {
  display: block;
  width: 100%;
  margin-bottom: 0.75rem;
}
</style>
