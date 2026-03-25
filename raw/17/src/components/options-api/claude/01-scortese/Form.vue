<template>
  <div class="form-container">
    <h1>Scheda Anagrafica</h1>

    <form>
      <!-- SEZIONE ANAGRAFICA -->
      <section>
        <h2>Anagrafica</h2>

        <div class="form-group">
          <label for="nome">Nome *</label>
          <input
              type="text"
              id="nome"
              v-model="form.anagrafica.nome"
              required
          >
        </div>

        <div class="form-group">
          <label for="cognome">Cognome *</label>
          <input
              type="text"
              id="cognome"
              v-model="form.anagrafica.cognome"
              required
          >
        </div>

        <div class="form-group">
          <label for="email">Email *</label>
          <input
              type="email"
              id="email"
              v-model="form.anagrafica.email"
              required
          >
        </div>

        <div class="form-group">
          <label for="telefono">Telefono</label>
          <input
              type="tel"
              id="telefono"
              v-model="form.anagrafica.telefono"
          >
        </div>

        <div class="form-group">
          <label for="codiceFiscale">Codice Fiscale</label>
          <input
              type="text"
              id="codiceFiscale"
              v-model="form.anagrafica.codiceFiscale"
              maxlength="16"
          >
        </div>

        <h3>Indirizzo</h3>

        <div class="form-group">
          <label for="via">Via</label>
          <input
              type="text"
              id="via"
              v-model="form.anagrafica.indirizzo.via"
          >
        </div>

        <div class="form-group">
          <label for="civico">Civico</label>
          <input
              type="number"
              id="civico"
              v-model.number="form.anagrafica.indirizzo.civico"
          >
        </div>

        <div class="form-group">
          <label for="comune">Comune</label>
          <input
              type="text"
              id="comune"
              v-model="form.anagrafica.indirizzo.comune"
          >
        </div>

        <div class="form-group">
          <label for="provincia">Provincia</label>
          <input
              type="text"
              id="provincia"
              v-model="form.anagrafica.indirizzo.provincia"
          >
        </div>

        <div class="form-group">
          <label for="regione">Regione</label>
          <input
              type="text"
              id="regione"
              v-model="form.anagrafica.indirizzo.regione"
          >
        </div>

        <div class="form-group">
          <label for="cap">CAP</label>
          <input
              type="text"
              id="cap"
              v-model="form.anagrafica.indirizzo.cap"
              maxlength="5"
          >
        </div>

        <div class="form-group">
          <label for="paese">Paese</label>
          <select id="paese" v-model="form.anagrafica.paese">
            <option value="">Seleziona</option>
            <option value="IT">Italia</option>
            <option value="CH">Svizzera</option>
            <option value="FR">Francia</option>
            <option value="DE">Germania</option>
            <option value="ES">Spagna</option>
          </select>
        </div>
      </section>

      <!-- SEZIONE DOCUMENTI -->
      <section>
        <h2>Documenti</h2>

        <div class="form-group">
          <label for="visitaMedica">Visita Medica</label>
          <select id="visitaMedica" v-model="form.documenti.visitaMedica.tipo">
            <option value="">Seleziona</option>
            <option value="Agonistica">Agonistica</option>
            <option value="Non agonistica">Non agonistica</option>
            <option value="No">No</option>
          </select>
        </div>

        <div class="form-group">
          <label for="dataScadenzaVisita">Data Scadenza Visita</label>
          <input
              type="date"
              id="dataScadenzaVisita"
              v-model="form.documenti.visitaMedica.dataScadenza"
          >
        </div>

        <div class="form-group">
          <label for="tesseraSanitaria">Tessera Sanitaria (ID)</label>
          <input
              type="text"
              id="tesseraSanitaria"
              v-model="form.documenti.tesseraSanitaria"
          >
        </div>

        <div class="form-group">
          <label for="tipoDocumento">Documento Identità</label>
          <select id="tipoDocumento" v-model="form.documenti.documentoIdentita.tipo">
            <option value="">Seleziona</option>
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
              v-model="form.documenti.documentoIdentita.numero"
          >
        </div>

        <div class="form-group">
          <label for="dataScadenzaDocumento">Data Scadenza Documento</label>
          <input
              type="date"
              id="dataScadenzaDocumento"
              v-model="form.documenti.documentoIdentita.dataScadenza"
          >
        </div>

        <div class="form-group">
          <label for="noteMediche">Note Mediche (Allergie/Intolleranze)</label>
          <textarea
              id="noteMediche"
              v-model="form.documenti.noteMediche"
              rows="3"
          ></textarea>
        </div>

        <div class="form-group">
          <label for="fotoProfilo">Foto Profilo</label>
          <input
              type="file"
              id="fotoProfilo"
              @change="handleFileUpload"
              accept="image/*"
          >
        </div>
      </section>

      <!-- SEZIONE TECNICA -->
      <section>
        <h2>Tecnica</h2>

        <h3>Inquadramento</h3>

        <div class="form-group">
          <label for="gruppo">Gruppo</label>
          <select id="gruppo" v-model="form.tecnica.inquadramento.gruppo">
            <option value="">Seleziona</option>
            <option value="Pulcini">Pulcini</option>
            <option value="Esordienti">Esordienti</option>
            <option value="Ragazzi">Ragazzi</option>
            <option value="Allievi">Allievi</option>
            <option value="Juniores">Juniores</option>
            <option value="Seniores">Seniores</option>
          </select>
        </div>

        <div class="form-group">
          <label for="specialita">Specialità</label>
          <select id="specialita" v-model="form.tecnica.inquadramento.specialita">
            <option value="">Seleziona</option>
            <option value="Calcio">Calcio</option>
            <option value="Basket">Basket</option>
            <option value="Pallavolo">Pallavolo</option>
            <option value="Atletica">Atletica</option>
            <option value="Nuoto">Nuoto</option>
          </select>
        </div>

        <h3>Dati Fisici</h3>

        <div class="form-group">
          <label for="altezza">Altezza (cm)</label>
          <input
              type="number"
              id="altezza"
              v-model.number="form.tecnica.datiFisici.altezza"
          >
        </div>

        <div class="form-group">
          <label for="peso">Peso (kg)</label>
          <input
              type="number"
              id="peso"
              v-model.number="form.tecnica.datiFisici.peso"
              step="0.1"
          >
        </div>

        <div class="form-group">
          <label for="scarpa">Numero Scarpa</label>
          <input
              type="number"
              id="scarpa"
              v-model.number="form.tecnica.datiFisici.scarpa"
          >
        </div>

        <div class="form-group">
          <label for="pantaloni">Taglia Pantaloni</label>
          <select id="pantaloni" v-model="form.tecnica.datiFisici.pantaloni">
            <option value="">Seleziona</option>
            <option value="XS">XS</option>
            <option value="S">S</option>
            <option value="M">M</option>
            <option value="L">L</option>
            <option value="XL">XL</option>
            <option value="XXL">XXL</option>
          </select>
        </div>

        <h3>Squadra</h3>

        <div class="form-group">
          <label for="numeroMaglia">Numero Maglia</label>
          <input
              type="number"
              id="numeroMaglia"
              v-model.number="form.tecnica.squadra.numeroMaglia"
          >
        </div>

        <div class="form-group">
          <label for="dataDecorrenza">Data Decorrenza</label>
          <input
              type="date"
              id="dataDecorrenza"
              v-model="form.tecnica.squadra.dataDecorrenza"
          >
        </div>

        <div class="form-group">
          <label>
            <input
                type="checkbox"
                v-model="form.tecnica.agonistica"
            >
            Agonistica
          </label>
        </div>

        <div class="form-group">
          <label>
            <input
                type="checkbox"
                v-model="form.tecnica.fratelliIscritti"
            >
            Fratelli Iscritti
          </label>
        </div>

        <div class="form-group">
          <label for="scuola">Scuola Frequentata</label>
          <input
              type="text"
              id="scuola"
              v-model="form.tecnica.scuola"
          >
        </div>

        <h3>Contabilità</h3>

        <div class="form-group">
          <label for="credito">Credito</label>
          <input
              type="number"
              id="credito"
              v-model.number="form.tecnica.contabilita.credito"
              step="0.01"
          >
        </div>

        <div class="form-group">
          <label for="tariffa">Tariffa</label>
          <select id="tariffa" v-model="form.tecnica.contabilita.tariffa">
            <option value="">Seleziona</option>
            <option value="Base">Base</option>
            <option value="Ridotta">Ridotta</option>
            <option value="Premium">Premium</option>
          </select>
        </div>

        <div class="form-group">
          <label for="noteAggiuntive">Note Aggiuntive</label>
          <textarea
              id="noteAggiuntive"
              v-model="form.tecnica.noteAggiuntive"
              rows="4"
          ></textarea>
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
      form: {
        anagrafica: {
          nome: '',
          cognome: '',
          email: '',
          telefono: '',
          codiceFiscale: '',
          indirizzo: {
            via: '',
            civico: null,
            comune: '',
            provincia: '',
            regione: '',
            cap: ''
          },
          paese: ''
        },
        documenti: {
          visitaMedica: {
            tipo: '',
            dataScadenza: ''
          },
          tesseraSanitaria: '',
          documentoIdentita: {
            tipo: '',
            numero: '',
            dataScadenza: ''
          },
          noteMediche: '',
          fotoProfilo: null
        },
        tecnica: {
          inquadramento: {
            gruppo: '',
            specialita: ''
          },
          datiFisici: {
            altezza: null,
            peso: null,
            scarpa: null,
            pantaloni: ''
          },
          squadra: {
            numeroMaglia: null,
            dataDecorrenza: ''
          },
          agonistica: false,
          fratelliIscritti: false,
          scuola: '',
          contabilita: {
            credito: null,
            tariffa: ''
          },
          noteAggiuntive: ''
        }
      }
    };
  },
  methods: {
    handleFileUpload(event) {
      const file = event.target.files[0];
      this.form.documenti.fotoProfilo = file;
    }
  }
};
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

h1 {
  text-align: center;
  margin-bottom: 30px;
}

h2 {
  margin-top: 30px;
  margin-bottom: 20px;
  border-bottom: 2px solid #333;
  padding-bottom: 10px;
}

h3 {
  margin-top: 20px;
  margin-bottom: 15px;
  font-size: 1.1em;
}

section {
  margin-bottom: 40px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

input[type="text"],
input[type="email"],
input[type="tel"],
input[type="number"],
input[type="date"],
input[type="file"],
select,
textarea {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

input[type="checkbox"] {
  margin-right: 8px;
}

textarea {
  resize: vertical;
}
</style>