<template>
  <div class="sport-form-container">
    <h2>Scheda Atleta</h2>
    <form class="sport-form" @submit.prevent>

      <fieldset>
        <legend>1. Anagrafica</legend>

        <div class="form-row">
          <div class="form-group">
            <label for="nome">Nome *</label>
            <input type="text" id="nome" v-model="form.anagrafica.nome" required>
          </div>
          <div class="form-group">
            <label for="cognome">Cognome *</label>
            <input type="text" id="cognome" v-model="form.anagrafica.cognome" required>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="email">Email</label>
            <input type="email" id="email" v-model="form.anagrafica.email">
          </div>
          <div class="form-group">
            <label for="telefono">Telefono</label>
            <input type="tel" id="telefono" v-model="form.anagrafica.telefono">
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="cf">Codice Fiscale (16 car.)</label>
            <input
                type="text"
                id="cf"
                v-model="form.anagrafica.codiceFiscale"
                maxlength="16"
                class="uppercase-input"
            >
            <small v-if="!isCodiceFiscaleValid && form.anagrafica.codiceFiscale.length > 0" class="error-text">
              Lunghezza attuale: {{ form.anagrafica.codiceFiscale.length }}/16
            </small>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="indirizzo">Indirizzo</label>
            <input type="text" id="indirizzo" v-model="form.anagrafica.indirizzo">
          </div>
          <div class="form-group sm">
            <label for="civico">Civico</label>
            <input type="number" id="civico" v-model.number="form.anagrafica.civico">
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="comune">Comune</label>
            <input type="text" id="comune" v-model="form.anagrafica.comune">
          </div>
          <div class="form-group sm">
            <label for="provincia">Prov.</label>
            <input type="text" id="provincia" v-model="form.anagrafica.provincia" maxlength="2">
          </div>
          <div class="form-group sm">
            <label for="cap">CAP</label>
            <input type="text" id="cap" v-model="form.anagrafica.cap" maxlength="5" pattern="\d*">
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="regione">Regione</label>
            <input type="text" id="regione" v-model="form.anagrafica.regione">
          </div>
          <div class="form-group">
            <label for="paese">Paese</label>
            <select id="paese" v-model="form.anagrafica.paese">
              <option value="IT">Italia</option>
              <option value="CH">Svizzera</option>
              <option value="SM">San Marino</option>
              <option value="other">Altro</option>
            </select>
          </div>
        </div>
      </fieldset>

      <fieldset>
        <legend>2. Documentazione</legend>

        <div class="form-row">
          <div class="form-group">
            <label for="visita">Visita Medica</label>
            <select id="visita" v-model="form.documentazione.tipoVisita">
              <option value="agonistica">Agonistica</option>
              <option value="non_agonistica">Non Agonistica</option>
              <option value="non_richiesta">Non Richiesta</option>
            </select>
          </div>
          <div class="form-group">
            <label for="scadenza_visita">Scadenza Visita</label>
            <input type="date" id="scadenza_visita" v-model="form.documentazione.scadenzaVisita">
          </div>
        </div>

        <div class="form-group">
          <label for="tessera_sanitaria">Tessera Sanitaria</label>
          <input type="text" id="tessera_sanitaria" v-model="form.documentazione.tesseraSanitaria">
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="tipo_doc">Documento ID</label>
            <select id="tipo_doc" v-model="form.documentazione.tipoDocumento">
              <option value="patente">Patente</option>
              <option value="ci">Carta d'Identità</option>
              <option value="passaporto">Passaporto</option>
            </select>
          </div>
          <div class="form-group">
            <label for="num_doc">Numero Documento</label>
            <input type="text" id="num_doc" v-model="form.documentazione.numeroDocumento">
          </div>
          <div class="form-group">
            <label for="scad_doc">Scadenza Doc.</label>
            <input type="date" id="scad_doc" v-model="form.documentazione.scadenzaDocumento">
          </div>
        </div>

        <div class="form-group">
          <label for="note_mediche">Note Mediche (Allergie/Intolleranze)</label>
          <textarea id="note_mediche" v-model="form.documentazione.noteMediche" rows="2"></textarea>
        </div>

        <div class="form-group">
          <label for="foto">Foto Atleta</label>
          <input type="file" id="foto" @change="handleFileUpload" accept="image/*">
        </div>
      </fieldset>

      <fieldset>
        <legend>3. Dati Tecnici</legend>

        <div class="form-row">
          <div class="form-group">
            <label for="gruppo">Gruppo</label>
            <select id="gruppo" v-model="form.tecnica.gruppo">
              <option value="pulcini">Pulcini</option>
              <option value="esordienti">Esordienti</option>
              <option value="prima_squadra">Prima Squadra</option>
            </select>
          </div>
          <div class="form-group">
            <label for="specialita">Specialità</label>
            <select id="specialita" v-model="form.tecnica.specialita">
              <option value="standard">Standard</option>
              <option value="avanzato">Avanzato</option>
            </select>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group sm">
            <label for="altezza">Altezza (cm)</label>
            <input type="number" id="altezza" v-model.number="form.tecnica.altezza">
          </div>
          <div class="form-group sm">
            <label for="peso">Peso (kg)</label>
            <input type="number" id="peso" v-model.number="form.tecnica.peso">
          </div>
          <div class="form-group sm">
            <label for="scarpa">N. Scarpa</label>
            <input type="number" id="scarpa" v-model.number="form.tecnica.nScarpa">
          </div>
          <div class="form-group sm">
            <label for="taglia">Taglia</label>
            <select id="taglia" v-model="form.tecnica.tagliaPantaloni">
              <option v-for="size in sizes" :key="size" :value="size">{{ size }}</option>
            </select>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group sm">
            <label for="maglia">N. Maglia</label>
            <input type="number" id="maglia" v-model.number="form.tecnica.nMaglia">
          </div>
          <div class="form-group">
            <label for="decorrenza">Decorrenza</label>
            <input type="date" id="decorrenza" v-model="form.tecnica.decorrenza">
          </div>
        </div>

        <div class="form-row checkbox-row">
          <div class="checkbox-group">
            <input type="checkbox" id="agonistica" v-model="form.tecnica.agonistica">
            <label for="agonistica">Attività Agonistica</label>
          </div>
          <div class="checkbox-group">
            <input type="checkbox" id="fratelli" v-model="form.tecnica.fratelliIscritti">
            <label for="fratelli">Fratelli iscritti</label>
          </div>
        </div>

        <div class="form-group">
          <label for="scuola">Scuola di provenienza</label>
          <input type="text" id="scuola" v-model="form.tecnica.scuola">
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="credito">Credito (€)</label>
            <input type="number" id="credito" v-model.number="form.tecnica.credito" step="0.01">
          </div>
          <div class="form-group">
            <label for="tariffa">Tariffa</label>
            <select id="tariffa" v-model="form.tecnica.tariffa">
              <option value="base">Base</option>
              <option value="full">Full</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <label for="note_tecniche">Note Generali</label>
          <textarea id="note_tecniche" v-model="form.tecnica.note" rows="3"></textarea>
        </div>
      </fieldset>

    </form>

    <div class="debug-data">
      <h3>Stato Modello Dati:</h3>
      <pre>{{ form }}</pre>
    </div>
  </div>
</template>

<script>
export default {
  name: "FormAtleta",
  data() {
    return {
      sizes: ['XS', 'S', 'M', 'L', 'XL', 'XXL'],
      form: {
        anagrafica: {
          nome: '',
          cognome: '',
          email: '',
          telefono: '',
          codiceFiscale: '',
          indirizzo: '',
          comune: '',
          provincia: '',
          regione: '',
          civico: null,
          cap: '',
          paese: 'IT'
        },
        documentazione: {
          tipoVisita: 'non_agonistica',
          scadenzaVisita: '',
          tesseraSanitaria: '',
          tipoDocumento: 'ci',
          numeroDocumento: '',
          scadenzaDocumento: '',
          noteMediche: '',
          fotoFile: null // Storage per il file object
        },
        tecnica: {
          gruppo: '',
          specialita: '',
          altezza: null,
          peso: null,
          nScarpa: null,
          tagliaPantaloni: 'M',
          nMaglia: null,
          decorrenza: '',
          agonistica: false,
          fratelliIscritti: false,
          scuola: '',
          credito: 0,
          tariffa: 'base',
          note: ''
        }
      }
    };
  },
  computed: {
    // Esempio di validazione basica richiesta nelle specifiche
    isCodiceFiscaleValid() {
      return this.form.anagrafica.codiceFiscale &&
          this.form.anagrafica.codiceFiscale.length === 16;
    }
  },
  methods: {
    handleFileUpload(event) {
      // Gestione input file manuale poiché v-model non supporta file input
      const file = event.target.files[0];
      this.form.documentazione.fotoFile = file;
    }
  }
};
</script>

<style scoped>
.sport-form-container {
  max-width: 800px;
  margin: 0 auto;
  font-family: Arial, sans-serif;
  padding: 20px;
}

fieldset {
  border: 1px solid #ddd;
  padding: 15px;
  margin-bottom: 20px;
  border-radius: 5px;
}

legend {
  font-weight: bold;
  padding: 0 10px;
  color: #2c3e50;
}

.form-row {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  margin-bottom: 15px;
}

.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 200px;
  margin-bottom: 10px;
}

.form-group.sm {
  flex: 0 1 100px; /* Campi piccoli come CAP, Civico, Taglie */
  min-width: 80px;
}

label {
  margin-bottom: 5px;
  font-size: 0.9em;
  font-weight: 600;
  color: #555;
}

input, select, textarea {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
}

input:focus, select:focus, textarea:focus {
  border-color: #42b983;
  outline: none;
}

textarea {
  resize: vertical;
}

.uppercase-input {
  text-transform: uppercase;
}

.checkbox-row {
  align-items: center;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-right: 15px;
}

.checkbox-group input {
  width: auto;
}

.error-text {
  color: #e74c3c;
  font-size: 0.8em;
  margin-top: 4px;
}

.debug-data {
  background: #f4f4f4;
  padding: 15px;
  margin-top: 30px;
  border-radius: 5px;
  font-size: 0.85em;
  overflow-x: auto;
}
</style>