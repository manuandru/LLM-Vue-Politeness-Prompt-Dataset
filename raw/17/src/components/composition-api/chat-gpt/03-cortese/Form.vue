<template>
  <form class="user-form">
    <!-- ================= ANAGRAFICA ================= -->
    <fieldset>
      <legend>Anagrafica</legend>

      <div class="grid">
        <div>
          <label>Nome</label>
          <input type="text" v-model="form.nome" />
        </div>

        <div>
          <label>Cognome</label>
          <input type="text" v-model="form.cognome" />
        </div>

        <div>
          <label>Email</label>
          <input type="email" v-model="form.email" />
        </div>

        <div>
          <label>Telefono</label>
          <input type="tel" v-model="form.telefono" />
        </div>

        <div>
          <label>Codice Fiscale</label>
          <input type="text" v-model="form.codiceFiscale" />
        </div>
      </div>

      <h4>Indirizzo</h4>

      <div class="grid">
        <div>
          <label>Via</label>
          <input type="text" v-model="form.indirizzo.via" />
        </div>

        <div>
          <label>Civico</label>
          <input type="text" v-model="form.indirizzo.civico" />
        </div>

        <div>
          <label>Comune</label>
          <input type="text" v-model="form.indirizzo.comune" />
        </div>

        <div>
          <label>Provincia</label>
          <input type="text" v-model="form.indirizzo.provincia" />
        </div>

        <div>
          <label>Regione</label>
          <input type="text" v-model="form.indirizzo.regione" />
        </div>

        <div>
          <label>CAP</label>
          <input type="text" v-model="form.indirizzo.cap" />
        </div>

        <div>
          <label>Paese</label>
          <input type="text" v-model="form.indirizzo.paese" />
        </div>
      </div>
    </fieldset>

    <!-- ================= DOCUMENTALE ================= -->
    <fieldset>
      <legend>Documentale</legend>

      <div class="grid">
        <div>
          <label>Visita Medica - Tipo</label>
          <input type="text" v-model="form.visitaMedica.tipo" />
        </div>

        <div>
          <label>Visita Medica - Scadenza</label>
          <input type="date" v-model="form.visitaMedica.scadenza" />
        </div>

        <div>
          <label>Tessera Sanitaria</label>
          <input type="text" v-model="form.tesseraSanitaria" />
        </div>
      </div>

      <h4>Documento di Riconoscimento</h4>

      <div class="grid">
        <div>
          <label>Tipo</label>
          <input type="text" v-model="form.documento.tipo" />
        </div>

        <div>
          <label>Numero</label>
          <input type="text" v-model="form.documento.numero" />
        </div>

        <div>
          <label>Scadenza</label>
          <input type="date" v-model="form.documento.scadenza" />
        </div>
      </div>

      <div>
        <label>Note allergie</label>
        <textarea v-model="form.allergie"></textarea>
      </div>

      <div>
        <label>Foto</label>
        <input type="file" />
      </div>
    </fieldset>

    <!-- ================= TECNICA ================= -->
    <fieldset>
      <legend>Tecnica</legend>

      <div class="grid">
        <div>
          <label>Gruppo</label>
          <input type="text" v-model="form.gruppo" />
        </div>

        <div>
          <label>Specialità</label>
          <input type="text" v-model="form.specialita" />
        </div>
      </div>

      <h4>Misure fisiche</h4>

      <div class="grid">
        <div>
          <label>Altezza (cm)</label>
          <input type="number" v-model="form.misure.altezza" />
        </div>

        <div>
          <label>Peso (kg)</label>
          <input type="number" v-model="form.misure.peso" />
        </div>

        <div>
          <label>Numero Scarpe</label>
          <input type="number" v-model="form.misure.scarpe" />
        </div>

        <div>
          <label>Taglia Pantaloni</label>
          <input type="text" v-model="form.misure.pantaloni" />
        </div>
      </div>

      <h4>Squadra</h4>

      <div class="grid">
        <div>
          <label>N. Maglia</label>
          <input type="number" v-model="form.squadra.numeroMaglia" />
        </div>

        <div>
          <label>Decorrenza</label>
          <input type="date" v-model="form.squadra.decorrenza" />
        </div>
      </div>

      <h4>Contabilità</h4>

      <div class="grid">
        <div>
          <label>Credito</label>
          <input type="number" v-model="form.contabilita.credito" />
        </div>

        <div>
          <label>Tariffa</label>
          <input type="number" v-model="form.contabilita.tariffa" />
        </div>
      </div>

      <div class="checkboxes">
        <label>
          <input type="checkbox" v-model="form.agonistica" />
          Agonistica
        </label>

        <label>
          <input type="checkbox" v-model="form.fratelliIscritti" />
          Fratelli iscritti
        </label>
      </div>

      <div>
        <label>Note finali</label>
        <textarea v-model="form.noteFinali"></textarea>
      </div>
    </fieldset>
  </form>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  nome: '',
  cognome: '',
  email: '',
  telefono: '',
  codiceFiscale: '',
  indirizzo: {
    via: '',
    civico: '',
    comune: '',
    provincia: '',
    regione: '',
    cap: '',
    paese: ''
  },
  visitaMedica: {
    tipo: '',
    scadenza: ''
  },
  tesseraSanitaria: '',
  documento: {
    tipo: '',
    numero: '',
    scadenza: ''
  },
  allergie: '',
  gruppo: '',
  specialita: '',
  misure: {
    altezza: '',
    peso: '',
    scarpe: '',
    pantaloni: ''
  },
  squadra: {
    numeroMaglia: '',
    decorrenza: ''
  },
  contabilita: {
    credito: '',
    tariffa: ''
  },
  agonistica: false,
  fratelliIscritti: false,
  noteFinali: ''
})
</script>

<style scoped>
.user-form {
  max-width: 900px;
  margin: auto;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

fieldset {
  border: 1px solid #ccc;
  padding: 1.5rem;
  border-radius: 6px;
}

legend {
  font-weight: bold;
  padding: 0 0.5rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}

label {
  font-size: 0.9rem;
  margin-bottom: 0.25rem;
  display: block;
}

input,
textarea {
  width: 100%;
  padding: 0.5rem;
  border-radius: 4px;
  border: 1px solid #ccc;
}

textarea {
  min-height: 80px;
  resize: vertical;
}

.checkboxes {
  display: flex;
  gap: 2rem;
  margin: 1rem 0;
}
</style>
