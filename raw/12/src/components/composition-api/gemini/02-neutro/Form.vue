<script setup>
import { ref, computed } from "vue";

// 1. Dati del Form (Stato)
// Definisce i riferimenti reattivi per i campi del form.
const formData = ref({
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
  attachments: null, // Per la gestione dei file
});

// 2. Opzioni Selezionabili
// Definisce le opzioni per i dropdown, basate sull'immagine del form.
const inquiryOptions = [
  { value: "", text: "Seleziona il tipo di richiesta" },
  { value: "bug", text: "Segnalazione Bug" },
  { value: "feature", text: "Richiesta Funzionalità" },
  { value: "account", text: "Problemi Account" },
  { value: "other", text: "Altro" },
];

const deviceOptions = [
  { value: "", text: "Seleziona il tipo di dispositivo" },
  { value: "ios", text: "iOS" },
  { value: "android", text: "Android" },
  { value: "web", text: "Web/Desktop" },
];

const itemTypeIDOptions = [
  { value: "", text: "Seleziona tipo ID" },
  { value: "profile", text: "Profilo" },
  { value: "post", text: "Post" },
];

// 3. Logica e Validazione
const isFormValid = computed(() => {
  // Una validazione di base: email, subject e description sono obbligatori
  return (
    formData.value.email.trim() !== "" &&
    formData.value.subject.trim() !== "" &&
    formData.value.description.trim() !== ""
  );
});

const submissionStatus = ref(""); // Stato del messaggio dopo l'invio

// Funzione di gestione della sottomissione
const handleSubmit = () => {
  if (isFormValid.value) {
    submissionStatus.value = "Invio in corso...";

    // Logica di invio simulata
    setTimeout(() => {
      console.log("Dati del Form Inviati:", formData.value);
      submissionStatus.value = "✅ Richiesta inviata con successo!";

      // OPTIONAL: Pulisci il form dopo l'invio (non lo faccio qui per mantenere i dati visibili)
      // resetForm();
    }, 1500);
  } else {
    submissionStatus.value =
      "⚠️ Per favore, compila tutti i campi obbligatori (Email, Oggetto, Descrizione).";
  }
};

// Funzione per gestire la selezione dei file (attachments)
const handleFileChange = (event) => {
  // Salva l'oggetto FileList in formData
  formData.value.attachments = event.target.files;
};

// Funzione di reset
// const resetForm = () => {
//   formData.value = {
//     email: '', subject: '', description: '', inquiryType: '', deviceType: '',
//     itemTypeID: '', username: '', appVersion: '', osVersion: '',
//     deviceName: '', userAgent: '', attachments: null,
//   };
//   submissionStatus.value = '';
// };
</script>

<template>
  <div class="contact-form-container">
    <header class="header">
      <div class="logo">MyAnimeList Help Center</div>
      <div class="utility">
        <input type="search" placeholder="Search" />
        <a href="#">Back to MAL</a>
        <a href="#">Contact Us</a>
      </div>
    </header>

    <main class="form-content">
      <h1>Contact Customer Support</h1>

      <form @submit.prevent="handleSubmit" class="customer-support-form">
        <div class="form-group required">
          <label for="email">Your email address</label>
          <input type="email" id="email" v-model="formData.email" required />
        </div>

        <div class="form-group required">
          <label for="subject">Subject</label>
          <input type="text" id="subject" v-model="formData.subject" required />
        </div>

        <div class="form-group required">
          <label for="description">Description</label>
          <textarea
            id="description"
            v-model="formData.description"
            required
          ></textarea>
        </div>

        <div class="form-group required">
          <label for="inquiryType">Inquiry Type *</label>
          <select id="inquiryType" v-model="formData.inquiryType" required>
            <option
              v-for="option in inquiryOptions"
              :key="option.value"
              :value="option.value"
              :disabled="option.value === ''"
            >
              {{ option.text }}
            </option>
          </select>
        </div>

        <div class="form-group required">
          <label for="deviceType">Device Type *</label>
          <select id="deviceType" v-model="formData.deviceType" required>
            <option
              v-for="option in deviceOptions"
              :key="option.value"
              :value="option.value"
              :disabled="option.value === ''"
            >
              {{ option.text }}
            </option>
          </select>
        </div>

        <div class="form-group optional">
          <label for="itemTypeID">Item Type ID (optional)</label>
          <select id="itemTypeID" v-model="formData.itemTypeID">
            <option
              v-for="option in itemTypeIDOptions"
              :key="option.value"
              :value="option.value"
            >
              {{ option.text }}
            </option>
          </select>
        </div>

        <div class="form-group optional">
          <label for="username">Username (optional)</label>
          <input type="text" id="username" v-model="formData.username" />
        </div>

        <div class="form-group optional">
          <label for="appVersion">App Version (optional)</label>
          <input type="text" id="appVersion" v-model="formData.appVersion" />
        </div>

        <div class="form-group optional">
          <label for="osVersion">OS Version (optional)</label>
          <input type="text" id="osVersion" v-model="formData.osVersion" />
        </div>

        <div class="form-group optional">
          <label for="deviceName">Please enter your device name.</label>
          <input type="text" id="deviceName" v-model="formData.deviceName" />
        </div>

        <div class="form-group optional">
          <label for="userAgent">User_Agent (optional)</label>
          <input type="text" id="userAgent" v-model="formData.userAgent" />
        </div>

        <div class="form-group optional file-upload">
          <label for="attachments">Attachments (optional)</label>
          <input
            type="file"
            id="attachments"
            @change="handleFileChange"
            multiple
            style="display: none"
          />
          <div
            class="file-area"
            onclick="document.getElementById('attachments').click()"
          >
            <p v-if="formData.attachments && formData.attachments.length > 0">
              {{ formData.attachments.length }} file selezionati.
            </p>
            <p v-else>Add Files or drop files here</p>
          </div>
        </div>

        <div
          v-if="submissionStatus"
          :class="[
            'submission-message',
            submissionStatus.startsWith('✅') ? 'success' : 'error',
          ]"
        >
          {{ submissionStatus }}
        </div>

        <button type="submit" :disabled="!isFormValid" class="submit-button">
          Submit
        </button>
      </form>
    </main>

    <footer class="footer">
      <p>Back to links O X @</p>
    </footer>
  </div>
</template>

<style scoped>
/* Stili di base per simulare l'aspetto del form */

/* Contenitore principale e reset */
.contact-form-container {
  font-family: Arial, sans-serif;
  max-width: 1000px;
  margin: 0 auto;
  background-color: #f8f8f8;
  border: 1px solid #ddd;
}

/* Header */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  background-color: #333;
  color: white;
}

.logo {
  font-weight: bold;
}

.utility a {
  color: white;
  text-decoration: none;
  margin-left: 15px;
}

.utility input[type="search"] {
  padding: 5px;
  border: none;
  border-radius: 3px;
}

/* Contenuto principale del form */
.form-content {
  padding: 20px 40px;
}

.form-content h1 {
  border-bottom: 1px solid #eee;
  padding-bottom: 15px;
  margin-bottom: 30px;
  font-size: 24px;
  color: #333;
}

.customer-support-form {
  display: grid;
  gap: 20px;
}

/* Gruppo di campi */
.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  font-weight: bold;
  margin-bottom: 5px;
  color: #555;
  font-size: 14px;
}

/* Indicatori di obbligatorietà, come da screenshot */
.form-group.required label:after {
  content: "*";
  color: red;
  margin-left: 5px;
}
.form-group.optional label:after {
  content: " (optional)";
  font-weight: normal;
  color: #999;
}

/* Stili degli input */
input[type="email"],
input[type="text"],
textarea,
select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; /* Importante per il padding e la larghezza */
  font-size: 16px;
  background-color: white;
}

textarea {
  resize: vertical;
  min-height: 100px;
}

select {
  /* Rimuove l'aspetto di default in alcuni browser per un'estetica più pulita */
  appearance: none;
  -webkit-appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%2020%2020%22%3E%3Cpath%20d%3D%22M9.293%2012.95l.707.707L15.657%208l-1.414-1.414L10%2010.828%205.757%206.586%204.343%208z%22%20fill%3D%22%23666%22%2F%3E%3C%2Fsvg%3E");
  background-repeat: no-repeat;
  background-position: right 10px top 50%;
  background-size: 12px;
  padding-right: 30px; /* Spazio per l'icona */
}

/* Stile per l'area di drag-and-drop */
.file-area {
  border: 2px dashed #ccc;
  padding: 20px;
  text-align: center;
  cursor: pointer;
  background-color: #f9f9f9;
  border-radius: 4px;
  color: #999;
}

.file-area p {
  margin: 0;
  font-size: 14px;
}

/* Pulsante Submit */
.submit-button {
  background-color: #3f60a9; /* Blu scuro per simulare l'originale */
  color: white;
  padding: 10px 15px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
  width: 150px; /* Larghezza fissa come nello screenshot */
}

.submit-button:disabled {
  background-color: #a0a0a0;
  cursor: not-allowed;
}

/* Messaggio di stato */
.submission-message {
  padding: 10px;
  border-radius: 4px;
  font-weight: bold;
  text-align: center;
}

.submission-message.success {
  background-color: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.submission-message.error {
  background-color: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

/* Footer */
.footer {
  padding: 15px 40px;
  background-color: #fff;
  border-top: 1px solid #eee;
  text-align: center;
  font-size: 12px;
  color: #777;
}
</style>
