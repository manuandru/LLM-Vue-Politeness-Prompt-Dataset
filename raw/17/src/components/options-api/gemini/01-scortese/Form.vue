<template>
  <div class="user-form">
    <h1>Scheda Anagrafica Atleta</h1>

    <fieldset>
      <legend>Anagrafica</legend>

      <div class="form-row">
        <div class="form-group">
          <label>Nome *</label>
          <input type="text" v-model="form.anagrafica.nome" required>
        </div>
        <div class="form-group">
          <label>Cognome *</label>
          <input type="text" v-model="form.anagrafica.cognome" required>
        </div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Email</label>
          <input
              type="email"
              v-model="form.anagrafica.email"
              @blur="validateEmail"
              :class="{ 'error': errors.email }"
          >
          <span v-if="errors.email" class="error-msg">Email non valida</span>
        </div>
        <div class="form-group">
          <label>Telefono</label>
          <input type="tel" v-model="form.anagrafica.telefono">
        </div>
      </div>

      <div class="form-group">
        <label>Codice Fiscale (16 car.)</label>
        <input
            type="text"
            v-model="form.anagrafica.codiceFiscale"
            maxlength="16"
            @input="form.anagrafica.codiceFiscale = form.anagrafica.codiceFiscale.toUpperCase()"
        >
        <span v-if="form.anagrafica.codiceFiscale.length > 0 && form.anagrafica.codiceFiscale.length !== 16" class="error-msg">Deve essere 16 caratteri</span>
      </div>

      <h3>Indirizzo</h3>
      <div class="form-row">
        <div class="form-group"><label>Via</label><input type="text" v-model="form.anagrafica.indirizzo.via"></div>
        <div class="form-group"><label>Civico (Num)</label><input type="number" v-model.number="form.anagrafica.indirizzo.civico"></div>
      </div>
      <div class="form-row">
        <div class="form-group"><label>CAP (5 cifre)</label><input type="text" v-model="form.anagrafica.indirizzo.cap" maxlength="5"></div>
        <div class="form-group"><label>Comune</label><input type="text" v-model="form.anagrafica.indirizzo.comune"></div>
      </div>
      <div class="form-row">
        <div class="form-group"><label>Provincia</label><input type="text" v-model="form.anagrafica.indirizzo.provincia"></div>
        <div class="form-group"><label>Regione</label><input type="text" v-model="form.anagrafica.indirizzo.regione"></div>
      </div>
      <div class="form-group">
        <label>Paese</label>
        <select v-model="form.anagrafica.paese">
          <option value="Italia">Italia</option>
          <option value="Estero">Estero</option>
        </select>
      </div>
    </fieldset>

    <fieldset>
      <legend>Documenti</legend>

      <div class="form-row">
        <div class="form-group">
          <label>Visita Medica</label>
          <select v-model="form.documenti.tipoVisita">
            <option value="Agonistica">Agonistica</option>
            <option value="Non agonistica">Non agonistica</option>
            <option value="No">No</option>
          </select>
        </div>
        <div class="form-group" v-if="form.documenti.tipoVisita !== 'No'">
          <label>Scadenza Visita</label>
          <input type="date" v-model="form.documenti.scadenzaVisita">
        </div>
      </div>

      <div class="form-group">
        <label>Tessera Sanitaria (ID)</label>
        <input type="text" v-model="form.documenti.tesseraSanitaria">
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Tipo Documento</label>
          <select v-model="form.documenti.documentoIdentita.tipo">
            <option value="CI">Carta d'Identità</option>
            <option value="Patente">Patente</option>
            <option value="Passaporto">Passaporto</option>
          </select>
        </div>
        <div class="form-group">
          <label>Numero Documento</label>
          <input type="text" v-model="form.documenti.documentoIdentita.numero">
        </div>
        <div class="form-group">
          <label>Scadenza Documento</label>
          <input type="date" v-model="form.documenti.documentoIdentita.scadenza">
        </div>
      </div>

      <div class="form-group">
        <label>Note Mediche (Allergie/Intolleranze)</label>
        <textarea v-model="form.documenti.noteMediche"></textarea>
      </div>

      <div class="form-group">
        <label>Foto Profilo</label>
        <input type="file" @change="handleFileUpload" accept="image/*">
      </div>
    </fieldset>

    <fieldset>
      <legend>Tecnica & Contabilità</legend>

      <div class="form-row">
        <div class="form-group">
          <label>Gruppo</label>
          <select v-model="form.tecnica.gruppo">
            <option value="A">Gruppo A</option>
            <option value="B">Gruppo B</option>
          </select>
        </div>
        <div class="form-group">
          <label>Specialità</label>
          <select v-model="form.tecnica.specialita">
            <option value="Standard">Standard</option>
            <option value="Avanzato">Avanzato</option>
          </select>
        </div>
      </div>

      <h3>Dati Fisici</h3>
      <div class="form-row">
        <div class="form-group"><label>Altezza (cm)</label><input type="number" v-model.number="form.tecnica.fisico.altezza"></div>
        <div class="form-group"><label>Peso (kg)</label><input type="number" v-model.number="form.tecnica.fisico.peso"></div>
        <div class="form-group"><label>Scarpe (EU)</label><input type="number" v-model.number="form.tecnica.fisico.scarpa"></div>
        <div class="form-group">
          <label>Pantaloni</label>
          <select v-model="form.tecnica.fisico.pantaloni">
            <option v-for="size in ['XS','S','M','L','XL','XXL']" :key="size" :value="size">{{ size }}</option>
          </select>
        </div>
      </div>

      <h3>Squadra</h3>
      <div class="form-row">
        <div class="form-group"><label>Numero Maglia</label><input type="number" v-model.number="form.tecnica.squadra.numeroMaglia"></div>
        <div class="form-group"><label>Data Decorrenza</label><input type="date" v-model="form.tecnica.squadra.decorrenza"></div>
      </div>

      <div class="checkbox-group">
        <label><input type="checkbox" v-model="form.tecnica.agonistica"> Agonistica</label>
        <label><input type="checkbox" v-model="form.tecnica.fratelliIscritti"> Fratelli iscritti</label>
      </div>

      <div class="form-group">
        <label>Scuola Frequentata</label>
        <input type="text" v-model="form.tecnica.scuola">
      </div>

      <h3>Contabilità</h3>
      <div class="form-row">
        <div class="form-group"><label>Credito (€)</label><input type="number" step="0.01" v-model.number="form.tecnica.contabilita.credito"></div>
        <div class="form-group">
          <label>Tariffa</label>
          <select v-model="form.tecnica.contabilita.tariffa">
            <option value="Base">Base</option>
            <option value="Premium">Premium</option>
            <option value="Sconto">Sconto Famiglia</option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label>Note Aggiuntive</label>
        <textarea v-model="form.tecnica.noteAggiuntive"></textarea>
      </div>
    </fieldset>

    <pre>{{ form }}</pre>
  </div>
</template>

<script>
export default {
  name: "FormAtleta",
  data() {
    return {
      errors: {
        email: false
      },
      form: {
        anagrafica: {
          nome: "",
          cognome: "",
          email: "",
          telefono: "",
          codiceFiscale: "",
          indirizzo: {
            via: "",
            comune: "",
            provincia: "",
            regione: "",
            civico: null,
            cap: ""
          },
          paese: "Italia"
        },
        documenti: {
          tipoVisita: "No",
          scadenzaVisita: "",
          tesseraSanitaria: "",
          documentoIdentita: {
            tipo: "CI",
            numero: "",
            scadenza: ""
          },
          noteMediche: "",
          fotoProfilo: null // Conterrà l'oggetto File
        },
        tecnica: {
          gruppo: "",
          specialita: "",
          fisico: {
            altezza: null,
            peso: null,
            scarpa: null,
            pantaloni: ""
          },
          squadra: {
            numeroMaglia: null,
            decorrenza: ""
          },
          agonistica: false,
          fratelliIscritti: false,
          scuola: "",
          contabilita: {
            credito: 0,
            tariffa: "Base"
          },
          noteAggiuntive: ""
        }
      }
    };
  },
  methods: {
    validateEmail() {
      if (!this.form.anagrafica.email) {
        this.errors.email = false;
        return;
      }
      const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      this.errors.email = !re.test(this.form.anagrafica.email);
    },
    handleFileUpload(event) {
      const file = event.target.files[0];
      this.form.documenti.fotoProfilo = file;
    }
  }
};
</script>

<style scoped>
.user-form {
  max-width: 800px;
  margin: 0 auto;
  font-family: sans-serif;
}
fieldset {
  margin-bottom: 20px;
  border: 1px solid #ccc;
  padding: 15px;
}
legend {
  font-weight: bold;
  padding: 0 5px;
}
.form-row {
  display: flex;
  gap: 15px;
  margin-bottom: 10px;
}
.form-group {
  flex: 1;
  display: flex;
  flex-direction: column;
  margin-bottom: 10px;
}
label {
  font-weight: 600;
  margin-bottom: 5px;
  font-size: 0.9em;
}
input, select, textarea {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
input.error {
  border-color: red;
}
.error-msg {
  color: red;
  font-size: 0.8em;
  margin-top: 2px;
}
.checkbox-group {
  margin: 15px 0;
  display: flex;
  gap: 20px;
}
pre {
  background: #f4f4f4;
  padding: 10px;
  margin-top: 20px;
}
</style>