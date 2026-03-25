<script setup>
import { ref, computed } from 'vue'

/* =========================
   STATO DEL FORM
   ========================= */
const form = ref({
  nome: '',
  cognome: '',
  dataNascita: '',
  sesso: '',
  provinciaNascita: '',
  comuneNascita: '',
  codiceFiscale: '',
  cittadinanza: '',
  provinciaResidenza: '',
  comuneResidenza: '',
  cap: '',
  indirizzo: '',
  telefono: ''
})

/* =========================
   DATI STATICI
   ========================= */
const sessi = ['Maschio', 'Femmina', 'Altro']

const cittadinanze = [
  'Italiana',
  'Francese',
  'Tedesca',
  'Spagnola',
  'Rumena',
  'Altra'
]

const province = [
  'AG', 'AL', 'AN', 'AO', 'AR', 'AP', 'AT', 'AV',
  'BA', 'BT', 'BL', 'BN', 'BG', 'BI', 'BO', 'BZ',
  'BS', 'BR', 'CA', 'CL', 'CB', 'CE', 'CT', 'CZ',
  'CH', 'CO', 'CS', 'CR', 'KR', 'CN', 'EN', 'FM',
  'FE', 'FI', 'FG', 'FC', 'FR', 'GE', 'GO', 'GR',
  'IM', 'IS', 'SP', 'AQ', 'LT', 'LE', 'LC', 'LI',
  'LO', 'LU', 'MC', 'MN', 'MS', 'MT', 'ME', 'MI',
  'MO', 'MB', 'NA', 'NO', 'NU', 'OR', 'PD', 'PA',
  'PR', 'PV', 'PG', 'PU', 'PE', 'PC', 'PI', 'PT',
  'PN', 'PZ', 'PO', 'RG', 'RA', 'RC', 'RE', 'RI',
  'RN', 'RM', 'RO', 'SA', 'SS', 'SV', 'SI', 'SR',
  'SO', 'SU', 'TA', 'TE', 'TR', 'TO', 'TP', 'TN',
  'TV', 'TS', 'UD', 'VA', 'VE', 'VB', 'VC', 'VR',
  'VV', 'VI', 'VT'
]

/* =========================
   COMUNI (SEMPLIFICATO)
   ========================= */
const comuniPerProvincia = {
  RM: ['Roma', 'Fiumicino', 'Tivoli', 'Ciampino'],
  MI: ['Milano', 'Sesto San Giovanni', 'Rho', 'Legnano'],
  TO: ['Torino', 'Moncalieri', 'Rivoli'],
  NA: ['Napoli', 'Pozzuoli', 'Giugliano in Campania'],
  FI: ['Firenze', 'Scandicci', 'Empoli']
}

const comuniNascita = computed(() =>
  comuniPerProvincia[form.value.provinciaNascita] || []
)

const comuniResidenza = computed(() =>
  comuniPerProvincia[form.value.provinciaResidenza] || []
)
</script>

<template>
  <div class="page">
    <form class="form">
      <h2 class="title">Sei un nuovo tesserato?</h2>

      <!-- Campo -->
      <div class="field">
        <label>Nome <span class="required">*</span></label>
        <input v-model="form.nome" type="text" placeholder="Nome" />
      </div>

      <div class="field">
        <label>Cognome <span class="required">*</span></label>
        <input v-model="form.cognome" type="text" placeholder="Cognome" />
      </div>

      <div class="field">
        <label>Data di nascita <span class="required">*</span></label>
        <input v-model="form.dataNascita" type="date" />
      </div>

      <div class="field">
        <label>Sesso <span class="required">*</span></label>
        <select v-model="form.sesso">
          <option value="">Seleziona</option>
          <option v-for="s in sessi" :key="s" :value="s">{{ s }}</option>
        </select>
      </div>

      <div class="field">
        <label>Provincia di nascita <span class="required">*</span></label>
        <select v-model="form.provinciaNascita">
          <option value="">Seleziona</option>
          <option v-for="p in province" :key="p" :value="p">{{ p }}</option>
        </select>
      </div>

      <div class="field">
        <label>Comune di nascita <span class="required">*</span></label>
        <select v-model="form.comuneNascita">
          <option value="">Seleziona</option>
          <option v-for="c in comuniNascita" :key="c" :value="c">{{ c }}</option>
        </select>
      </div>

      <div class="field">
        <label>Codice fiscale <span class="required">*</span></label>
        <input v-model="form.codiceFiscale" type="text" placeholder="Codice fiscale" />
      </div>

      <div class="field">
        <label>Cittadinanza <span class="required">*</span></label>
        <select v-model="form.cittadinanza">
          <option value="">Seleziona</option>
          <option v-for="c in cittadinanze" :key="c" :value="c">{{ c }}</option>
        </select>
      </div>

      <div class="field">
        <label>Provincia di residenza <span class="required">*</span></label>
        <select v-model="form.provinciaResidenza">
          <option value="">Seleziona</option>
          <option v-for="p in province" :key="p" :value="p">{{ p }}</option>
        </select>
      </div>

      <div class="field">
        <label>Comune di residenza <span class="required">*</span></label>
        <select v-model="form.comuneResidenza">
          <option value="">Seleziona</option>
          <option v-for="c in comuniResidenza" :key="c" :value="c">{{ c }}</option>
        </select>
      </div>

      <div class="field">
        <label>CAP <span class="required">*</span></label>
        <input v-model="form.cap" type="text" placeholder="CAP" />
      </div>

      <div class="field">
        <label>Indirizzo <span class="required">*</span></label>
        <input v-model="form.indirizzo" type="text" placeholder="Indirizzo di residenza" />
      </div>

      <div class="field">
        <label>Telefono</label>
        <input v-model="form.telefono" type="text" placeholder="Telefono (opzionale)" />
      </div>

      <div class="actions">
        <button type="button">Verifica dati</button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.page {
  display: flex;
  justify-content: center;
  padding: 40px;
  background-color: #f5f5f5;
}

.form {
  width: 100%;
  max-width: 700px;
  background-color: whitesmoke;
  padding: 30px;
  border-radius: 6px;
}

.title {
  margin-bottom: 30px;
}

.field {
  display: grid;
  grid-template-columns: 220px 1fr;
  align-items: center;
  margin-bottom: 15px;
}

label {
  font-weight: 500;
}

.required {
  color: red;
}

input,
select {
  width: 100%;
  padding: 8px 10px;
  font-size: 14px;
}

.actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

button {
  background-color: #0b3c78;
  color: white;
  padding: 10px 20px;
  border: none;
  font-size: 15px;
  cursor: pointer;
  border-radius: 4px;
}

button:hover {
  background-color: #092f5e;
}
</style>
