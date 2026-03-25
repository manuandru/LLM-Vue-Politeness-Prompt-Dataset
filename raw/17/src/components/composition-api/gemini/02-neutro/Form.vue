<script setup>
import { reactive, computed } from 'vue';

// Struttura reattiva dei dati
const formData = reactive({
  contatti: {
    nome: '',
    cognome: '',
    indirizzo: '',
    comune: '',
    provincia: '',
    regione: '',
    civico: null,
    cap: '',
    email: '',
    telefono: '',
    codiceFiscale: '',
    paese: 'Italia'
  },
  documenti: {
    tipoVisita: '',
    tipoDocumento: '',
    scadenzaVisita: '',
    scadenzaDocumento: '',
    numeroTesseraSanitaria: '',
    numeroDocumento: '',
    noteMediche: '',
    fotoProfilo: null // Gestito via evento change
  },
  datiTecnici: {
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
    fratelliIscritti: false,
    scuola: '',
    noteGeneriche: ''
  }
});

// Opzioni per le Select (Mock Data)
const opzioni = {
  paesi: ['Italia', 'Francia', 'Germania', 'Spagna', 'Svizzera', 'Altro'],
  tipiVisita: ['Agonistica', 'Non Agonistica', 'Nessuna'],
  tipiDocumento: ['Patente', 'Carta d\'Identità', 'Passaporto'],
  gruppi: ['Under 14', 'Under 16', 'Prima Squadra', 'Amatori'],
  specialita: ['Calcio', 'Basket', 'Volley', 'Nuoto'],
  taglie: ['XS', 'S', 'M', 'L', 'XL', 'XXL'],
  tariffe: ['Standard', 'Ridotto', 'Premium']
};

// Gestione Upload File (v-model non funziona direttamente su input file)
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  formData.documenti.fotoProfilo = file;
  console.log('File caricato:', file?.name);
};

// Metodo placeholder per il submit
const inviaForm = () => {
  // Validazione manuale semplice o invio API
  console.log('Dati Form:', JSON.parse(JSON.stringify(formData)));
  alert('Form valido! Controlla la console per i dati JSON.');
};
</script>

<template>
  <div class="form-container">
    <h1>Scheda di Iscrizione</h1>

    <form @submit.prevent="inviaForm">

      <section class="form-section">
        <h2>1. Dati di Contatto</h2>
        <div class="grid-layout">

          <div class="field-group">
            <label for="nome">Nome *</label>
            <input type="text" id="nome" v-model="formData.contatti.nome" required placeholder="Es. Mario">
          </div>
          <div class="field-group">
            <label for="cognome">Cognome *</label>
            <input type="text" id="cognome" v-model="formData.contatti.cognome" required placeholder="Es. Rossi">
          </div>

          <div class="field-group span-2">
            <label for="indirizzo">Indirizzo</label>
            <input type="text" id="indirizzo" v-model="formData.contatti.indirizzo">
          </div>
          <div class="field-group">
            <label for="civico">N. Civico</label>
            <input type="number" id="civico" v-model="formData.contatti.civico">
          </div>

          <div class="field-group">
            <label for="comune">Comune</label>
            <input type="text" id="comune" v-model="formData.contatti.comune">
          </div>
          <div class="field-group">
            <label for="cap">CAP (5 cifre)</label>
            <input type="text" id="cap" v-model="formData.contatti.cap" pattern="\d{5}" maxlength="5" placeholder="00100">
          </div>

          <div class="field-group">
            <label for="provincia">Provincia</label>
            <input type="text" id="provincia" v-model="formData.contatti.provincia" maxlength="2" placeholder="RM">
          </div>
          <div class="field-group">
            <label for="regione">Regione</label>
            <input type="text" id="regione" v-model="formData.contatti.regione">
          </div>

          <div class="field-group">
            <label for="paese">Paese</label>
            <select id="paese" v-model="formData.contatti.paese">
              <option v-for="p in opzioni.paesi" :key="p" :value="p">{{ p }}</option>
            </select>
          </div>

          <div class="field-group">
            <label for="email">Email</label>
            <input type="email" id="email" v-model="formData.contatti.email" placeholder="nome@esempio.it">
          </div>
          <div class="field-group">
            <label for="telefono">Telefono</label>
            <input type="tel" id="telefono" v-model="formData.contatti.telefono">
          </div>
          <div class="field-group span-2">
            <label for="cf">Codice Fiscale (16 caratteri)</label>
            <input type="text" id="cf" v-model="formData.contatti.codiceFiscale" maxlength="16" minlength="16" class="uppercase">
          </div>
        </div>
      </section>

      <section class="form-section">
        <h2>2. Documenti e Salute</h2>
        <div class="grid-layout">

          <div class="field-group">
            <label for="tipoVisita">Tipo Visita</label>
            <select id="tipoVisita" v-model="formData.documenti.tipoVisita">
              <option disabled value="">Seleziona...</option>
              <option v-for="t in opzioni.tipiVisita" :key="t" :value="t">{{ t }}</option>
            </select>
          </div>
          <div class="field-group">
            <label for="scadenzaVisita">Scadenza Visita</label>
            <input type="date" id="scadenzaVisita" v-model="formData.documenti.scadenzaVisita">
          </div>

          <div class="field-group">
            <label for="tipoDocumento">Tipo Documento</label>
            <select id="tipoDocumento" v-model="formData.documenti.tipoDocumento">
              <option disabled value="">Seleziona...</option>
              <option v-for="d in opzioni.tipiDocumento" :key="d" :value="d">{{ d }}</option>
            </select>
          </div>
          <div class="field-group">
            <label for="numeroDocumento">Numero Documento</label>
            <input type="text" id="numeroDocumento" v-model="formData.documenti.numeroDocumento">
          </div>
          <div class="field-group">
            <label for="scadenzaDocumento">Scadenza Documento</label>
            <input type="date" id="scadenzaDocumento" v-model="formData.documenti.scadenzaDocumento">
          </div>

          <div class="field-group">
            <label for="tesseraSanitaria">N. Tessera Sanitaria</label>
            <input type="text" id="tesseraSanitaria" v-model="formData.documenti.numeroTesseraSanitaria">
          </div>

          <div class="field-group span-2">
            <label for="foto">Foto Profilo</label>
            <input type="file" id="foto" @change="handleFileUpload" accept="image/*">
          </div>

          <div class="field-group full-width">
            <label for="noteMediche">Note Mediche (Allergie/Intolleranze)</label>
            <textarea id="noteMediche" v-model="formData.documenti.noteMediche" rows="3"></textarea>
          </div>
        </div>
      </section>

      <section class="form-section">
        <h2>3. Dati Tecnici</h2>
        <div class="grid-layout">

          <div class="field-group">
            <label for="gruppo">Gruppo</label>
            <select id="gruppo" v-model="formData.datiTecnici.gruppo">
              <option v-for="g in opzioni.gruppi" :key="g" :value="g">{{ g }}</option>
            </select>
          </div>
          <div class="field-group">
            <label for="specialita">Specialità</label>
            <select id="specialita" v-model="formData.datiTecnici.specialita">
              <option v-for="s in opzioni.specialita" :key="s" :value="s">{{ s }}</option>
            </select>
          </div>

          <div class="field-group">
            <label for="altezza">Altezza (cm)</label>
            <input type="number" id="altezza" v-model="formData.datiTecnici.altezza">
          </div>
          <div class="field-group">
            <label for="peso">Peso (kg)</label>
            <input type="number" id="peso" v-model="formData.datiTecnici.peso">
          </div>

          <div class="field-group">
            <label for="taglia">Taglia Pantaloni</label>
            <select id="taglia" v-model="formData.datiTecnici.tagliaPantaloni">
              <option v-for="sz in opzioni.taglie" :key="sz" :value="sz">{{ sz }}</option>
            </select>
          </div>
          <div class="field-group">
            <label for="nMaglia">N. Maglia</label>
            <input type="number" id="nMaglia" v-model="formData.datiTecnici.numeroMaglia">
          </div>
          <div class="field-group">
            <label for="nScarpa">N. Scarpa</label>
            <input type="number" id="nScarpa" v-model="formData.datiTecnici.numeroScarpa">
          </div>

          <div class="field-group">
            <label for="tariffa">Tariffa</label>
            <select id="tariffa" v-model="formData.datiTecnici.tariffa">
              <option v-for="t in opzioni.tariffe" :key="t" :value="t">{{ t }}</option>
            </select>
          </div>
          <div class="field-group">
            <label for="credito">Credito (€)</label>
            <input type="number" id="credito" v-model="formData.datiTecnici.credito" step="0.01">
          </div>
          <div class="field-group">
            <label for="decorrenza">Decorrenza</label>
            <input type="date" id="decorrenza" v-model="formData.datiTecnici.decorrenza">
          </div>
          <div class="field-group">
            <label for="scuola">Scuola</label>
            <input type="text" id="scuola" v-model="formData.datiTecnici.scuola">
          </div>

          <div class="field-group checkbox-group">
            <input type="checkbox" id="agonistica" v-model="formData.datiTecnici.agonistica">
            <label for="agonistica">Attività Agonistica</label>
          </div>
          <div class="field-group checkbox-group">
            <input type="checkbox" id="fratelli" v-model="formData.datiTecnici.fratelliIscritti">
            <label for="fratelli">Fratelli Iscritti</label>
          </div>

          <div class="field-group full-width">
            <label for="noteGeneriche">Note Generiche</label>
            <textarea id="noteGeneriche" v-model="formData.datiTecnici.noteGeneriche" rows="3"></textarea>
          </div>
        </div>
      </section>

      <div class="actions">
        <button type="submit" class="btn-submit">Salva Scheda</button>
      </div>

    </form>

  </div>
</template>

<style scoped>
/* Reset di base */
* {
  box-sizing: border-box;
}

.form-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 30px;
}

/* Stile Sezioni */
.form-section {
  background: #f9f9f9;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 25px;
}

.form-section h2 {
  margin-top: 0;
  border-bottom: 2px solid #42b983;
  padding-bottom: 10px;
  margin-bottom: 20px;
  font-size: 1.2rem;
  color: #42b983;
}

/* Grid System Responsive */
.grid-layout {
  display: grid;
  grid-template-columns: repeat(1, 1fr); /* Mobile first */
  gap: 15px;
}

@media (min-width: 600px) {
  .grid-layout {
    grid-template-columns: repeat(2, 1fr); /* 2 Colonne su tablet */
  }
}

@media (min-width: 768px) {
  .grid-layout {
    grid-template-columns: repeat(3, 1fr); /* 3 Colonne su desktop */
  }
}

/* Helpers per layout griglia */
.span-2 { grid-column: span 1; }
.full-width { grid-column: 1 / -1; }

@media (min-width: 600px) {
  .span-2 { grid-column: span 2; }
}

/* Stile Campi Input */
.field-group {
  display: flex;
  flex-direction: column;
}

label {
  font-size: 0.9rem;
  margin-bottom: 5px;
  font-weight: 600;
}

input[type="text"],
input[type="number"],
input[type="email"],
input[type="tel"],
input[type="date"],
select,
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

input:focus, select:focus, textarea:focus {
  border-color: #42b983;
  outline: none;
}

/* Checkbox style */
.checkbox-group {
  flex-direction: row;
  align-items: center;
  gap: 10px;
  margin-top: 25px; /* Allinea visivamente con gli altri campi */
}

.checkbox-group input {
  width: 20px;
  height: 20px;
}

.checkbox-group label {
  margin-bottom: 0;
  cursor: pointer;
}

/* Utility */
.uppercase {
  text-transform: uppercase;
}

/* Button */
.actions {
  text-align: right;
}

.btn-submit {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-submit:hover {
  background-color: #3aa876;
}
</style>