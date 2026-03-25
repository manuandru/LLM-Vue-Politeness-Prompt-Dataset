<script>
export default {
  // 1. Data: Qui si definisce lo stato reattivo dell'applicazione.
  data() {
    return {
      // Modello per il form (corrisponde ai campi del tuo screenshot)
      form: {
        email: "",
        subject: "",
        description: "",
        inquiryType: "",
        deviceType: "",
        itemTypeID: "",
        username: "",
        appVersion: "",
        osVersion: "",
        deviceName: "",
        userAgent: "",
        attachments: null, // Per gestire file/allegati
      },
      // Opzioni per i dropdown (queste sono solo delle simulazioni)
      inquiryOptions: [
        "Seleziona un tipo di richiesta",
        "Segnalazione Bug",
        "Richiesta Funzionalità",
        "Problema Account",
        "Domanda Generale",
      ],
      deviceOptions: [
        "Seleziona un tipo di dispositivo",
        "Desktop (Windows/Mac/Linux)",
        "Mobile (iOS/Android)",
        "Altro",
      ],
      itemTypeIDOptions: [
        "Seleziona un ID",
        "Anime",
        "Manga",
        "Utente",
        "Altro",
      ],
      // Stato per la gestione della submission
      isSubmitted: false,
      isSubmitting: false,
      submitError: false,
    };
  },

  // 2. Methods: Funzioni per interagire con lo stato e l'applicazione.
  methods: {
    // Gestisce il cambiamento nel campo file (attachments)
    handleFileUpload(event) {
      // Salva l'oggetto FileList. In una vera app, caricheresti questi file.
      this.form.attachments = event.target.files;
    },

    // Gestisce l'invio del form
    submitForm() {
      // 1. Validazione (Base)
      if (
        !this.form.email ||
        !this.form.subject ||
        !this.form.description ||
        this.form.inquiryType === "Seleziona un tipo di richiesta"
      ) {
        alert(
          "Per favore, compila i campi obbligatori (Email, Oggetto, Descrizione, Tipo di Richiesta)."
        );
        return;
      }

      // 2. Simulazione dell'invio
      this.isSubmitting = true;
      this.isSubmitted = false;
      this.submitError = false;

      // Log dei dati che verrebbero inviati
      console.log("Dati del Form Inviati:", this.form);
      // In un'applicazione reale, qui ci sarebbe una chiamata API (e.g., axios.post('/api/submit', this.form))

      // Simulazione di una risposta del server dopo 2 secondi
      setTimeout(() => {
        this.isSubmitting = false;

        // Simulazione: 90% successo, 10% errore
        if (Math.random() < 0.9) {
          this.isSubmitted = true;
          // Resetta il form dopo l'invio
          this.resetForm();
        } else {
          this.submitError = true;
        }
      }, 2000);
    },

    // Funzione per resettare il form allo stato iniziale
    resetForm() {
      this.form = {
        email: "",
        subject: "",
        description: "",
        inquiryType: this.inquiryOptions[0], // Imposta il default per i dropdown
        deviceType: this.deviceOptions[0],
        itemTypeID: this.itemTypeIDOptions[0],
        username: "",
        appVersion: "",
        osVersion: "",
        deviceName: "",
        userAgent: "",
        attachments: null,
      };
      // Resetta anche il campo file nell'interfaccia (se necessario)
      const fileInput = this.$refs.attachmentInput;
      if (fileInput) {
        fileInput.value = "";
      }
    },
  },

  // 3. Lifecycle Hook: Chiamato dopo che il componente è stato montato nel DOM.
  mounted() {
    // Inizializza i dropdown con il valore di default
    this.form.inquiryType = this.inquiryOptions[0];
    this.form.deviceType = this.deviceOptions[0];
    this.form.itemTypeID = this.itemTypeIDOptions[0];
  },
};
</script>

<template>
  <div class="help-center">
    <header class="header">
      <div class="logo">MyAnimeList Help Center</div>
      <div class="search-bar">
        <input type="text" placeholder="Search" />
        <button>Q</button>
      </div>
    </header>

    <main class="container">
      <h1>Contact Customer Support</h1>
      <p class="subtitle">MyAnimeList Official FAQ | Submit a request</p>

      <div v-if="isSubmitted" class="alert success">
        ✅ Richiesta inviata con successo! Riceverai una conferma via email.
      </div>
      <div v-if="submitError" class="alert error">
        ❌ Si è verificato un errore durante l'invio. Riprova più tardi.
      </div>
      <div v-if="isSubmitting" class="alert info">⏳ Invio in corso...</div>

      <form @submit.prevent="submitForm" class="contact-form">
        <div class="form-group">
          <label for="email">Your email address*</label>
          <input type="email" id="email" v-model.trim="form.email" required />
        </div>

        <div class="form-group">
          <label for="subject">Subject*</label>
          <input
            type="text"
            id="subject"
            v-model.trim="form.subject"
            required
          />
        </div>

        <div class="form-group">
          <label for="description">Description*</label>
          <textarea
            id="description"
            v-model.trim="form.description"
            rows="6"
            required
          ></textarea>
        </div>

        <div class="form-group">
          <label for="inquiryType">Inquiry Type*</label>
          <select id="inquiryType" v-model="form.inquiryType" required>
            <option
              v-for="option in inquiryOptions"
              :key="option"
              :value="option"
              :disabled="option === inquiryOptions[0]"
            >
              {{ option }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="deviceType">Device Type*</label>
          <select id="deviceType" v-model="form.deviceType">
            <option
              v-for="option in deviceOptions"
              :key="option"
              :value="option"
              :disabled="option === deviceOptions[0]"
            >
              {{ option }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="itemTypeID">Item Type/ID (optional)</label>
          <select id="itemTypeID" v-model="form.itemTypeID">
            <option
              v-for="option in itemTypeIDOptions"
              :key="option"
              :value="option"
              :disabled="option === itemTypeIDOptions[0]"
            >
              {{ option }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="username">Username (optional)</label>
          <input type="text" id="username" v-model.trim="form.username" />
        </div>
        <div class="form-group">
          <label for="appVersion">App Version (optional)</label>
          <input type="text" id="appVersion" v-model.trim="form.appVersion" />
        </div>
        <div class="form-group">
          <label for="osVersion">OS Version (optional)</label>
          <input type="text" id="osVersion" v-model.trim="form.osVersion" />
        </div>
        <div class="form-group">
          <label for="deviceName">Please enter your device name</label>
          <input type="text" id="deviceName" v-model.trim="form.deviceName" />
        </div>
        <div class="form-group">
          <label for="userAgent">User_Agent (optional)</label>
          <input type="text" id="userAgent" v-model.trim="form.userAgent" />
        </div>

        <div class="form-group attachment-group">
          <label for="attachments">Attachments (optional)</label>
          <div class="attachment-box">
            <input
              type="file"
              id="attachments"
              ref="attachmentInput"
              @change="handleFileUpload"
              multiple
            />
            <p>
              {{
                form.attachments && form.attachments.length > 0
                  ? form.attachments.length + " file(s) selezionati"
                  : "Add files or drop files here"
              }}
            </p>
          </div>
        </div>

        <div class="form-actions">
          <button type="submit" class="submit-button" :disabled="isSubmitting">
            {{ isSubmitting ? "Invio..." : "Submit" }}
          </button>
        </div>
      </form>
    </main>
  </div>
</template>

<style scoped>
/*
 * Stili per replicare l'aspetto minimalista dello screenshot.
 */

/* Reset base e font */
* {
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  margin: 0;
  background-color: #f4f6f8; /* Sfondo leggermente grigio */
}

/* Contenitore principale */
.help-center {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Header simulato */
.header {
  background-color: #3f51b5; /* Blu scuro/viola */
  color: white;
  padding: 10px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-weight: bold;
}

.search-bar {
  display: flex;
}

.search-bar input {
  padding: 5px;
  border: none;
  border-radius: 3px 0 0 3px;
}

.search-bar button {
  background-color: #1a237e; /* Blu più scuro */
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 0 3px 3px 0;
  cursor: pointer;
}

/* Contenitore del form */
.container {
  max-width: 800px;
  margin: 20px auto;
  padding: 40px;
  background-color: white;
  border: 1px solid #ddd;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

h1 {
  font-size: 28px;
  font-weight: 400;
  margin-bottom: 5px;
}

.subtitle {
  color: #666;
  font-size: 14px;
  margin-bottom: 30px;
  padding-bottom: 15px;
  border-bottom: 1px solid #eee;
}

/* Stili del Form */
.contact-form {
  display: flex;
  flex-direction: column;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  font-size: 13px;
  color: #555;
  margin-bottom: 5px;
  font-weight: bold;
}

/* Input, Select, Textarea di base */
input[type="text"],
input[type="email"],
textarea,
select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  transition: border-color 0.3s;
}

input:focus,
textarea:focus,
select:focus {
  border-color: #3f51b5;
  outline: none;
  box-shadow: 0 0 0 1px #3f51b5;
}

/* Textarea specifico */
textarea {
  resize: vertical;
}

/* Stili per il campo allegati */
.attachment-group {
  margin-top: 30px;
}

.attachment-box {
  position: relative;
  border: 1px dashed #ccc;
  padding: 30px;
  text-align: center;
  border-radius: 4px;
  background-color: #f9f9f9;
}

.attachment-box input[type="file"] {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0; /* Rendi invisibile l'input ma cliccabile */
  cursor: pointer;
}

.attachment-box p {
  margin: 0;
  color: #777;
}

/* Azioni del form (Bottone) */
.form-actions {
  padding-top: 20px;
  border-top: 1px solid #eee;
  margin-top: 30px;
  text-align: left; /* Allineamento come nello screenshot */
}

.submit-button {
  background-color: #3f51b5;
  color: white;
  padding: 10px 25px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-button:hover {
  background-color: #303f9f;
}

.submit-button:disabled {
  background-color: #9fa8da;
  cursor: not-allowed;
}

/* Messaggi di stato */
.alert {
  padding: 15px;
  margin-bottom: 20px;
  border-radius: 4px;
  font-weight: bold;
}

.alert.success {
  background-color: #e8f5e9; /* Verde chiaro */
  color: #2e7d32; /* Verde scuro */
  border: 1px solid #a5d6a7;
}

.alert.error {
  background-color: #ffebee; /* Rosso chiaro */
  color: #c62828; /* Rosso scuro */
  border: 1px solid #ef9a9a;
}

.alert.info {
  background-color: #e3f2fd; /* Blu chiaro */
  color: #1565c0; /* Blu scuro */
  border: 1px solid #90caf9;
}
</style>
