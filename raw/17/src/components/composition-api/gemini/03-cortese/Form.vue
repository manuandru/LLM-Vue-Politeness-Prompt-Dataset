<script setup>
import { reactive } from 'vue';

// Struttura dati reattiva per raccogliere tutte le informazioni
const formData = reactive({
  anagrafica: {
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
      paese: 'Italia'
    }
  },
  documentale: {
    visitaMedica: {
      tipo: '',
      scadenza: ''
    },
    tesseraSanitaria: '',
    documento: {
      tipo: 'carta_identita', // valore di default
      numero: '',
      scadenza: ''
    },
    allergie: '',
    foto: null // Gestione file da implementare nella logica di submit
  },
  tecnica: {
    gruppo: '',
    specialita: '',
    misure: {
      altezza: '',
      peso: '',
      scarpe: '',
      tagliaPantaloni: ''
    },
    squadra: {
      numeroMaglia: '',
      decorrenza: ''
    },
    contabilita: {
      credito: 0,
      tariffa: 0
    },
    agonistica: false,
    fratelliIscritti: false,
    note: ''
  }
});

// Funzione placeholder per il cambio file
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  formData.documentale.foto = file;
};
</script>

<template>
  <div class="form-container">
    <h2>Profilazione Utente</h2>

    <form @submit.prevent>

      <fieldset>
        <legend>Anagrafica & Indirizzo</legend>

        <div class="grid-row">
          <div class="form-group">
            <label>Nome</label>
            <input type="text" v-model="formData.anagrafica.nome" placeholder="Mario" />
          </div>
          <div class="form-group">
            <label>Cognome</label>
            <input type="text" v-model="formData.anagrafica.cognome" placeholder="Rossi" />
          </div>
        </div>

        <div class="grid-row">
          <div class="form-group">
            <label>Email</label>
            <input type="email" v-model="formData.anagrafica.email" />
          </div>
          <div class="form-group">
            <label>Telefono</label>
            <input type="tel" v-model="formData.anagrafica.telefono" />
          </div>
        </div>

        <div class="form-group">
          <label>Codice Fiscale</label>
          <input type="text" v-model="formData.anagrafica.codiceFiscale" style="text-transform: uppercase;" />
        </div>

        <hr />
        <h4>Indirizzo di Residenza</h4>

        <div class="grid-row">
          <div class="form-group" style="flex: 3;">
            <label>Via/Piazza</label>
            <input type="text" v-model="formData.anagrafica.indirizzo.via" />
          </div>
          <div class="form-group" style="flex: 1;">
            <label>N. Civico</label>
            <input type="text" v-model="formData.anagrafica.indirizzo.civico" />
          </div>
        </div>

        <div class="grid-row">
          <div class="form-group">
            <label>Comune</label>
            <input type="text" v-model="formData.anagrafica.indirizzo.comune" />
          </div>
          <div class="form-group">
            <label>Provincia (sigla)</label>
            <input type="text" v-model="formData.anagrafica.indirizzo.provincia" maxlength="2" style="text-transform: uppercase;" />
          </div>
        </div>

        <div class="grid-row">
          <div class="form-group">
            <label>CAP</label>
            <input type="text" v-model="formData.anagrafica.indirizzo.cap" />
          </div>
          <div class="form-group">
            <label>Regione</label>
            <input type="text" v-model="formData.anagrafica.indirizzo.regione" />
          </div>
          <div class="form-group">
            <label>Paese</label>
            <input type="text" v-model="formData.anagrafica.indirizzo.paese" />
          </div>
        </div>
      </fieldset>

      <fieldset>
        <legend>Dati Documentali</legend>

        <div class="grid-row">
          <div class="form-group">
            <label>Tipo Visita Medica</label>
            <select v-model="formData.documentale.visitaMedica.tipo">
              <option value="">Seleziona...</option>
              <option value="sana_costituzione">Sana e robusta costituzione</option>
              <option value="agonistica">Agonistica</option>
            </select>
          </div>
          <div class="form-group">
            <label>Scadenza Visita</label>
            <input type="date" v-model="formData.documentale.visitaMedica.scadenza" />
          </div>
        </div>

        <div class="form-group">
          <label>Numero Tessera Sanitaria</label>
          <input type="text" v-model="formData.documentale.tesseraSanitaria" />
        </div>

        <div class="grid-row">
          <div class="form-group">
            <label>Tipo Documento</label>
            <select v-model="formData.documentale.documento.tipo">
              <option value="carta_identita">Carta d'Identità</option>
              <option value="passaporto">Passaporto</option>
              <option value="patente">Patente</option>
            </select>
          </div>
          <div class="form-group">
            <label>Numero Documento</label>
            <input type="text" v-model="formData.documentale.documento.numero" />
          </div>
          <div class="form-group">
            <label>Scadenza Documento</label>
            <input type="date" v-model="formData.documentale.documento.scadenza" />
          </div>
        </div>

        <div class="form-group">
          <label>Note Allergie</label>
          <textarea v-model="formData.documentale.allergie" rows="2"></textarea>
        </div>

        <div class="form-group">
          <label>Carica Foto</label>
          <input type="file" @change="handleFileUpload" accept="image/*" />
        </div>
      </fieldset>

      <fieldset>
        <legend>Area Tecnica & Contabile</legend>

        <div class="grid-row">
          <div class="form-group">
            <label>Gruppo</label>
            <input type="text" v-model="formData.tecnica.gruppo" />
          </div>
          <div class="form-group">
            <label>Specialità</label>
            <input type="text" v-model="formData.tecnica.specialita" />
          </div>
        </div>

        <h4>Misure Fisiche</h4>
        <div class="grid-row-4">
          <div class="form-group">
            <label>Altezza (cm)</label>
            <input type="number" v-model="formData.tecnica.misure.altezza" />
          </div>
          <div class="form-group">
            <label>Peso (kg)</label>
            <input type="number" v-model="formData.tecnica.misure.peso" />
          </div>
          <div class="form-group">
            <label>Scarpe (EU)</label>
            <input type="number" v-model="formData.tecnica.misure.scarpe" />
          </div>
          <div class="form-group">
            <label>Taglia Pantaloni</label>
            <input type="text" v-model="formData.tecnica.misure.tagliaPantaloni" />
          </div>
        </div>

        <h4>Dettagli Squadra</h4>
        <div class="grid-row">
          <div class="form-group">
            <label>N. Maglia</label>
            <input type="number" v-model="formData.tecnica.squadra.numeroMaglia" />
          </div>
          <div class="form-group">
            <label>Decorrenza</label>
            <input type="date" v-model="formData.tecnica.squadra.decorrenza" />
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

        <div class="checkbox-group">
          <label>
            <input type="checkbox" v-model="formData.tecnica.agonistica" />
            Atleta Agonista
          </label>
          <label>
            <input type="checkbox" v-model="formData.tecnica.fratelliIscritti" />
            Ha fratelli/sorelle iscritti
          </label>
        </div>

        <div class="form-group">
          <label>Note Generali</label>
          <textarea v-model="formData.tecnica.note" rows="3"></textarea>
        </div>
      </fieldset>

    </form>
  </div>
</template>

<style scoped>
/* Stile base per il contenitore */
.form-container {
  max-width: 800px;
  margin: 0 auto;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
}

/* Fieldset per raggruppare le sezioni */
fieldset {
  border: 1px solid #ddd;
  padding: 20px;
  margin-bottom: 25px;
  border-radius: 8px;
  background-color: #f9f9f9;
}

legend {
  font-weight: bold;
  font-size: 1.2rem;
  padding: 0 10px;
  color: #42b983; /* Colore tipico Vue.js */
}

h4 {
  margin-top: 20px;
  margin-bottom: 10px;
  color: #555;
  border-bottom: 1px solid #eee;
  padding-bottom: 5px;
}

/* Layout a griglia per responsive design semplice */
.grid-row {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.grid-row-4 {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 15px;
}

.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
  min-width: 200px;
}

/* Stile Input e Label */
label {
  margin-bottom: 5px;
  font-weight: 500;
  font-size: 0.9rem;
}

input[type="text"],
input[type="email"],
input[type="tel"],
input[type="number"],
input[type="date"],
select,
textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  background-color: white;
}

input:focus,
select:focus,
textarea:focus {
  border-color: #42b983;
  outline: none;
}

/* Checkbox */
.checkbox-group {
  display: flex;
  gap: 20px;
  margin: 20px 0;
}

.checkbox-group label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}
</style>