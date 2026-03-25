<template>
  <div class="app-container">
    <h2 class="title">Sei un nuovo tesserato?</h2>

    <form class="form-container">
      <div class="form-row" v-for="field in fields" :key="field.key">
        <label :for="field.key">
          {{ field.label }}
          <span v-if="field.required" class="required">*</span>
        </label>

        <!-- Input di testo -->
        <input
          v-if="field.type === 'text'"
          :id="field.key"
          type="text"
          :placeholder="field.placeholder"
          v-model="form[field.key]"
        />

        <!-- Date picker -->
        <input
          v-else-if="field.type === 'date'"
          :id="field.key"
          type="date"
          v-model="form[field.key]"
        />

        <!-- Select -->
        <select
          v-else-if="field.type === 'select'"
          :id="field.key"
          v-model="form[field.key]"
        >
          <option value="" disabled>
            Seleziona {{ field.label.toLowerCase() }}
          </option>
          <option
            v-for="option in field.options"
            :key="option"
            :value="option"
          >
            {{ option }}
          </option>
        </select>
      </div>

      <div class="button-row">
        <button type="button">Verifica dati</button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      form: {
        nome: "",
        cognome: "",
        dataNascita: "",
        sesso: "",
        provinciaNascita: "",
        comuneNascita: "",
        codiceFiscale: "",
        cittadinanza: "",
        provinciaResidenza: "",
        comuneResidenza: "",
        cap: "",
        indirizzo: "",
        telefono: ""
      },
      fields: [
        {
          key: "nome",
          label: "Nome",
          type: "text",
          placeholder: "Inserisci il nome",
          required: true
        },
        {
          key: "cognome",
          label: "Cognome",
          type: "text",
          placeholder: "Inserisci il cognome",
          required: true
        },
        {
          key: "dataNascita",
          label: "Data di nascita",
          type: "date",
          required: true
        },
        {
          key: "sesso",
          label: "Sesso",
          type: "select",
          required: true,
          options: ["Maschio", "Femmina", "Altro"]
        },
        {
          key: "provinciaNascita",
          label: "Provincia di nascita",
          type: "select",
          required: true,
          options: ["RM", "MI", "TO", "NA", "FI", "BO", "VE", "BA", "PA", "CT"]
        },
        {
          key: "comuneNascita",
          label: "Comune di nascita",
          type: "select",
          required: true,
          options: [
            "Roma",
            "Milano",
            "Torino",
            "Napoli",
            "Firenze",
            "Bologna",
            "Venezia",
            "Bari",
            "Palermo",
            "Catania"
          ]
        },
        {
          key: "codiceFiscale",
          label: "Codice fiscale",
          type: "text",
          placeholder: "Inserisci il codice fiscale",
          required: true
        },
        {
          key: "cittadinanza",
          label: "Cittadinanza",
          type: "select",
          required: true,
          options: [
            "Italiana",
            "Francese",
            "Tedesca",
            "Spagnola",
            "Inglese",
            "Statunitense",
            "Altra"
          ]
        },
        {
          key: "provinciaResidenza",
          label: "Provincia di residenza",
          type: "select",
          required: true,
          options: ["RM", "MI", "TO", "NA", "FI", "BO", "VE", "BA", "PA", "CT"]
        },
        {
          key: "comuneResidenza",
          label: "Comune di residenza",
          type: "select",
          required: true,
          options: [
            "Roma",
            "Milano",
            "Torino",
            "Napoli",
            "Firenze",
            "Bologna",
            "Venezia",
            "Bari",
            "Palermo",
            "Catania"
          ]
        },
        {
          key: "cap",
          label: "CAP di residenza",
          type: "text",
          placeholder: "Inserisci il CAP",
          required: true
        },
        {
          key: "indirizzo",
          label: "Indirizzo di residenza",
          type: "text",
          placeholder: "Via / Piazza e numero civico",
          required: true
        },
        {
          key: "telefono",
          label: "Telefono",
          type: "text",
          placeholder: "Inserisci il numero di telefono",
          required: false
        }
      ]
    };
  }
};
</script>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 40px auto;
  font-family: Arial, Helvetica, sans-serif;
}

.title {
  margin-bottom: 20px;
}

.form-container {
  background-color: whitesmoke;
  padding: 30px;
  border-radius: 6px;
}

.form-row {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
}

label {
  width: 220px;
  font-weight: 600;
}

.required {
  color: red;
  margin-left: 4px;
}

input,
select {
  flex: 1;
  padding: 8px 10px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

input::placeholder {
  color: #999;
}

.button-row {
  display: flex;
  justify-content: flex-end;
  margin-top: 25px;
}

button {
  background-color: #003366;
  color: white;
  padding: 10px 22px;
  border: none;
  border-radius: 4px;
  font-size: 15px;
  cursor: pointer;
}

button:hover {
  background-color: #002244;
}
</style>
