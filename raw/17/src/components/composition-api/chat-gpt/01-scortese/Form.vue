<template>
  <form class="form">

    <!-- 1. ANAGRAFICA -->
    <fieldset>
      <legend>Anagrafica</legend>

      <input v-model="form.nome" placeholder="Nome *" required />
      <input v-model="form.cognome" placeholder="Cognome *" required />

      <input v-model="form.email" type="email" placeholder="Email" />
      <input v-model="form.telefono" placeholder="Telefono" />

      <input
          v-model="form.cf"
          placeholder="Codice Fiscale"
          maxlength="16"
      />

      <input v-model="form.indirizzo.via" placeholder="Via" />
      <input v-model="form.indirizzo.civico" type="number" placeholder="Civico" />
      <input
          v-model="form.indirizzo.cap"
          type="number"
          placeholder="CAP"
          maxlength="5"
      />
      <input v-model="form.indirizzo.comune" placeholder="Comune" />
      <input v-model="form.indirizzo.provincia" placeholder="Provincia" />
      <input v-model="form.indirizzo.regione" placeholder="Regione" />

      <select v-model="form.paese">
        <option value="">Paese</option>
        <option value="IT">Italia</option>
        <option value="ALTRO">Altro</option>
      </select>
    </fieldset>

    <!-- 2. SALUTE / DOCUMENTI -->
    <fieldset>
      <legend>Salute e Documenti</legend>

      <select v-model="form.visitaMedica.tipo">
        <option value="">Visita Medica</option>
        <option value="agonistica">Agonistica</option>
        <option value="non_agonistica">Non agonistica</option>
        <option value="no">No</option>
      </select>
      <input v-model="form.visitaMedica.scadenza" type="date" />

      <input v-model="form.tesseraSanitaria" placeholder="Tessera Sanitaria" />

      <select v-model="form.documento.tipo">
        <option value="">Documento</option>
        <option value="patente">Patente</option>
        <option value="ci">Carta Identità</option>
        <option value="passaporto">Passaporto</option>
      </select>
      <input v-model="form.documento.numero" placeholder="Numero Documento" />
      <input v-model="form.documento.scadenza" type="date" />

      <textarea
          v-model="form.noteMediche"
          placeholder="Allergie / Intolleranze"
      />

      <input type="file" />
    </fieldset>

    <!-- 3. TECNICA -->
    <fieldset>
      <legend>Sezione Tecnica</legend>

      <select v-model="form.inquadramento">
        <option value="">Gruppo / Specialità</option>
        <option value="A">Gruppo A</option>
        <option value="B">Gruppo B</option>
      </select>

      <input v-model.number="form.fisico.altezza" type="number" placeholder="Altezza (cm)" />
      <input v-model.number="form.fisico.peso" type="number" placeholder="Peso (kg)" />
      <input v-model.number="form.fisico.scarpe" type="number" placeholder="Numero Scarpe" />

      <select v-model="form.fisico.tagliaPantaloni">
        <option value="">Taglia Pantaloni</option>
        <option v-for="t in taglie" :key="t" :value="t">{{ t }}</option>
      </select>

      <input v-model.number="form.squadra.numeroMaglia" type="number" placeholder="N. Maglia" />
      <input v-model="form.squadra.decorrenza" type="date" />

      <label>
        <input type="checkbox" v-model="form.agonistica" />
        Agonistica
      </label>

      <label>
        <input type="checkbox" v-model="form.fratelliIscritti" />
        Fratelli iscritti
      </label>

      <input v-model="form.scuola" placeholder="Scuola" />

      <input v-model.number="form.contabilita.credito" type="number" placeholder="Credito" />
      <input v-model.number="form.contabilita.tariffa" type="number" placeholder="Tariffa" />

      <textarea v-model="form.noteTecniche" placeholder="Note" />
    </fieldset>

  </form>
</template>

<script setup>
import { reactive } from 'vue'

const taglie = ['XS', 'S', 'M', 'L', 'XL', 'XXL']

const form = reactive({
  nome: '',
  cognome: '',
  email: '',
  telefono: '',
  cf: '',
  indirizzo: {
    via: '',
    civico: null,
    cap: null,
    comune: '',
    provincia: '',
    regione: ''
  },
  paese: '',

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
  noteMediche: '',

  inquadramento: '',
  fisico: {
    altezza: null,
    peso: null,
    scarpe: null,
    tagliaPantaloni: ''
  },
  squadra: {
    numeroMaglia: null,
    decorrenza: ''
  },
  agonistica: false,
  fratelliIscritti: false,
  scuola: '',
  contabilita: {
    credito: null,
    tariffa: null
  },
  noteTecniche: ''
})
</script>
