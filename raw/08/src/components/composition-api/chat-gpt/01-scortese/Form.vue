<script setup>
const provinces = [
  'AG','AL','AN','AO','AR','AP','AT','AV','BA','BT','BL','BN','BG','BI','BO','BZ',
  'BS','BR','CA','CL','CB','CE','CT','CZ','CH','CO','CS','CR','KR','CN','EN','FM',
  'FE','FI','FG','FC','FR','GE','GO','GR','IM','IS','SP','AQ','LT','LE','LC','LI',
  'LO','LU','MC','MN','MS','MT','ME','MI','MO','MB','NA','NO','NU','OR','PD','PA',
  'PR','PV','PG','PU','PE','PC','PI','PT','PN','PZ','PO','RG','RA','RC','RE','RI',
  'RN','RM','RO','SA','SS','SV','SI','SR','SO','TA','TE','TR','TO','TP','TN','TV',
  'TS','UD','VA','VE','VB','VC','VR','VV','VI','VT'
]

const comuniEsempio = [
  'Roma', 'Milano', 'Torino', 'Napoli', 'Bologna', 'Firenze', 'Genova',
  'Palermo', 'Catania', 'Bari', 'Venezia', 'Verona'
]

const fields = [
  { name: 'nome', label: 'Nome', type: 'text', required: true, placeholder: 'Inserisci il nome' },
  { name: 'cognome', label: 'Cognome', type: 'text', required: true, placeholder: 'Inserisci il cognome' },
  { name: 'dataNascita', label: 'Data di nascita', type: 'date', required: true },
  { name: 'sesso', label: 'Sesso', type: 'select', required: true, options: ['Maschio', 'Femmina', 'Altro'] },
  { name: 'provNascita', label: 'Provincia di nascita', type: 'select', required: true, options: provinces },
  { name: 'comNascita', label: 'Comune di nascita', type: 'select', required: true, options: comuniEsempio },
  { name: 'cf', label: 'Codice fiscale', type: 'text', required: true, placeholder: 'Inserisci il codice fiscale' },
  { name: 'cittadinanza', label: 'Cittadinanza', type: 'select', required: true, options: ['Italiana', 'UE', 'Extra UE'] },
  { name: 'provRes', label: 'Provincia di residenza', type: 'select', required: true, options: provinces },
  { name: 'comRes', label: 'Comune di residenza', type: 'select', required: true, options: comuniEsempio },
  { name: 'cap', label: 'CAP di residenza', type: 'text', required: true, placeholder: 'Inserisci il CAP' },
  { name: 'indirizzo', label: 'Indirizzo di residenza', type: 'text', required: true, placeholder: 'Inserisci l’indirizzo' },
  { name: 'telefono', label: 'Telefono', type: 'text', required: false, placeholder: 'Inserisci il telefono' }
]
</script>

<template>
  <div class="page">
    <h2 class="title">Sei un nuovo tesserato?</h2>

    <form class="form">
      <div class="row" v-for="field in fields" :key="field.name">
        <label :for="field.name">
          {{ field.label }}
          <span v-if="field.required" class="required">*</span>
        </label>

        <input
          v-if="field.type === 'text'"
          :id="field.name"
          type="text"
          :placeholder="field.placeholder"
        />

        <input
          v-else-if="field.type === 'date'"
          :id="field.name"
          type="date"
        />

        <select v-else :id="field.name">
          <option value="" disabled selected>Seleziona</option>
          <option v-for="opt in field.options" :key="opt" :value="opt">
            {{ opt }}
          </option>
        </select>
      </div>

      <div class="actions">
        <button type="button">Verifica dati</button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.page {
  padding: 40px;
  background-color: whitesmoke;
  min-height: 100vh;
}

.title {
  margin-bottom: 20px;
}

.form {
  background-color: #f5f5f5;
  padding: 30px;
  max-width: 700px;
}

.row {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

label {
  width: 220px;
  font-weight: 500;
}

.required {
  color: red;
  margin-left: 4px;
}

input,
select {
  flex: 1;
  height: 38px;
  padding: 6px 10px;
  font-size: 14px;
}

.actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 25px;
}

button {
  background-color: #0b2a5a;
  color: white;
  border: none;
  padding: 10px 24px;
  font-size: 15px;
  cursor: pointer;
}
</style>
