<template>
  <div class="form-container">
    <h1>Form di Profilazione Utente</h1>

    <div class="form-wrapper">
      <!-- Sezione Anagrafica -->
      <section class="form-section">
        <h2>Anagrafica</h2>

        <div class="form-row">
          <div class="form-group">
            <label for="nome">Nome *</label>
            <input
                type="text"
                id="nome"
                v-model="formData.anagrafica.nome"
                required
            />
          </div>

          <div class="form-group">
            <label for="cognome">Cognome *</label>
            <input
                type="text"
                id="cognome"
                v-model="formData.anagrafica.cognome"
                required
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="email">Email *</label>
            <input
                type="email"
                id="email"
                v-model="formData.anagrafica.email"
                required
            />
          </div>

          <div class="form-group">
            <label for="telefono">Telefono *</label>
            <input
                type="tel"
                id="telefono"
                v-model="formData.anagrafica.telefono"
                required
            />
          </div>
        </div>

        <div class="form-group">
          <label for="codiceFiscale">Codice Fiscale</label>
          <input
              type="text"
              id="codiceFiscale"
              v-model="formData.anagrafica.codiceFiscale"
              maxlength="16"
          />
        </div>

        <h3>Indirizzo</h3>

        <div class="form-row">
          <div class="form-group flex-2">
            <label for="via">Via</label>
            <input
                type="text"
                id="via"
                v-model="formData.anagrafica.indirizzo.via"
            />
          </div>

          <div class="form-group flex-1">
            <label for="civico">Civico</label>
            <input
                type="text"
                id="civico"
                v-model="formData.anagrafica.indirizzo.civico"
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="comune">Comune</label>
            <input
                type="text"
                id="comune"
                v-model="formData.anagrafica.indirizzo.comune"
            />
          </div>

          <div class="form-group">
            <label for="provincia">Provincia</label>
            <input
                type="text"
                id="provincia"
                v-model="formData.anagrafica.indirizzo.provincia"
                maxlength="2"
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="regione">Regione</label>
            <input
                type="text"
                id="regione"
                v-model="formData.anagrafica.indirizzo.regione"
            />
          </div>

          <div class="form-group">
            <label for="cap">CAP</label>
            <input
                type="text"
                id="cap"
                v-model="formData.anagrafica.indirizzo.cap"
                maxlength="5"
            />
          </div>
        </div>

        <div class="form-group">
          <label for="paese">Paese</label>
          <input
              type="text"
              id="paese"
              v-model="formData.anagrafica.indirizzo.paese"
          />
        </div>
      </section>

      <!-- Sezione Documentale -->
      <section class="form-section">
        <h2>Documentale</h2>

        <h3>Visita Medica</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="visitaMedicaTipo">Tipo</label>
            <select id="visitaMedicaTipo" v-model="formData.documentale.visitaMedica.tipo">
              <option value="">Seleziona tipo</option>
              <option value="agonistica">Agonistica</option>
              <option value="non-agonistica">Non Agonistica</option>
            </select>
          </div>

          <div class="form-group">
            <label for="visitaMedicaScadenza">Scadenza</label>
            <input
                type="date"
                id="visitaMedicaScadenza"
                v-model="formData.documentale.visitaMedica.scadenza"
            />
          </div>
        </div>

        <div class="form-group">
          <label for="tesseraSanitaria">Tessera Sanitaria</label>
          <input
              type="text"
              id="tesseraSanitaria"
              v-model="formData.documentale.tesseraSanitaria"
          />
        </div>

        <h3>Documento di Riconoscimento</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="documentoTipo">Tipo</label>
            <select id="documentoTipo" v-model="formData.documentale.documentoRiconoscimento.tipo">
              <option value="">Seleziona tipo</option>
              <option value="carta-identita">Carta d'Identità</option>
              <option value="patente">Patente</option>
              <option value="passaporto">Passaporto</option>
            </select>
          </div>

          <div class="form-group">
            <label for="documentoNumero">Numero</label>
            <input
                type="text"
                id="documentoNumero"
                v-model="formData.documentale.documentoRiconoscimento.numero"
            />
          </div>
        </div>

        <div class="form-group">
          <label for="documentoScadenza">Scadenza</label>
          <input
              type="date"
              id="documentoScadenza"
              v-model="formData.documentale.documentoRiconoscimento.scadenza"
          />
        </div>

        <div class="form-group">
          <label for="noteAllergie">Note (Allergie)</label>
          <textarea
              id="noteAllergie"
              v-model="formData.documentale.noteAllergie"
              rows="3"
          ></textarea>
        </div>

        <div class="form-group">
          <label for="foto">Upload Foto</label>
          <input
              type="file"
              id="foto"
              @change="handleFileUpload"
              accept="image/*"
          />
        </div>
      </section>

      <!-- Sezione Tecnica -->
      <section class="form-section">
        <h2>Tecnica</h2>

        <div class="form-row">
          <div class="form-group">
            <label for="gruppo">Gruppo</label>
            <input
                type="text"
                id="gruppo"
                v-model="formData.tecnica.gruppo"
            />
          </div>

          <div class="form-group">
            <label for="specialita">Specialità</label>
            <input
                type="text"
                id="specialita"
                v-model="formData.tecnica.specialita"
            />
          </div>
        </div>

        <h3>Misure Fisiche</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="altezza">Altezza (cm)</label>
            <input
                type="number"
                id="altezza"
                v-model.number="formData.tecnica.misureFisiche.altezza"
                min="0"
            />
          </div>

          <div class="form-group">
            <label for="peso">Peso (kg)</label>
            <input
                type="number"
                id="peso"
                v-model.number="formData.tecnica.misureFisiche.peso"
                min="0"
                step="0.1"
            />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="scarpe">Scarpe</label>
            <input
                type="text"
                id="scarpe"
                v-model="formData.tecnica.misureFisiche.scarpe"
            />
          </div>

          <div class="form-group">
            <label for="tagliaPantaloni">Taglia Pantaloni</label>
            <input
                type="text"
                id="tagliaPantaloni"
                v-model="formData.tecnica.misureFisiche.tagliaPantaloni"
            />
          </div>
        </div>

        <h3>Dettagli Squadra</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="numeroMaglia">N. Maglia</label>
            <input
                type="number"
                id="numeroMaglia"
                v-model.number="formData.tecnica.dettagliSquadra.numeroMaglia"
                min="0"
            />
          </div>

          <div class="form-group">
            <label for="decorrenza">Decorrenza</label>
            <input
                type="date"
                id="decorrenza"
                v-model="formData.tecnica.dettagliSquadra.decorrenza"
            />
          </div>
        </div>

        <h3>Info Contabili</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="credito">Credito (€)</label>
            <input
                type="number"
                id="credito"
                v-model.number="formData.tecnica.infoContabili.credito"
                step="0.01"
            />
          </div>

          <div class="form-group">
            <label for="tariffa">Tariffa (€)</label>
            <input
                type="number"
                id="tariffa"
                v-model.number="formData.tecnica.infoContabili.tariffa"
                step="0.01"
            />
          </div>
        </div>

        <div class="form-checkboxes">
          <div class="form-checkbox">
            <input
                type="checkbox"
                id="agonistica"
                v-model="formData.tecnica.agonistica"
            />
            <label for="agonistica">Agonistica</label>
          </div>

          <div class="form-checkbox">
            <input
                type="checkbox"
                id="fratelliIscritti"
                v-model="formData.tecnica.fratelliIscritti"
            />
            <label for="fratelliIscritti">Fratelli Iscritti</label>
          </div>
        </div>

        <div class="form-group">
          <label for="noteFinali">Note Finali</label>
          <textarea
              id="noteFinali"
              v-model="formData.tecnica.noteFinali"
              rows="4"
          ></textarea>
        </div>
      </section>

      <div class="form-actions">
        <button class="btn-primary" @click="handleSubmit">Salva</button>
        <button class="btn-secondary" @click="resetForm">Reset</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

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
      paese: ''
    }
  },
  documentale: {
    visitaMedica: {
      tipo: '',
      scadenza: ''
    },
    tesseraSanitaria: '',
    documentoRiconoscimento: {
      tipo: '',
      numero: '',
      scadenza: ''
    },
    noteAllergie: '',
    foto: null
  },
  tecnica: {
    gruppo: '',
    specialita: '',
    misureFisiche: {
      altezza: null,
      peso: null,
      scarpe: '',
      tagliaPantaloni: ''
    },
    dettagliSquadra: {
      numeroMaglia: null,
      decorrenza: ''
    },
    infoContabili: {
      credito: null,
      tariffa: null
    },
    agonistica: false,
    fratelliIscritti: false,
    noteFinali: ''
  }
});

const handleFileUpload = (event) => {
  const file = event.target.files[0];
  if (file) {
    formData.documentale.foto = file;
  }
};

const handleSubmit = () => {
  // La funzione di submit verrà implementata successivamente
  console.log('Form data:', formData);
  alert('Form salvato! (Controlla la console per vedere i dati)');
};

const resetForm = () => {
  // Reset di tutti i campi
  Object.assign(formData, {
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
        paese: ''
      }
    },
    documentale: {
      visitaMedica: {
        tipo: '',
        scadenza: ''
      },
      tesseraSanitaria: '',
      documentoRiconoscimento: {
        tipo: '',
        numero: '',
        scadenza: ''
      },
      noteAllergie: '',
      foto: null
    },
    tecnica: {
      gruppo: '',
      specialita: '',
      misureFisiche: {
        altezza: null,
        peso: null,
        scarpe: '',
        tagliaPantaloni: ''
      },
      dettagliSquadra: {
        numeroMaglia: null,
        decorrenza: ''
      },
      infoContabili: {
        credito: null,
        tariffa: null
      },
      agonistica: false,
      fratelliIscritti: false,
      noteFinali: ''
    }
  });
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.form-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background-color: #f5f5f5;
  min-height: 100vh;
}

h1 {
  color: #2c3e50;
  margin-bottom: 2rem;
  text-align: center;
  font-size: 2rem;
}

.form-section {
  background-color: white;
  padding: 2rem;
  margin-bottom: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

h2 {
  color: #34495e;
  margin-bottom: 1.5rem;
  font-size: 1.5rem;
  border-bottom: 2px solid #3498db;
  padding-bottom: 0.5rem;
}

h3 {
  color: #34495e;
  margin-top: 1.5rem;
  margin-bottom: 1rem;
  font-size: 1.2rem;
}

.form-row {
  display: flex;
  gap: 1rem;
  margin-bottom: 1rem;
}

.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  margin-bottom: 1rem;
}

.form-group.flex-1 {
  flex: 1;
}

.form-group.flex-2 {
  flex: 2;
}

label {
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #555;
  font-size: 0.9rem;
}

input[type="text"],
input[type="email"],
input[type="tel"],
input[type="date"],
input[type="number"],
input[type="file"],
select,
textarea {
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

input[type="text"]:focus,
input[type="email"]:focus,
input[type="tel"]:focus,
input[type="date"]:focus,
input[type="number"]:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #3498db;
}

textarea {
  resize: vertical;
  font-family: inherit;
}

.form-checkboxes {
  display: flex;
  gap: 2rem;
  margin: 1.5rem 0;
}

.form-checkbox {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.form-checkbox input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.form-checkbox label {
  margin-bottom: 0;
  cursor: pointer;
  font-weight: 500;
}

.form-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-top: 2rem;
}

button {
  padding: 0.75rem 2rem;
  font-size: 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
  font-weight: 600;
}

.btn-primary {
  background-color: #3498db;
  color: white;
}

.btn-primary:hover {
  background-color: #2980b9;
}

.btn-secondary {
  background-color: #95a5a6;
  color: white;
}

.btn-secondary:hover {
  background-color: #7f8c8d;
}

@media (max-width: 768px) {
  .form-container {
    padding: 1rem;
  }

  .form-section {
    padding: 1.5rem;
  }

  .form-row {
    flex-direction: column;
  }

  .form-checkboxes {
    flex-direction: column;
    gap: 1rem;
  }

  .form-actions {
    flex-direction: column;
  }

  button {
    width: 100%;
  }
}
</style>