<script setup>
import { ref } from 'vue'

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

const sessi = ['Maschio', 'Femmina', 'Altro']

const province = [
  'AG','AL','AN','AO','AR','AP','AT','AV','BA','BG','BI','BL','BN','BO','BR','BS','BT',
  'BZ','CA','CB','CE','CH','CL','CN','CO','CR','CS','CT','CZ','EN','FC','FE','FG','FI',
  'FM','FR','GE','GO','GR','IM','IS','KR','LC','LE','LI','LO','LT','LU','MB','MC','ME',
  'MI','MN','MO','MS','MT','NA','NO','NU','OR','PA','PC','PD','PE','PG','PI','PN','PO',
  'PR','PT','PU','PV','PZ','RA','RC','RE','RG','RI','RM','RN','RO','SA','SI','SO','SP',
  'SR','SS','SU','SV','TA','TE','TN','TO','TP','TR','TS','TV','UD','VA','VB','VC','VE',
  'VI','VR','VT','VV'
]

const comuniEsempio = [
  'Roma',
  'Milano',
  'Torino',
  'Napoli',
  'Bologna',
  'Firenze',
  'Venezia',
  'Genova',
  'Palermo',
  'Catania'
]

const cittadinanze = [
  'Italiana',
  'Francese',
  'Tedesca',
  'Spagnola',
  'Svizzera',
  'Statunitense',
  'Britannica',
  'Altra'
]
</script>

<template>
  <div class="container">
    <h2 class="title">Sei un nuovo tesserato?</h2>

    <form class="form">
      <div class="field" v-for="(label, key) in {
        nome: 'Nome',
        cognome: 'Cognome',
        dataNascita: 'Data di nascita',
        sesso: 'Sesso',
        provinciaNascita: 'Provincia di nascita',
        comuneNascita: 'Comune di nascita',
        codiceFiscale: 'Codice fiscale',
        cittadinanza: 'Cittadinanza',
        provinciaResidenza: 'Provincia di residenza',
        comuneResidenza: 'Comune di residenza',
        cap: 'CAP di residenza',
        indirizzo: 'Indirizzo di residenza',
        telefono: 'Telefono'
      }" :key="key">

        <label>
          {{ label }}
          <span v-if="key !== 'telefono'" class="required">*</span>
        </label>

        <!-- INPUT TESTO -->
        <input
          v-if="['nome','cognome','codiceFiscale','cap','indirizzo','telefono'].includes(key)"
          type="text"
          v-model="form[key]"
          :placeholder="label"
        />

        <!-- DATA -->
        <input
          v-else-if="key === 'dataNascita'"
          type="date"
          v-model="form.dataNascita"
        />

        <!-- SELECT SESSO -->
        <select v-else-if="key === 'sesso'" v-model="form.sesso">
          <option value="" disabled>Seleziona sesso</option>
          <option v-for="s in sessi" :key="s" :value="s">{{ s }}</option>
        </select>

        <!-- SELECT PROVINCE -->
        <select
          v-else-if="key.includes('provincia')"
          v-model="form[key]"
        >
          <option value="" disabled>Seleziona provincia</option>
          <option v-for="p in province" :key="p" :value="p">{{ p }}</option>
        </select>

        <!-- SELECT COMUNI -->
        <select
          v-else-if="key.includes('comune')"
          v-model="form[key]"
        >
          <option value="" disabled>Seleziona comune</option>
          <option v-for="c in comuniEsempio" :key="c" :value="c">{{ c }}</option>
        </select>

        <!-- SELECT CITTADINANZA -->
        <select
          v-else-if="key === 'cittadinanza'"
          v-model="form.cittadinanza"
        >
          <option value="" disabled>Seleziona cittadinanza</option>
          <option v-for="c in cittadinanze" :key="c" :value="c">{{ c }}</option>
        </select>
      </div>

      <div class="actions">
        <button type="button">Verifica dati</button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.container {
  max-width: 900px;
  margin: 40px auto;
  padding: 30px;
  background-color: whitesmoke;
  border-radius: 8px;
}

.title {
  margin-bottom: 30px;
  font-weight: 600;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.field {
  display: flex;
  align-items: center;
}

label {
  width: 260px;
  font-weight: 500;
}

.required {
  color: red;
  margin-left: 4px;
}

input,
select {
  flex: 1;
  padding: 10px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

input::placeholder {
  color: #aaa;
}

.actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 30px;
}

button {
  background-color: #003366;
  color: white;
  padding: 12px 26px;
  font-size: 14px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #002244;
}
</style>
