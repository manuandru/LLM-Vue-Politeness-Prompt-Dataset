<template>
  <form class="form">
    <!-- SEZIONE 1: CONTATTI -->
    <section>
      <h2>Contatti</h2>
      <div class="grid">
        <input v-model="form.nome" placeholder="Nome *" required />
        <input v-model="form.cognome" placeholder="Cognome *" required />
        <input v-model="form.indirizzo" placeholder="Indirizzo" />
        <input v-model="form.civico" type="number" placeholder="Civico" />
        <input v-model="form.comune" placeholder="Comune" />
        <input v-model="form.provincia" placeholder="Provincia" />
        <input v-model="form.regione" placeholder="Regione" />
        <input v-model="form.cap" type="number" placeholder="CAP" maxlength="5" />
        <input v-model="form.email" type="email" placeholder="Email" />
        <input v-model="form.telefono" placeholder="Telefono" />
        <input v-model="form.codiceFiscale" maxlength="16" placeholder="Codice Fiscale" />
        <select v-model="form.paese">
          <option value="">Paese</option>
          <option value="IT">Italia</option>
          <option value="ALTRO">Altro</option>
        </select>
      </div>
    </section>

    <!-- SEZIONE 2: DOCUMENTI -->
    <section>
      <h2>Documenti</h2>
      <div class="grid">
        <select v-model="form.tipoVisita">
          <option value="">Tipo Visita</option>
          <option value="agonistica">Agonistica</option>
          <option value="non">Non Agonistica</option>
          <option value="no">Nessuna</option>
        </select>

        <select v-model="form.tipoDocumento">
          <option value="">Tipo Documento</option>
          <option value="patente">Patente</option>
          <option value="ci">Carta Identità</option>
          <option value="passaporto">Passaporto</option>
        </select>

        <input v-model="form.scadenzaVisita" type="date" />
        <input v-model="form.scadenzaDocumento" type="date" />
        <input v-model="form.tesseraSanitaria" placeholder="N. Tessera Sanitaria" />
        <input v-model="form.numeroDocumento" placeholder="Numero Documento" />
        <textarea v-model="form.noteMediche" placeholder="Allergie / Intolleranze" />
        <input type="file" @change="onFileChange" />
      </div>
    </section>

    <!-- SEZIONE 3: DATI TECNICI -->
    <section>
      <h2>Dati Tecnici</h2>
      <div class="grid">
        <select v-model="form.gruppo"><option value="">Gruppo</option></select>
        <select v-model="form.specialita"><option value="">Specialità</option></select>
        <select v-model="form.tagliaPantaloni">
          <option value="">Taglia Pantaloni</option>
          <option v-for="t in taglie" :key="t" :value="t">{{ t }}</option>
        </select>
        <select v-model="form.tariffa"><option value="">Tariffa</option></select>

        <input v-model="form.altezza" type="number" placeholder="Altezza" />
        <input v-model="form.peso" type="number" placeholder="Peso" />
        <input v-model="form.numeroScarpa" type="number" placeholder="N. Scarpa" />
        <input v-model="form.numeroMaglia" type="number" placeholder="N. Maglia" />
        <input v-model="form.credito" type="number" placeholder="Credito" />

        <input v-model="form.decorrenza" type="date" />

        <label><input type="checkbox" v-model="form.agonistica" /> Agonistica</label>
        <label><input type="checkbox" v-model="form.fratelli" /> Fratelli iscritti</label>

        <input v-model="form.scuola" placeholder="Scuola" />
        <textarea v-model="form.noteGeneriche" placeholder="Note generiche" />
      </div>
    </section>
  </form>
</template>

<script setup>
import { reactive } from 'vue'

const taglie = ['XS', 'S', 'M', 'L', 'XL', 'XXL']

const form = reactive({
  nome: '',
  cognome: '',
  indirizzo: '',
  civico: null,
  comune: '',
  provincia: '',
  regione: '',
  cap: '',
  email: '',
  telefono: '',
  codiceFiscale: '',
  paese: '',

  tipoVisita: '',
  tipoDocumento: '',
  scadenzaVisita: '',
  scadenzaDocumento: '',
  tesseraSanitaria: '',
  numeroDocumento: '',
  noteMediche: '',
  fotoProfilo: null,

  gruppo: '',
  specialita: '',
  tagliaPantaloni: '',
  tariffa: '',
  altezza: null,
  peso: null,
  numeroScarpa: null,
  numeroMaglia: null,
  credito: 0,
  decorrenza: '',
  agonistica: false,
  fratelli: false,
  scuola: '',
  noteGeneriche: ''
})

function onFileChange(e) {
  form.fotoProfilo = e.target.files[0]
}
</script>

<style scoped>
.form {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

section {
  border: 1px solid #ccc;
  padding: 1rem;
  border-radius: 6px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 0.75rem;
}

input, select, textarea {
  padding: 0.5rem;
}

textarea {
  min-height: 80px;
}
</style>