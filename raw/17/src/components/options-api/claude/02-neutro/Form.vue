<template>
  <div class="form-container">
    <h1>Modulo Data-Entry Sportivo</h1>

    <form @submit.prevent>
      <!-- SEZIONE 1: ANAGRAFICA -->
      <section class="form-section">
        <h2>1. Dati Anagrafici</h2>

        <div class="form-row">
          <div class="form-group">
            <label for="nome">Nome *</label>
            <input
                type="text"
                id="nome"
                v-model="formData.anagrafica.nome"
                required
            >
          </div>

          <div class="form-group">
            <label for="cognome">Cognome *</label>
            <input
                type="text"
                id="cognome"
                v-model="formData.anagrafica.cognome"
                required
            >
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="email">Email</label>
            <input
                type="email"
                id="email"
                v-model="formData.anagrafica.email"
            >
          </div>

          <div class="form-group">
            <label for="telefono">Telefono</label>
            <input
                type="tel"
                id="telefono"
                v-model="formData.anagrafica.telefono"
            >
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="codiceFiscale">Codice Fiscale</label>
            <input
                type="text"
                id="codiceFiscale"
                v-model="formData.anagrafica.codiceFiscale"
                maxlength="16"
                :class="{'invalid': !isCodiceFiscaleValid}"
            >
            <span v-if="!isCodiceFiscaleValid && formData.anagrafica.codiceFiscale" class="error-msg">
              Il Codice Fiscale deve essere di 16 caratteri
            </span>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="indirizzo">Indirizzo</label>
            <input
                type="text"
                id="indirizzo"
                v-model="formData.anagrafica.indirizzo"
            >
          </div>

          <div class="form-group form-group-small">
            <label for="civico">Civico</label>
            <input
                type="number"
                id="civico"
                v-model.number="formData.anagrafica.civico"
            >
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="comune">Comune</label>
            <input
                type="text"
                id="comune"
                v-model="formData.anagrafica.comune"
            >
          </div>

          <div class="form-group">
            <label for="provincia">Provincia</label>
            <input
                type="text"
                id="provincia"
                v-model="formData.anagrafica.provincia"
            >
          </div>

          <div class="form-group form-group-small">
            <label for="cap">CAP</label>
            <input
                type="number"
                id="cap"
                v-model.number="formData.anagrafica.cap"
                max="99999"
            >
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="regione">Regione</label>
            <input
                type="text"
                id="regione"
                v-model="formData.anagrafica.regione"
            >
          </div>

          <div class="form-group">
            <label for="paese">Paese</label>
            <select id="paese" v-model="formData.anagrafica.paese">
              <option value="">Seleziona...</option>
              <option value="Italia">Italia</option>
              <option value="Francia">Francia</option>
              <option value="Germania">Germania</option>
              <option value="Spagna">Spagna</option>
              <option value="Svizzera">Svizzera</option>
              <option value="Austria">Austria</option>
              <option value="Altro">Altro</option>
            </select>
          </div>
        </div>
      </section>

      <!-- SEZIONE 2: DOCUMENTAZIONE -->
      <section class="form-section">
        <h2>2. Documentazione</h2>

        <div class="form-row">
          <div class="form-group">
            <label for="visitaMedica">Visita Medica</label>
            <select id="visitaMedica" v-model="formData.documentazione.visitaMedica">
              <option value="">Seleziona...</option>
              <option value="Agonistica">Agonistica</option>
              <option value="Non agonistica">Non agonistica</option>
              <option value="Non richiesta">Non richiesta</option>
            </select>
          </div>

          <div class="form-group">
            <label for="dataScadenzaVisita">Data Scadenza Visita</label>
            <input
                type="date"
                id="dataScadenzaVisita"
                v-model="formData.documentazione.dataScadenzaVisita"
            >
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="tesseraSanitaria">Tessera Sanitaria</label>
            <input
                type="text"
                id="tesseraSanitaria"
                v-model="formData.documentazione.tesseraSanitaria"
            >
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="tipoDocumento">Documento Identità</label>
            <select id="tipoDocumento" v-model="formData.documentazione.tipoDocumento">
              <option value="">Seleziona...</option>
              <option value="Patente">Patente</option>
              <option value="CI">Carta d'Identità</option>
              <option value="Passaporto">Passaporto</option>
            </select>
          </div>

          <div class="form-group">
            <label for="numeroDocumento">Numero Documento</label>
            <input
                type="text"
                id="numeroDocumento"
                v-model="formData.documentazione.numeroDocumento"
            >
          </div>

          <div class="form-group">
            <label for="dataScadenzaDocumento">Data Scadenza</label>
            <input
                type="date"
                id="dataScadenzaDocumento"
                v-model="formData.documentazione.dataScadenzaDocumento"
            >
          </div>
        </div>

        <div class="form-row">
          <div class="form-group full-width">
            <label for="noteMediche">Note Mediche (Allergie, Intolleranze)</label>
            <textarea
                id="noteMediche"
                v-model="formData.documentazione.noteMediche"
                rows="3"
            ></textarea>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="foto">Foto</label>
            <input
                type="file"
                id="foto"
                @change="handleFileUpload"
                accept="image/*"
            >
            <span v-if="formData.documentazione.nomeFile" class="file-name">
              File: {{ formData.documentazione.nomeFile }}
            </span>
          </div>
        </div>
      </section>

      <!-- SEZIONE 3: DATI TECNICI -->
      <section class="form-section">
        <h2>3. Dati Tecnici</h2>

        <h3>Inquadramento</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="gruppo">Gruppo</label>
            <select id="gruppo" v-model="formData.datiTecnici.gruppo">
              <option value="">Seleziona...</option>
              <option value="Juniores">Juniores</option>
              <option value="Seniores">Seniores</option>
              <option value="Giovanili">Giovanili</option>
              <option value="Amatori">Amatori</option>
            </select>
          </div>

          <div class="form-group">
            <label for="specialita">Specialità</label>
            <select id="specialita" v-model="formData.datiTecnici.specialita">
              <option value="">Seleziona...</option>
              <option value="Calcio">Calcio</option>
              <option value="Basket">Basket</option>
              <option value="Volley">Volley</option>
              <option value="Nuoto">Nuoto</option>
              <option value="Atletica">Atletica</option>
              <option value="Tennis">Tennis</option>
            </select>
          </div>
        </div>

        <h3>Dati Fisici</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="altezza">Altezza (cm)</label>
            <input
                type="number"
                id="altezza"
                v-model.number="formData.datiTecnici.altezza"
                step="0.1"
            >
          </div>

          <div class="form-group">
            <label for="peso">Peso (kg)</label>
            <input
                type="number"
                id="peso"
                v-model.number="formData.datiTecnici.peso"
                step="0.1"
            >
          </div>

          <div class="form-group">
            <label for="numeroScarpa">Numero Scarpa</label>
            <input
                type="number"
                id="numeroScarpa"
                v-model.number="formData.datiTecnici.numeroScarpa"
                step="0.5"
            >
          </div>

          <div class="form-group">
            <label for="tagliaPantaloni">Taglia Pantaloni</label>
            <select id="tagliaPantaloni" v-model="formData.datiTecnici.tagliaPantaloni">
              <option value="">Seleziona...</option>
              <option value="XS">XS</option>
              <option value="S">S</option>
              <option value="M">M</option>
              <option value="L">L</option>
              <option value="XL">XL</option>
              <option value="XXL">XXL</option>
            </select>
          </div>
        </div>

        <h3>Squadra</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="numeroMaglia">Numero Maglia</label>
            <input
                type="number"
                id="numeroMaglia"
                v-model.number="formData.datiTecnici.numeroMaglia"
            >
          </div>

          <div class="form-group">
            <label for="decorrenza">Decorrenza</label>
            <input
                type="date"
                id="decorrenza"
                v-model="formData.datiTecnici.decorrenza"
            >
          </div>
        </div>

        <h3>Dati Sociali</h3>
        <div class="form-row">
          <div class="form-group">
            <label class="checkbox-label">
              <input
                  type="checkbox"
                  v-model="formData.datiTecnici.agonistica"
              >
              Attività Agonistica
            </label>
          </div>

          <div class="form-group">
            <label class="checkbox-label">
              <input
                  type="checkbox"
                  v-model="formData.datiTecnici.fratelliIscritti"
              >
              Fratelli Iscritti
            </label>
          </div>
        </div>

        <h3>Didattica</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="scuola">Scuola</label>
            <input
                type="text"
                id="scuola"
                v-model="formData.datiTecnici.scuola"
            >
          </div>
        </div>

        <h3>Contabilità</h3>
        <div class="form-row">
          <div class="form-group">
            <label for="credito">Credito (€)</label>
            <input
                type="number"
                id="credito"
                v-model.number="formData.datiTecnici.credito"
                step="0.01"
            >
          </div>

          <div class="form-group">
            <label for="tariffa">Tariffa</label>
            <select id="tariffa" v-model="formData.datiTecnici.tariffa">
              <option value="">Seleziona...</option>
              <option value="Standard">Standard</option>
              <option value="Ridotta">Ridotta</option>
              <option value="Famiglia">Famiglia</option>
              <option value="Promozionale">Promozionale</option>
            </select>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group full-width">
            <label for="note">Note</label>
            <textarea
                id="note"
                v-model="formData.datiTecnici.note"
                rows="4"
            ></textarea>
          </div>
        </div>
      </section>
    </form>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    return {
      formData: {
        anagrafica: {
          nome: '',
          cognome: '',
          email: '',
          telefono: '',
          codiceFiscale: '',
          indirizzo: '',
          civico: null,
          comune: '',
          provincia: '',
          cap: null,
          regione: '',
          paese: ''
        },
        documentazione: {
          visitaMedica: '',
          dataScadenzaVisita: '',
          tesseraSanitaria: '',
          tipoDocumento: '',
          numeroDocumento: '',
          dataScadenzaDocumento: '',
          noteMediche: '',
          foto: null,
          nomeFile: ''
        },
        datiTecnici: {
          gruppo: '',
          specialita: '',
          altezza: null,
          peso: null,
          numeroScarpa: null,
          tagliaPantaloni: '',
          numeroMaglia: null,
          decorrenza: '',
          agonistica: false,
          fratelliIscritti: false,
          scuola: '',
          credito: null,
          tariffa: '',
          note: ''
        }
      }
    };
  },
  computed: {
    isCodiceFiscaleValid() {
      if (!this.formData.anagrafica.codiceFiscale) return true;
      return this.formData.anagrafica.codiceFiscale.length === 16;
    }
  },
  methods: {
    handleFileUpload(event) {
      const file = event.target.files[0];
      if (file) {
        this.formData.documentazione.foto = file;
        this.formData.documentazione.nomeFile = file.name;
      }
    }
  }
};
</script>

<style scoped>
.form-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #2c3e50;
  margin-bottom: 30px;
  text-align: center;
}

.form-section {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 25px;
  margin-bottom: 25px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

h2 {
  color: #34495e;
  border-bottom: 2px solid #3498db;
  padding-bottom: 10px;
  margin-bottom: 20px;
}

h3 {
  color: #7f8c8d;
  font-size: 1.1em;
  margin-top: 20px;
  margin-bottom: 15px;
}

.form-row {
  display: flex;
  gap: 15px;
  margin-bottom: 15px;
  flex-wrap: wrap;
}

.form-group {
  flex: 1;
  min-width: 200px;
  display: flex;
  flex-direction: column;
}

.form-group.form-group-small {
  flex: 0 0 120px;
  min-width: 120px;
}

.form-group.full-width {
  flex: 1 1 100%;
}

label {
  font-weight: 600;
  margin-bottom: 5px;
  color: #2c3e50;
  font-size: 0.95em;
}

.checkbox-label {
  flex-direction: row;
  align-items: center;
  cursor: pointer;
  font-weight: normal;
}

.checkbox-label input[type="checkbox"] {
  width: auto;
  margin-right: 8px;
  cursor: pointer;
}

input[type="text"],
input[type="email"],
input[type="tel"],
input[type="number"],
input[type="date"],
select,
textarea {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1em;
  transition: border-color 0.3s;
}

input[type="text"]:focus,
input[type="email"]:focus,
input[type="tel"]:focus,
input[type="number"]:focus,
input[type="date"]:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: #3498db;
}

input.invalid {
  border-color: #e74c3c;
}

.error-msg {
  color: #e74c3c;
  font-size: 0.85em;
  margin-top: 5px;
}

.file-name {
  font-size: 0.9em;
  color: #27ae60;
  margin-top: 5px;
}

textarea {
  resize: vertical;
  font-family: Arial, sans-serif;
}

@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
  }

  .form-group,
  .form-group.form-group-small {
    min-width: 100%;
  }
}
</style>