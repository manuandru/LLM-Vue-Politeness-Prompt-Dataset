<script setup>
import { reactive } from 'vue';

// Struttura dati reattiva
const formData = reactive({
  anagrafica: {
    nome: '',
    cognome: '',
    email: '',
    telefono: '',
    cf: '',
    indirizzo: {
      via: '',
      civico: '',
      comune: '',
      provincia: '',
      regione: '',
      cap: ''
    },
    paese: 'Italia' // Default
  },
  salute: {
    tipoVisita: '',
    scadenzaVisita: '',
    tesseraSanitaria: '',
    tipoDocumento: '',
    numeroDocumento: '',
    scadenzaDocumento: '',
    noteMediche: '', // Allergie/Intolleranze
    foto: null
  },
  tecnica: {
    inquadramento: '', // Gruppo/Specialità
    fisico: {
      altezza: null,
      peso: null,
      numeroScarpe: null,
      tagliaPantaloni: ''
    },
    infoSquadra: {
      numeroMaglia: null,
      dataDecorrenza: ''
    },
    isAgonistica: false,
    hasFratelli: false,
    scuola: '',
    contabilita: {
      credito: 0,
      tariffa: 0
    },
    note: ''
  }
});

// Gestione caricamento file (v-model non funziona su input file)
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  formData.salute.foto = file;
};

// Logica di invio (placeholder)
const submitForm = () => {
  // Qui inseriresti la chiamata API
  console.log('Form inviato con successo:', formData);
  alert('Dati pronti per l\'invio (vedi console)');
};
</script>

<template>
  <form @submit.prevent="submitForm" class="sport-form">

    <fieldset>
      <legend>Anagrafica</legend>
      <div class="grid-row">
        <div class="form-group">
          <label for="nome">Nome *</label>
          <input type="text" id="nome" v-model="formData.anagrafica.nome" required />
        </div>
        <div class="form-group">
          <label for="cognome">Cognome *</label>
          <input type="text" id="cognome" v-model="formData.anagrafica.cognome" required />
        </div>
      </div>

      <div class="grid-row">
        <div class="form-group">
          <label for="email">Email *</label>
          <input type="email" id="email" v-model="formData.anagrafica.email" required />
        </div>
        <div class="form-group">
          <label for="telefono">Telefono</label>
          <input type="tel" id="telefono" v-model="formData.anagrafica.telefono" />
        </div>
        <div class="form-group">
          <label for="cf">Codice Fiscale (16 car.)</label>
          <input
              type="text"
              id="cf"
              v-model="formData.anagrafica.cf"
              minlength="16"
              maxlength="16"
              pattern="[A-Za-z0-9]{16}"
              style="text-transform: uppercase;"
          />
        </div>
      </div>

      <h4>Indirizzo</h4>
      <div class="grid-row">
        <div class="form-group grow-2">
          <label>Via</label>
          <input type="text" v-model="formData.anagrafica.indirizzo.via" />
        </div>
        <div class="form-group">
          <label>Civico</label>
          <input type="text" v-model="formData.anagrafica.indirizzo.civico" />
        </div>
        <div class="form-group">
          <label>CAP (5 cifre)</label>
          <input type="text" pattern="\d{5}" v-model="formData.anagrafica.indirizzo.cap" maxlength="5" />
        </div>
      </div>
      <div class="grid-row">
        <div class="form-group">
          <label>Comune</label>
          <input type="text" v-model="formData.anagrafica.indirizzo.comune" />
        </div>
        <div class="form-group">
          <label>Provincia</label>
          <input type="text" v-model="formData.anagrafica.indirizzo.provincia" maxlength="2" style="text-transform: uppercase;" />
        </div>
        <div class="form-group">
          <label>Regione</label>
          <input type="text" v-model="formData.anagrafica.indirizzo.regione" />
        </div>
        <div class="form-group">
          <label>Paese</label>
          <select v-model="formData.anagrafica.paese">
            <option value="Italia">Italia</option>
            <option value="Estero">Estero</option>
          </select>
        </div>
      </div>
    </fieldset>

    <fieldset>
      <legend>Salute & Documenti</legend>
      <div class="grid-row">
        <div class="form-group">
          <label>Tipo Visita Medica</label>
          <select v-model="formData.salute.tipoVisita">
            <option value="">-- Seleziona --</option>
            <option value="Agonistica">Agonistica</option>
            <option value="Non agonistica">Non agonistica</option>
            <option value="No">No</option>
          </select>
        </div>
        <div class="form-group">
          <label>Scadenza Visita</label>
          <input type="date" v-model="formData.salute.scadenzaVisita" />
        </div>
        <div class="form-group">
          <label>Tessera Sanitaria</label>
          <input type="text" v-model="formData.salute.tesseraSanitaria" />
        </div>
      </div>

      <div class="grid-row">
        <div class="form-group">
          <label>Tipo Documento</label>
          <select v-model="formData.salute.tipoDocumento">
            <option value="">-- Seleziona --</option>
            <option value="CI">Carta d'Identità</option>
            <option value="Patente">Patente</option>
            <option value="Passaporto">Passaporto</option>
          </select>
        </div>
        <div class="form-group">
          <label>Numero Doc.</label>
          <input type="text" v-model="formData.salute.numeroDocumento" />
        </div>
        <div class="form-group">
          <label>Scadenza Doc.</label>
          <input type="date" v-model="formData.salute.scadenzaDocumento" />
        </div>
      </div>

      <div class="grid-row">
        <div class="form-group full-width">
          <label>Note Mediche (Allergie/Intolleranze)</label>
          <textarea v-model="formData.salute.noteMediche" rows="2"></textarea>
        </div>
      </div>

      <div class="grid-row">
        <div class="form-group">
          <label>Upload Foto Atleta</label>
          <input type="file" accept="image/*" @change="handleFileUpload" />
        </div>
      </div>
    </fieldset>

    <fieldset>
      <legend>Dati Tecnici</legend>
      <div class="grid-row">
        <div class="form-group">
          <label>Inquadramento (Gruppo/Spec.)</label>
          <select v-model="formData.tecnica.inquadramento">
            <option value="">-- Seleziona --</option>
            <option value="Gruppo A">Gruppo A</option>
            <option value="Gruppo B">Gruppo B</option>
            <option value="Specialità X">Specialità X</option>
          </select>
        </div>
        <div class="form-group">
          <label>Scuola</label>
          <input type="text" v-model="formData.tecnica.scuola" />
        </div>
      </div>

      <h4>Fisico & Taglie</h4>
      <div class="grid-row">
        <div class="form-group">
          <label>Altezza (cm)</label>
          <input type="number" v-model="formData.tecnica.fisico.altezza" />
        </div>
        <div class="form-group">
          <label>Peso (kg)</label>
          <input type="number" step="0.1" v-model="formData.tecnica.fisico.peso" />
        </div>
        <div class="form-group">
          <label>Scarpe (EU)</label>
          <input type="number" v-model="formData.tecnica.fisico.numeroScarpe" />
        </div>
        <div class="form-group">
          <label>Taglia Pantaloni</label>
          <select v-model="formData.tecnica.fisico.tagliaPantaloni">
            <option value="">--</option>
            <option value="XS">XS</option>
            <option value="S">S</option>
            <option value="M">M</option>
            <option value="L">L</option>
            <option value="XL">XL</option>
            <option value="XXL">XXL</option>
          </select>
        </div>
      </div>

      <h4>Info Squadra</h4>
      <div class="grid-row">
        <div class="form-group">
          <label>N. Maglia</label>
          <input type="number" v-model="formData.tecnica.infoSquadra.numeroMaglia" />
        </div>
        <div class="form-group">
          <label>Data Decorrenza</label>
          <input type="date" v-model="formData.tecnica.infoSquadra.dataDecorrenza" />
        </div>
        <div class="checkbox-group">
          <label>
            <input type="checkbox" v-model="formData.tecnica.isAgonistica">
            Agonistica
          </label>
        </div>
        <div class="checkbox-group">
          <label>
            <input type="checkbox" v-model="formData.tecnica.hasFratelli">
            Fratelli iscritti
          </label>
        </div>
      </div>

      <h4>Contabilità</h4>
      <div class="grid-row">
        <div class="form-group">
          <label>Credito (€)</label>
          <input type="number" step="0.01" v-model="formData.tecnica.contabilita.credito" />
        </div>
        <div class="form-group">
          <label>Tariffa (€)</label>
          <input type="number" step="0.01" v-model="formData.tecnica.contabilita.tariffa" />
        </div>
      </div>

      <div class="grid-row">
        <div class="form-group full-width">
          <label>Note Generali</label>
          <textarea v-model="formData.tecnica.note" rows="3"></textarea>
        </div>
      </div>
    </fieldset>

    <div class="actions">
      <button type="submit">Salva Atleta</button>
    </div>
  </form>
</template>

<style scoped>
.sport-form {
  font-family: system-ui, -apple-system, sans-serif;
  max-width: 800px;
  margin: 0 auto;
}

fieldset {
  border: 1px solid #ccc;
  border-radius: 6px;
  padding: 1.5rem;
  margin-bottom: 2rem;
  background: #f9f9f9;
}

legend {
  font-weight: bold;
  padding: 0 0.5rem;
  color: #333;
}

h4 {
  margin-top: 1rem;
  margin-bottom: 0.5rem;
  font-size: 0.95rem;
  color: #555;
  border-bottom: 1px solid #ddd;
}

.grid-row {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-bottom: 1rem;
}

.form-group {
  flex: 1;
  min-width: 150px;
  display: flex;
  flex-direction: column;
}

.form-group.grow-2 {
  flex: 2;
}

.form-group.full-width {
  flex: 100%;
}

label {
  font-size: 0.85rem;
  margin-bottom: 0.3rem;
  font-weight: 500;
}

input, select, textarea {
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

input:focus, select:focus, textarea:focus {
  border-color: #007bff;
  outline: none;
}

.checkbox-group {
  display: flex;
  align-items: flex-end; /* Allinea in basso con gli input */
  padding-bottom: 0.6rem;
}

.checkbox-group label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  margin-bottom: 0;
}

.actions {
  text-align: right;
}

button[type="submit"] {
  background-color: #28a745;
  color: white;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: bold;
}

button[type="submit"]:hover {
  background-color: #218838;
}
</style>