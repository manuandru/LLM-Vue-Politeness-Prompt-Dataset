<template>
  <div class="form-wrapper">
    <h2 class="form-title">Sei un nuovo tesserato?</h2>

    <form class="form-container">
      <div
        v-for="field in fields"
        :key="field.key"
        class="form-row"
      >
        <label class="form-label">
          {{ field.label }}
          <span v-if="field.required" class="required">*</span>
        </label>

        <!-- INPUT TEXT -->
        <input
          v-if="field.type === 'text'"
          type="text"
          class="form-input"
          :placeholder="field.placeholder"
          v-model="form[field.key]"
        />

        <!-- DATE -->
        <input
          v-else-if="field.type === 'date'"
          type="date"
          class="form-input"
          v-model="form[field.key]"
        />

        <!-- SELECT -->
        <select
          v-else-if="field.type === 'select'"
          class="form-input"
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

      <div class="form-actions">
        <button type="button" class="submit-button">
          Verifica dati
        </button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "Form",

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
          options: ["Maschio", "Femmina", "Altro"],
          required: true
        },
        {
          key: "provinciaNascita",
          label: "Provincia di nascita",
          type: "select",
          options: ["MI", "RM", "TO", "NA", "FI", "BO", "VE"],
          required: true
        },
        {
          key: "comuneNascita",
          label: "Comune di nascita",
          type: "select",
          options: ["Milano", "Roma", "Torino", "Napoli", "Firenze", "Bologna", "Venezia"],
          required: true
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
          options: ["Italiana", "Francese", "Tedesca", "Spagnola", "Altro"],
          required: true
        },
        {
          key: "provinciaResidenza",
          label: "Provincia di residenza",
          type: "select",
          options: ["MI", "RM", "TO", "NA", "FI", "BO", "VE"],
          required: true
        },
        {
          key: "comuneResidenza",
          label: "Comune di residenza",
          type: "select",
          options: ["Milano", "Roma", "Torino", "Napoli", "Firenze", "Bologna", "Venezia"],
          required: true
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
          placeholder: "Via, numero civico",
          required: true
        },
        {
          key: "telefono",
          label: "Telefono",
          type: "text",
          placeholder: "Inserisci il telefono",
          required: false
        }
      ]
    };
  }
};
</script>

<style scoped>
.form-wrapper {
  background-color: whitesmoke;
  padding: 24px;
  max-width: 700px;
  margin: 0 auto;
  border-radius: 6px;
}

.form-title {
  margin-bottom: 24px;
  font-size: 20px;
  font-weight: 600;
}

.form-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-row {
  display: flex;
  align-items: center;
  gap: 16px;
}

.form-label {
  width: 220px;
  font-weight: 500;
}

.required {
  color: red;
  margin-left: 4px;
}

.form-input {
  flex: 1;
  padding: 8px 10px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 24px;
}

.submit-button {
  background-color: #0b3c6d;
  color: white;
  padding: 10px 24px;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
}

.submit-button:hover {
  background-color: #092f55;
}
</style>
