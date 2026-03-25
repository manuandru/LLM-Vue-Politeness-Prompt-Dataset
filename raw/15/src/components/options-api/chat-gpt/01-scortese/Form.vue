<template>
  <div class="page">
    <form class="form" @submit.prevent="handleSubmit">
      <!-- Info Segnalazione -->
      <section>
        <h2>Info Segnalazione</h2>
        <div class="info-row">
          <div class="radios">
            <label v-for="opt in infoOptions" :key="opt.value">
              <input
                type="radio"
                name="infoType"
                :value="opt.value"
                v-model="infoType"
              />
              {{ opt.label }}
            </label>
          </div>

          <div class="info-input" v-if="infoType">
            <input
              type="text"
              v-model.trim="infoCode"
              placeholder="Inserisci il codice"
            />
          </div>
        </div>
      </section>

      <!-- Dati utente -->
      <section>
        <h2>Dati utente</h2>
        <div class="grid-2">
          <input
            type="text"
            v-model.trim="user.name"
            placeholder="Nome Cognome / Ragione Sociale"
          />
          <input
            type="text"
            v-model.trim="user.cap"
            placeholder="C.A.P. di Destinazione"
            maxlength="5"
          />
        </div>
      </section>

      <!-- Contatti -->
      <section>
        <h2>Contatti</h2>
        <div class="grid-2">
          <input
            type="email"
            v-model.trim="contacts.email"
            placeholder="E-Mail"
          />
          <input
            type="tel"
            v-model.trim="contacts.phone"
            placeholder="Numero di Telefono"
          />
        </div>
      </section>

      <!-- Motivo -->
      <section>
        <h2>Motivo</h2>
        <select v-model="reason">
          <option disabled value="">Seleziona un motivo</option>
          <option>Danneggiamento merce</option>
          <option>Ritardo nella consegna</option>
          <option>Spedizione smarrita</option>
          <option>Errore di giacenza</option>
        </select>
      </section>

      <!-- Extra -->
      <section>
        <h2>Extra</h2>

        <label class="file-label">
          Allegati (max 5)
          <input
            type="file"
            multiple
            @change="handleFiles"
          />
        </label>
        <div class="hint">{{ attachments.length }} / 5 allegati</div>

        <textarea
          v-model="description"
          placeholder="Descrizione (max 1000 caratteri)"
          maxlength="1000"
        ></textarea>
        <div class="hint">{{ description.length }} / 1000</div>
      </section>

      <!-- Privacy -->
      <section>
        <h2>Privacy</h2>
        <label class="privacy">
          <input type="checkbox" v-model="privacyAccepted" />
          Dichiaro di aver letto l'informativa sulla privacy
        </label>
      </section>

      <!-- Bottoni -->
      <div class="buttons">
        <button type="submit" :disabled="!canSubmit">Invia</button>
        <button type="button" class="secondary" @click="resetForm">
          Annulla
        </button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: "ReclamiBrt",
  data() {
    return {
      infoOptions: [
        { label: "Numero Spedizione", value: "spedizione" },
        { label: "Brtcode", value: "brtcode" },
        { label: "Num Prenotazione Ritiro", value: "prenotazione" },
        { label: "Rif Mittente", value: "mittente" }
      ],
      infoType: "",
      infoCode: "",
      user: {
        name: "",
        cap: ""
      },
      contacts: {
        email: "",
        phone: ""
      },
      reason: "",
      attachments: [],
      description: "",
      privacyAccepted: false
    };
  },
  computed: {
    canSubmit() {
      return (
        this.infoType &&
        this.infoCode &&
        this.user.name &&
        this.user.cap.length === 5 &&
        this.contacts.email &&
        this.reason &&
        this.privacyAccepted
      );
    }
  },
  methods: {
    handleFiles(event) {
      const files = Array.from(event.target.files);
      if (files.length > 5) {
        this.attachments = files.slice(0, 5);
      } else {
        this.attachments = files;
      }
      event.target.value = "";
    },
    handleSubmit() {
      // UI only: nessun invio reale
      alert("Form compilato correttamente (UI demo).");
    },
    resetForm() {
      this.infoType = "";
      this.infoCode = "";
      this.user.name = "";
      this.user.cap = "";
      this.contacts.email = "";
      this.contacts.phone = "";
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
  background: #fff;
  padding: 24px;
  font-family: Arial, sans-serif;
}

.form {
  max-width: 800px;
}

section {
  margin-bottom: 24px;
}

h2 {
  color: red;
  margin-bottom: 12px;
  font-size: 18px;
}

.info-row {
  display: flex;
  gap: 24px;
  align-items: flex-start;
}

.radios {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.info-input input {
  width: 250px;
}

.grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

input,
select,
textarea {
  padding: 8px;
  border: 1px solid #ccc;
  width: 100%;
  box-sizing: border-box;
}

textarea {
  min-height: 120px;
  resize: vertical;
}

.file-label {
  display: inline-block;
  margin-bottom: 8px;
}

.file-label input {
  display: block;
  margin-top: 4px;
}

.hint {
  font-size: 12px;
  color: #666;
  margin-bottom: 8px;
}

.privacy {
  display: flex;
  gap: 8px;
  align-items: center;
}

.buttons {
  display: flex;
  gap: 12px;
}

button {
  padding: 10px 20px;
  border: none;
  cursor: pointer;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

button.secondary {
  background: #eee;
}
</style>
