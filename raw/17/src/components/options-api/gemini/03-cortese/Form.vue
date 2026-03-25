<template>
  <div class="registration-container">
    <h2>Modulo Tesseramento Società Sportiva</h2>

    <form @submit.prevent="submitForm">

      <fieldset>
        <legend>1. Dati Personali</legend>

        <div class="form-grid">
          <div class="form-group">
            <label for="nome">Nome *</label>
            <input type="text" id="nome" v-model="form.nome" required placeholder="Mario">
          </div>

          <div class="form-group">
            <label for="cognome">Cognome *</label>
            <input type="text" id="cognome" v-model="form.cognome" required placeholder="Rossi">
          </div>

          <div class="form-group">
            <label for="email">Email *</label>
            <input type="email" id="email" v-model="form.email" required placeholder="email@esempio.com">
          </div>

          <div class="form-group">
            <label for="telefono">Telefono</label>
            <input type="tel" id="telefono" v-model="form.telefono" placeholder="+39 333...">
          </div>

          <div class="form-group full-width">
            <label for="codiceFiscale">Codice Fiscale (16 car.)</label>
            <input
                type="text"
                id="codiceFiscale"
                v-model="form.codiceFiscale"
                minlength="16"
                maxlength="16"
                class="uppercase"
                placeholder="RSSMRA80A01H501U"
            >
          </div>

          <div class="form-group full-width">
            <label for="via">Indirizzo (Via/Piazza)</label>
            <input type="text" id="via" v-model="form.indirizzo.via">
          </div>

          <div class="form-group small">
            <label for="civico">Civico</label>
            <input type="text" id="civico" v-model="form.indirizzo.civico">
          </div>

          <div class="form-group">
            <label for="comune">Comune</label>
            <input type="text" id="comune" v-model="form.indirizzo.comune">
          </div>

          <div class="form-group">
            <label for="cap">CAP</label>
            <input type="text" id="cap" v-model="form.indirizzo.cap" pattern="[0-9]{5}" placeholder="00000">
          </div>

          <div class="form-group">
            <label for="provincia">Provincia</label>
            <input type="text" id="provincia" v-model="form.indirizzo.provincia" maxlength="2" class="uppercase">
          </div>

          <div class="form-group">
            <label for="regione">Regione</label>
            <input type="text" id="regione" v-model="form.indirizzo.regione">
          </div>

          <div class="form-group">
            <label for="paese">Paese</label>
            <select id="paese" v-model="form.indirizzo.paese">
              <option value="Italia">Italia</option>
              <option value="San Marino">San Marino</option>
              <option value="Svizzera">Svizzera</option>
              <option value="Altro">Altro</option>
            </select>
          </div>
        </div>
      </fieldset>

      <fieldset>
        <legend>2. Documenti e Salute</legend>

        <div class="form-grid">
          <div class="form-group">
            <label for="tipoVisita">Tipo Visita Medica</label>
            <select id="tipoVisita" v-model="form.salute.tipoVisita">
              <option value="">-- Seleziona --</option>
              <option value="non_agonistica">Non Agonistica</option>
              <option value="agonistica">Agonistica</option>
            </select>
          </div>

          <div class="form-group">
            <label for="scadenzaVisita">Scadenza Visita</label>
            <input type="date" id="scadenzaVisita" v-model="form.salute.scadenzaVisita">
          </div>

          <div class="form-group">
            <label for="tesseraSanitaria">N. Tessera Sanitaria</label>
            <input type="text" id="tesseraSanitaria" v-model="form.salute.tesseraSanitaria">
          </div>

          <div class="form-group">
            <label for="tipoDoc">Tipo Documento</label>
            <select id="tipoDoc" v-model="form.documenti.tipo">
              <option value="CI">Carta d'Identità</option>
              <option value="PASS">Passaporto</option>
              <option value="PAT">Patente</option>
            </select>
          </div>

          <div class="form-group">
            <label for="numDoc">Numero Documento</label>
            <input type="text" id="numDoc" v-model="form.documenti.numero">
          </div>

          <div class="form-group">
            <label for="scadenzaDoc">Scadenza Documento</label>
            <input type="date" id="scadenzaDoc" v-model="form.documenti.scadenza">
          </div>

          <div class="form-group full-width">
            <label for="noteMediche">Note Mediche (Allergie/Intolleranze)</label>
            <textarea id="noteMediche" v-model="form.salute.note" rows="3"></textarea>
          </div>

          <div class="form-group full-width">
            <label for="foto">Carica Foto Atleta</label>
            <input type="file" id="foto" @change="handleFileUpload" accept="image/*">
          </div>
        </div>
      </fieldset>

      <fieldset>
        <legend>3. Amministrazione & Dati Fisici</legend>

        <div class="form-grid">
          <div class="form-group">
            <label for="gruppo">Gruppo / Specialità</label>
            <select id="gruppo" v-model="form.amministrazione.gruppo">
              <option value="">-- Seleziona --</option>
              <option value="minibasket">Minibasket</option>
              <option value="under15">Under 15</option>
              <option value="prima_squadra">Prima Squadra</option>
            </select>
          </div>

          <div class="form-group">
            <label for="tariffa">Tariffa</label>
            <select id="tariffa" v-model="form.amministrazione.tariffa">
              <option value="standard">Standard</option>
              <option value="ridotto">Ridotto</option>
              <option value="sostenitore">Sostenitore</option>
            </select>
          </div>

          <div class="form-group small">
            <label for="altezza">Altezza (cm)</label>
            <input type="number" id="altezza" v-model.number="form.fisico.altezza">
          </div>

          <div class="form-group small">
            <label for="peso">Peso (kg)</label>
            <input type="number" id="peso" v-model.number="form.fisico.peso">
          </div>

          <div class="form-group small">
            <label for="scarpe">Scarpe (EU)</label>
            <input type="number" id="scarpe" v-model.number="form.fisico.scarpe">
          </div>

          <div class="form-group">
            <label for="pantaloni">Taglia Pantaloni</label>
            <select id="pantaloni" v-model="form.fisico.tagliaPantaloni">
              <option value="XS">XS</option>
              <option value="S">S</option>
              <option value="M">M</option>
              <option value="L">L</option>
              <option value="XL">XL</option>
            </select>
          </div>

          <div class="form-group small">
            <label for="maglia">N. Maglia</label>
            <input type="number" id="maglia" v-model.number="form.amministrazione.numeroMaglia">
          </div>

          <div class="form-group">
            <label for="scuola">Scuola Frequentata</label>
            <input type="text" id="scuola" v-model="form.amministrazione.scuola">
          </div>

          <div class="form-group">
            <label for="decorrenza">Data Decorrenza</label>
            <input type="date" id="decorrenza" v-model="form.amministrazione.dataDecorrenza">
          </div>

          <div class="form-group full-width checkbox-group">
            <label class="checkbox-label">
              <input type="checkbox" v-model="form.amministrazione.isAgonista">
              Attività Agonistica
            </label>

            <label class="checkbox-label">
              <input type="checkbox" v-model="form.amministrazione.hasFratelli">
              Fratelli già iscritti (Sconto famiglia)
            </label>
          </div>
        </div>
      </fieldset>

      <div class="actions">
        <button type="submit" class="btn-submit">Registra Atleta</button>
      </div>

    </form>

    <pre style="margin-top: 20px; background: #f4f4f4; padding: 10px;">{{ form }}</pre>
  </div>
</template>

<script>
export default {
  name: "FormTesseramento",
  // Utilizzo Options API come richiesto
  data() {
    return {
      form: {
        nome: "",
        cognome: "",
        email: "",
        telefono: "",
        codiceFiscale: "",
        indirizzo: {
          via: "",
          civico: "",
          comune: "",
          provincia: "",
          regione: "",
          cap: "",
          paese: "Italia"
        },
        salute: {
          tipoVisita: "",
          scadenzaVisita: "",
          tesseraSanitaria: "",
          note: ""
        },
        documenti: {
          tipo: "CI",
          numero: "",
          scadenza: "",
          fileFoto: null // Per memorizzare il file oggetto
        },
        fisico: {
          altezza: null,
          peso: null,
          scarpe: null,
          tagliaPantaloni: "M"
        },
        amministrazione: {
          gruppo: "",
          tariffa: "standard",
          numeroMaglia: null,
          scuola: "",
          dataDecorrenza: new Date().toISOString().substr(0, 10), // Oggi come default
          isAgonista: false,
          hasFratelli: false
        }
      }
    };
  },
  methods: {
    handleFileUpload(event) {
      // Cattura il file caricato
      const file = event.target.files[0];
      if (file) {
        this.form.documenti.fileFoto = file;
        console.log("File caricato:", file.name);
      }
    },
    submitForm() {
      // Esegui qui la validazione manuale se necessario
      if (!this.form.nome || !this.form.cognome) {
        alert("Compilare i campi obbligatori.");
        return;
      }

      // Qui inseriresti la logica per inviare i dati al backend
      console.log("Dati pronti per l'invio:", this.form);
      alert("Form inviato correttamente (simulazione)!");
    }
  }
};
</script>

<style scoped>
.registration-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
}

fieldset {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 20px;
  background-color: #fff;
}

legend {
  font-weight: bold;
  font-size: 1.2rem;
  color: #2c3e50;
  padding: 0 10px;
}

/* Griglia per il layout */
.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr; /* Due colonne di default */
  gap: 15px;
}

/* Classi di utilità per la griglia */
.full-width {
  grid-column: span 2;
}

.small {
  /* Per campi piccoli come CAP o N.Civico */
  grid-column: span 1;
}

/* Stili input di base */
.form-group {
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 600;
  font-size: 0.9rem;
  margin-bottom: 5px;
  color: #555;
}

input, select, textarea {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
  width: 100%;
  box-sizing: border-box; /* Importante per padding */
}

input:focus, select:focus, textarea:focus {
  border-color: #42b983;
  outline: none;
  box-shadow: 0 0 0 2px rgba(66, 185, 131, 0.2);
}

.uppercase {
  text-transform: uppercase;
}

/* Checkbox specifici */
.checkbox-group {
  display: flex;
  gap: 20px;
  margin-top: 10px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  font-weight: normal;
  cursor: pointer;
}

.checkbox-label input {
  width: auto;
  margin-right: 8px;
}

/* Bottone */
.actions {
  text-align: right;
}

.btn-submit {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 12px 24px;
  font-size: 1rem;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-submit:hover {
  background-color: #3aa876;
}

/* Responsività per mobile */
@media (max-width: 600px) {
  .form-grid {
    grid-template-columns: 1fr; /* Una colonna su mobile */
  }

  .full-width {
    grid-column: span 1;
  }
}
</style>