<template>
  <div class="form-container">
    <h1>Modulo di Registrazione</h1>

    <form @submit.prevent="handleSubmit">
      <!-- Sezione 1: Contatti -->
      <section class="form-section">
        <h2>Sezione 1 - Dati di Contatto</h2>

        <div class="form-row">
          <div class="form-group">
            <label for="nome">Nome <span class="required">*</span></label>
            <input
                type="text"
                id="nome"
                v-model="formData.nome"
                required
                :class="{ error: errors.nome }"
            />
            <span v-if="errors.nome" class="error-message">{{ errors.nome }}</span>
          </div>

          <div class="form-group">
            <label for="cognome">Cognome <span class="required">*</span></label>
            <input
                type="text"
                id="cognome"
                v-model="formData.cognome"
                required
                :class="{ error: errors.cognome }"
            />
            <span v-if="errors.cognome" class="error-message">{{ errors.cognome }}</span>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group flex-2">
            <label for="indirizzo">Indirizzo</label>
            <input type="text" id="indirizzo" v-model="formData.indirizzo" />
          </div>

          <div class="form-group">
            <label for="civico">Civico</label>
            <input type="number" id="civico" v-model.number="formData.civico" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="comune">Comune</label>
            <input type="text" id="comune" v-model="formData.comune" />
          </div>

          <div class="form-group">
            <label for="cap">CAP</label>
            <input
                type="text"
                id="cap"
                v-model="formData.cap"
                maxlength="5"
                pattern="\d{5}"
                :class="{ error: errors.cap }"
            />
            <span v-if="errors.cap" class="error-message">{{ errors.cap }}</span>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="provincia">Provincia</label>
            <input type="text" id="provincia" v-model="formData.provincia" />
          </div>

          <div class="form-group">
            <label for="regione">Regione</label>
            <input type="text" id="regione" v-model="formData.regione" />
          </div>

          <div class="form-group">
            <label for="paese">Paese</label>
            <select id="paese" v-model="formData.paese">
              <option value="">Seleziona...</option>
              <option value="IT">Italia</option>
              <option value="CH">Svizzera</option>
              <option value="FR">Francia</option>
              <option value="DE">Germania</option>
              <option value="ES">Spagna</option>
              <option value="UK">Regno Unito</option>
              <option value="US">Stati Uniti</option>
            </select>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="email">Email</label>
            <input
                type="email"
                id="email"
                v-model="formData.email"
                :class="{ error: errors.email }"
            />
            <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
          </div>

          <div class="form-group">
            <label for="telefono">Telefono</label>
            <input type="tel" id="telefono" v-model="formData.telefono" />
          </div>
        </div>

        <div class="form-group">
          <label for="codiceFiscale">Codice Fiscale</label>
          <input
              type="text"
              id="codiceFiscale"
              v-model="formData.codiceFiscale"
              maxlength="16"
              :class="{ error: errors.codiceFiscale }"
          />
          <span v-if="errors.codiceFiscale" class="error-message">{{ errors.codiceFiscale }}</span>
        </div>
      </section>

      <!-- Sezione 2: Documenti -->
      <section class="form-section">
        <h2>Sezione 2 - Documenti</h2>

        <div class="form-row">
          <div class="form-group">
            <label for="tipoVisita">Tipo Visita</label>
            <select id="tipoVisita" v-model="formData.tipoVisita">
              <option value="">Seleziona...</option>
              <option value="agonistica">Agonistica</option>
              <option value="non_agonistica">Non Agonistica</option>
              <option value="no">No</option>
            </select>
          </div>

          <div class="form-group">
            <label for="scadenzaVisita">Scadenza Visita</label>
            <input type="date" id="scadenzaVisita" v-model="formData.scadenzaVisita" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="tipoDocumento">Tipo Documento</label>
            <select id="tipoDocumento" v-model="formData.tipoDocumento">
              <option value="">Seleziona...</option>
              <option value="patente">Patente</option>
              <option value="ci">Carta d'Identità</option>
              <option value="passaporto">Passaporto</option>
            </select>
          </div>

          <div class="form-group">
            <label for="numeroDocumento">Numero Documento</label>
            <input type="text" id="numeroDocumento" v-model="formData.numeroDocumento" />
          </div>

          <div class="form-group">
            <label for="scadenzaDocumento">Scadenza Documento</label>
            <input type="date" id="scadenzaDocumento" v-model="formData.scadenzaDocumento" />
          </div>
        </div>

        <div class="form-group">
          <label for="numeroTessera">Numero Tessera Sanitaria</label>
          <input type="text" id="numeroTessera" v-model="formData.numeroTessera" />
        </div>

        <div class="form-group">
          <label for="noteMediche">Note Mediche (Allergie/Intolleranze)</label>
          <textarea
              id="noteMediche"
              v-model="formData.noteMediche"
              rows="3"
          ></textarea>
        </div>

        <div class="form-group">
          <label for="fotoProfilo">Upload Foto Profilo</label>
          <input
              type="file"
              id="fotoProfilo"
              @change="handleFileUpload"
              accept="image/*"
          />
          <span v-if="formData.fotoProfilo" class="file-info">
            File selezionato: {{ formData.fotoProfilo.name }}
          </span>
        </div>
      </section>

      <!-- Sezione 3: Dati Tecnici -->
      <section class="form-section">
        <h2>Sezione 3 - Dati Tecnici</h2>

        <div class="form-row">
          <div class="form-group">
            <label for="gruppo">Gruppo</label>
            <select id="gruppo" v-model="formData.gruppo">
              <option value="">Seleziona...</option>
              <option value="principianti">Principianti</option>
              <option value="intermedi">Intermedi</option>
              <option value="avanzati">Avanzati</option>
              <option value="agonisti">Agonisti</option>
            </select>
          </div>

          <div class="form-group">
            <label for="specialita">Specialità</label>
            <select id="specialita" v-model="formData.specialita">
              <option value="">Seleziona...</option>
              <option value="sci_alpino">Sci Alpino</option>
              <option value="sci_fondo">Sci di Fondo</option>
              <option value="snowboard">Snowboard</option>
              <option value="freestyle">Freestyle</option>
            </select>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="altezza">Altezza (cm)</label>
            <input type="number" id="altezza" v-model.number="formData.altezza" min="0" />
          </div>

          <div class="form-group">
            <label for="peso">Peso (kg)</label>
            <input type="number" id="peso" v-model.number="formData.peso" min="0" step="0.1" />
          </div>

          <div class="form-group">
            <label for="numeroScarpa">N. Scarpa</label>
            <input type="number" id="numeroScarpa" v-model.number="formData.numeroScarpa" min="0" step="0.5" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="numeroMaglia">N. Maglia</label>
            <input type="number" id="numeroMaglia" v-model.number="formData.numeroMaglia" min="0" />
          </div>

          <div class="form-group">
            <label for="tagliaPantaloni">Taglia Pantaloni</label>
            <select id="tagliaPantaloni" v-model="formData.tagliaPantaloni">
              <option value="">Seleziona...</option>
              <option value="xs">XS</option>
              <option value="s">S</option>
              <option value="m">M</option>
              <option value="l">L</option>
              <option value="xl">XL</option>
              <option value="xxl">XXL</option>
            </select>
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="tariffa">Tariffa</label>
            <select id="tariffa" v-model="formData.tariffa">
              <option value="">Seleziona...</option>
              <option value="base">Base</option>
              <option value="intermedia">Intermedia</option>
              <option value="premium">Premium</option>
              <option value="famiglia">Famiglia</option>
            </select>
          </div>

          <div class="form-group">
            <label for="credito">Credito (€)</label>
            <input type="number" id="credito" v-model.number="formData.credito" min="0" step="0.01" />
          </div>

          <div class="form-group">
            <label for="decorrenza">Decorrenza</label>
            <input type="date" id="decorrenza" v-model="formData.decorrenza" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group checkbox-group">
            <label>
              <input type="checkbox" v-model="formData.agonistica" />
              Agonistica
            </label>
          </div>

          <div class="form-group checkbox-group">
            <label>
              <input type="checkbox" v-model="formData.fratelliIscritti" />
              Fratelli iscritti
            </label>
          </div>
        </div>

        <div class="form-group">
          <label for="scuola">Scuola</label>
          <input type="text" id="scuola" v-model="formData.scuola" />
        </div>

        <div class="form-group">
          <label for="noteGeneriche">Note Generiche</label>
          <textarea
              id="noteGeneriche"
              v-model="formData.noteGeneriche"
              rows="4"
          ></textarea>
        </div>
      </section>

      <div class="form-actions">
        <button type="button" @click="resetForm" class="btn-secondary">Reset</button>
        <button type="submit" class="btn-primary">Invia</button>
      </div>
    </form>

    <!-- Debug: mostra i dati reattivi -->
    <details class="debug-section">
      <summary>Debug: Dati del Form (reattivi)</summary>
      <pre>{{ JSON.stringify(formData, null, 2) }}</pre>
    </details>
  </div>
</template>

<script setup>
import { reactive, watch } from 'vue'

const formData = reactive({
  // Sezione 1: Contatti
  nome: '',
  cognome: '',
  indirizzo: '',
  civico: null,
  comune: '',
  cap: '',
  provincia: '',
  regione: '',
  paese: '',
  email: '',
  telefono: '',
  codiceFiscale: '',

  // Sezione 2: Documenti
  tipoVisita: '',
  scadenzaVisita: '',
  tipoDocumento: '',
  numeroDocumento: '',
  scadenzaDocumento: '',
  numeroTessera: '',
  noteMediche: '',
  fotoProfilo: null,

  // Sezione 3: Dati Tecnici
  gruppo: '',
  specialita: '',
  altezza: null,
  peso: null,
  numeroScarpa: null,
  numeroMaglia: null,
  tagliaPantaloni: '',
  tariffa: '',
  credito: null,
  decorrenza: '',
  agonistica: false,
  fratelliIscritti: false,
  scuola: '',
  noteGeneriche: ''
})

const errors = reactive({
  nome: '',
  cognome: '',
  email: '',
  cap: '',
  codiceFiscale: ''
})

// Validazione reattiva
watch(() => formData.email, (newVal) => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (newVal && !emailRegex.test(newVal)) {
    errors.email = 'Email non valida'
  } else {
    errors.email = ''
  }
})

watch(() => formData.cap, (newVal) => {
  if (newVal && !/^\d{5}$/.test(newVal)) {
    errors.cap = 'Il CAP deve contenere 5 cifre'
  } else {
    errors.cap = ''
  }
})

watch(() => formData.codiceFiscale, (newVal) => {
  if (newVal && newVal.length !== 16) {
    errors.codiceFiscale = 'Il Codice Fiscale deve contenere 16 caratteri'
  } else {
    errors.codiceFiscale = ''
  }
})

const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    formData.fotoProfilo = file
  }
}

const handleSubmit = () => {
  // Validazione campi obbligatori
  errors.nome = formData.nome ? '' : 'Campo obbligatorio'
  errors.cognome = formData.cognome ? '' : 'Campo obbligatorio'

  if (!errors.nome && !errors.cognome && !errors.email && !errors.cap && !errors.codiceFiscale) {
    console.log('Form valido! Dati:', formData)
    alert('Form inviato con successo! (controlla la console per i dati)')
  } else {
    alert('Compila tutti i campi obbligatori correttamente')
  }
}

const resetForm = () => {
  Object.keys(formData).forEach(key => {
    if (typeof formData[key] === 'boolean') {
      formData[key] = false
    } else if (typeof formData[key] === 'number') {
      formData[key] = null
    } else {
      formData[key] = ''
    }
  })
  formData.fotoProfilo = null

  // Reset errori
  Object.keys(errors).forEach(key => {
    errors[key] = ''
  })
}
</script>

<style scoped>
.form-container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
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
  border: 1px solid #e0e0e0;
}

.form-section h2 {
  color: #34495e;
  font-size: 1.4em;
  margin-bottom: 20px;
  border-bottom: 2px solid #3498db;
  padding-bottom: 10px;
}

.form-row {
  display: flex;
  gap: 15px;
  margin-bottom: 15px;
}

.form-group {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-width: 0;
}

.form-group.flex-2 {
  flex: 2;
}

.form-group label {
  font-weight: 600;
  margin-bottom: 5px;
  color: #555;
  font-size: 0.95em;
}

.required {
  color: #e74c3c;
}

.form-group input,
.form-group select,
.form-group textarea {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1em;
  transition: border-color 0.3s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #3498db;
  box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.1);
}

.form-group input.error {
  border-color: #e74c3c;
}

.error-message {
  color: #e74c3c;
  font-size: 0.85em;
  margin-top: 5px;
}

.checkbox-group {
  flex-direction: row;
  align-items: center;
}

.checkbox-group label {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 0;
  cursor: pointer;
  font-weight: 500;
}

.checkbox-group input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.file-info {
  font-size: 0.9em;
  color: #27ae60;
  margin-top: 5px;
}

.form-actions {
  display: flex;
  gap: 15px;
  justify-content: flex-end;
  margin-top: 30px;
}

.btn-primary,
.btn-secondary {
  padding: 12px 30px;
  border: none;
  border-radius: 5px;
  font-size: 1em;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-primary {
  background-color: #3498db;
  color: white;
}

.btn-primary:hover {
  background-color: #2980b9;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.btn-secondary {
  background-color: #95a5a6;
  color: white;
}

.btn-secondary:hover {
  background-color: #7f8c8d;
}

.debug-section {
  margin-top: 30px;
  padding: 15px;
  background: #ecf0f1;
  border-radius: 5px;
  border: 1px solid #bdc3c7;
}

.debug-section summary {
  cursor: pointer;
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 10px;
}

.debug-section pre {
  background: white;
  padding: 15px;
  border-radius: 4px;
  overflow-x: auto;
  font-size: 0.85em;
}

@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
  }

  .form-container {
    padding: 10px;
  }

  .form-section {
    padding: 15px;
  }
}
</style>