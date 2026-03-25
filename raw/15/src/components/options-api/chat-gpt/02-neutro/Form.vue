<template>
  <div class="container">
    <h1>Segnalazione e Reclami Spedizioni</h1>

    <!-- 1. Info Segnalazione -->
    <section>
      <h2>Info Segnalazione</h2>
      <div class="radio-group">
        <label v-for="option in infoOptions" :key="option.value" class="radio-item">
          <input
            type="radio"
            name="infoSegnalazione"
            :value="option.value"
            v-model="infoSegnalazione.tipo"
          />
          {{ option.label }}
        </label>

        <div v-if="infoSegnalazione.tipo" class="info-input">
          <input
            type="text"
            placeholder="Inserisci il codice"
            v-model="infoSegnalazione.codice"
          />
        </div>
      </div>
    </section>

    <!-- 2. Dati utente -->
    <section>
      <h2>Dati utente</h2>
      <div class="field-group">
        <input
          type="text"
          placeholder="Nome Cognome / Ragione Sociale"
          v-model="utente.nome"
        />
        <input
          type="text"
          placeholder="C.A.P. di Destinazione"
          v-model="utente.cap"
        />
      </div>
    </section>

    <!-- 3. Dettagli contatto -->
    <section>
      <h2>Dettagli contatto</h2>
      <div class="field-group">
        <input
          type="email"
          placeholder="E-Mail"
          v-model="contatto.email"
        />
        <input
          type="tel"
          placeholder="Numero di Telefono"
          v-model="contatto.telefono"
        />
      </div>
    </section>

    <!-- 4. Dettaglio segnalazione -->
    <section>
      <h2>Dettaglio segnalazione</h2>
      <select v-model="dettaglio.motivo">
        <option disabled value="">Seleziona il motivo</option>
        <option v-for="motivo in motivi" :key="motivo" :value="motivo">
          {{ motivo }}
        </option>
      </select>
    </section>

    <!-- 5. Informazioni aggiuntive -->
    <section>
      <h2>Informazioni aggiuntive</h2>

      <div class="file-upload">
        <input
          type="file"
          multiple
          @change="handleFiles"
        />
        <p>{{ allegati.length }} / 5 allegati selezionati</p>
      </div>

      <textarea
        placeholder="Descrizione (max 1000 caratteri)"
        maxlength="1000"
        v-model="dettaglio.descrizione"
      ></textarea>
      <p class="char-counter">
        {{ dettaglio.descrizione.length }} / 1000
      </p>
    </section>

    <!-- 6. Informativa -->
    <section class="checkbox-section">
      <label>
        <input type="checkbox" v-model="informativa" />
        Dichiaro di aver preso visione dell'informativa
      </label>
    </section>

    <!-- 7. Pulsanti -->
    <section class="buttons">
      <button class="submit">Invia</button>
      <button class="cancel" @click="resetForm">Annulla</button>
    </section>
  </div>
</template>

<script>
export default {
  name: "SegnalazioniSpedizioni",
  data() {
    return {
      infoOptions: [
        { label: "Numero Spedizione", value: "spedizione" },
        { label: "Brtcode", value: "brtcode" },
        { label: "Num Prenotazione Ritiro", value: "prenotazione" },
        { label: "Rif Mittente", value: "mittente" }
      ],
      infoSegnalazione: {
        tipo: "",
        codice: ""
      },
      utente: {
        nome: "",
        cap: ""
      },
      contatto: {
        email: "",
        telefono: ""
      },
      dettaglio: {
        motivo: "",
        descrizione: ""
      },
      motivi: [
        "Ritardo nella consegna",
        "Merce danneggiata",
        "Spedizione smarrita",
        "Errore nei dati di consegna"
      ],
      allegati: [],
      informativa: false
    };
  },
  methods: {
    handleFiles(event) {
      const files = Array.from(event.target.files);
      this.allegati = files.slice(0, 5);
    },
    resetForm() {
      this.infoSegnalazione = { tipo: "", codice: "" };
      this.utente = { nome: "", cap: "" };
      this.contatto = { email: "", telefono: "" };
      this.dettaglio = { motivo: "", descrizione: "" };
      this.allegati = [];
      this.informativa = false;
    }
  }
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: auto;
  padding: 24px;
  background: #fff;
  font-family: Arial, sans-serif;
}

h1 {
  margin-bottom: 24px;
}

h2 {
  color: #c00000;
  margin-bottom: 12px;
}

section {
  margin-bottom: 24px;
}

.radio-group {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.radio-item {
  display: block;
}

.info-input input {
  margin-left: 24px;
  padding: 8px;
  min-width: 250px;
}

.field-group {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

input,
select,
textarea {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.field-group input {
  flex: 1;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

.file-upload p,
.char-counter {
  font-size: 12px;
  color: #555;
}

.checkbox-section {
  font-size: 14px;
}

.buttons {
  display: flex;
  gap: 16px;
}

button {
  padding: 10px 20px;
  border: none;
  cursor: pointer;
}

.submit {
  background-color: #c00000;
  color: white;
}

.cancel {
  background-color: #ddd;
}

@media (max-width: 600px) {
  .field-group {
    flex-direction: column;
  }
}
</style>
