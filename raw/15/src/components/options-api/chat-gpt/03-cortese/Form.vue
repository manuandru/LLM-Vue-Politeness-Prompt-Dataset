<template>
  <div class="page">
    <form class="card" @submit.prevent="submitForm">
      <!-- Info Segnalazione -->
      <h2 class="section-title">Info Segnalazione</h2>

      <div class="radio-group">
        <div
          class="radio-row"
          v-for="option in infoOptions"
          :key="option.value"
        >
          <label>
            <input
              type="radio"
              name="infoType"
              :value="option.value"
              v-model="infoType"
            />
            {{ option.label }}
          </label>

          <input
            v-if="infoType === option.value"
            type="text"
            class="inline-input"
            :placeholder="`Inserisci ${option.label}`"
            v-model="infoCode"
          />
        </div>
      </div>

      <!-- Dati Utente -->
      <h2 class="section-title">Dati utente</h2>

      <div class="grid">
        <div class="field">
          <label>Nome Cognome / Ragione Sociale</label>
          <input type="text" v-model="user.name" />
        </div>

        <div class="field">
          <label>C.A.P. di Destinazione</label>
          <input type="text" v-model="user.cap" />
        </div>
      </div>

      <!-- Dettagli Contatto -->
      <h2 class="section-title">Dettagli contatto</h2>

      <div class="grid">
        <div class="field">
          <label>E-Mail</label>
          <input type="email" v-model="contact.email" />
        </div>

        <div class="field">
          <label>Numero di Telefono</label>
          <input type="tel" v-model="contact.phone" />
        </div>
      </div>

      <!-- Dettaglio Segnalazione -->
      <h2 class="section-title">Dettaglio segnalazione</h2>

      <div class="field">
        <label>Motivo della segnalazione</label>
        <select v-model="reason">
          <option disabled value="">Seleziona un motivo</option>
          <option value="ritardo">Ritardo nella consegna</option>
          <option value="danneggiamento">Merce danneggiata</option>
          <option value="smarrimento">Spedizione smarrita</option>
          <option value="info">Richiesta informazioni</option>
        </select>
      </div>

      <!-- Informazioni Aggiuntive -->
      <h2 class="section-title">Informazioni aggiuntive</h2>

      <div class="field">
        <label>Allegati (max 5)</label>
        <input
          type="file"
          multiple
          @change="handleFiles"
        />
        <small>{{ attachments.length }} / 5 file selezionati</small>
      </div>

      <div class="field">
        <label>Descrizione (max 1000 caratteri)</label>
        <textarea
          v-model="description"
          maxlength="1000"
          rows="5"
        ></textarea>
        <small>{{ description.length }} / 1000</small>
      </div>

      <!-- Privacy -->
      <div class="privacy">
        <label>
          <input type="checkbox" v-model="privacyAccepted" />
          Dichiaro di aver preso visione dell’informativa sulla privacy
        </label>
      </div>

      <!-- Azioni -->
      <div class="actions">
        <button type="submit" class="primary">Inviare</button>
        <button type="button" class="secondary" @click="resetForm">
          Annullare
        </button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "SegnalazioneReclami",
  data() {
    return {
      infoType: "",
      infoCode: "",
      infoOptions: [
        { label: "Numero Spedizione", value: "spedizione" },
        { label: "Brtcode", value: "brtcode" },
        { label: "Num Prenotazione Ritiro", value: "prenotazione" },
        { label: "Rif Mittente", value: "mittente" }
      ],
      user: {
        name: "",
        cap: ""
      },
      contact: {
        email: "",
        phone: ""
      },
      reason: "",
      attachments: [],
      description: "",
      privacyAccepted: false
    };
  },
  methods: {
    handleFiles(event) {
      const files = Array.from(event.target.files);
      this.attachments = files.slice(0, 5);
    },
    submitForm() {
      alert("Form compilato (invio simulato)");
    },
    resetForm() {
      this.infoType = "";
      this.infoCode = "";
      this.user = { name: "", cap: "" };
      this.contact = { email: "", phone: "" };
      this.reason = "";
      this.attachments = [];
      this.description = "";
      this.privacyAccepted = false;
    }
  }
};
</script>

<style scoped>
.page {
  background: white;
  min-height: 100vh;
  padding: 20px;
  display: flex;
  justify-content: center;
}

.card {
  width: 100%;
  max-width: 900px;
}

.section-title {
  color: #c00000;
  margin: 30px 0 15px;
  font-size: 1.2rem;
}

.radio-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.radio-row {
  display: flex;
  align-items: center;
  gap: 15px;
}

.inline-input {
  flex: 1;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.95rem;
}

textarea {
  resize: vertical;
}

small {
  color: #666;
}

.privacy {
  margin-top: 20px;
}

.actions {
  margin-top: 30px;
  display: flex;
  gap: 15px;
}

button {
  padding: 10px 20px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
}

.primary {
  background-color: #c00000;
  color: white;
}

.secondary {
  background-color: #eee;
}
</style>
