<script>
// Componente Vue 3 Options API
export default {
  name: "ContactForm",
  // Dati reattivi del componente
  data() {
    return {
      // Modello di dati per il form.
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
        attachments: null, // Per il file
      },
      // Opzioni per i campi a discesa (Dropdown)
      inquiryOptions: [
        "--- Seleziona il tipo di richiesta ---",
        "Richiesta di supporto tecnico",
        "Segnalazione di un bug",
        "Domanda generale",
        "Richiesta account/password",
      ],
      deviceOptions: [
        "--- Seleziona il tipo di dispositivo ---",
        "Desktop (Windows/Mac)",
        "Mobile (iOS)",
        "Mobile (Android)",
        "Altro",
      ],
      itemOptions: [
        "--- Seleziona l'ID elemento ---",
        "Anime",
        "Manga",
        "Utente",
        "Forum",
      ],
      // Stato di caricamento e messaggio di feedback
      isSubmitting: false,
      submissionMessage: "",
      submissionSuccess: false,
    };
  },
  // Metodi del componente
  methods: {
    // Gestisce l'invio del form (simulato)
    async handleSubmit() {
      if (this.isSubmitting) return;

      this.isSubmitting = true;
      this.submissionMessage = "";
      this.submissionSuccess = false;

      // Logica di validazione semplice
      if (!this.form.email || !this.form.subject || !this.form.description) {
        this.submissionMessage =
          "Per favore, compila i campi Email, Oggetto e Descrizione.";
        this.isSubmitting = false;
        return;
      }

      console.log("Dati del form inviati:", this.form);
      try {
        // Simulazione di un ritardo di rete
        await new Promise((resolve) => setTimeout(resolve, 1500));

        // Simulazione di successo
        this.submissionMessage =
          "Richiesta di supporto inviata con successo! Ti contatteremo presto.";
        this.submissionSuccess = true;
        this.resetForm();
      } catch (error) {
        // Simulazione di errore
        this.submissionMessage =
          "Si è verificato un errore durante l'invio. Riprova.";
        this.submissionSuccess = false;
        console.error("Errore di invio simulato:", error);
      } finally {
        this.isSubmitting = false;
      }
    },

    // Gestisce la selezione dei file
    handleFileChange(event) {
      this.form.attachments = event.target.files;
    },

    // Resetta i dati del form
    resetForm() {
      this.form = {
        email: "",
        subject: "",
        description: "",
        inquiryType: this.inquiryOptions[0], // Ripristina l'opzione predefinita
        deviceType: this.deviceOptions[0], // Ripristina l'opzione predefinita
        itemTypeID: this.itemOptions[0], // Ripristina l'opzione predefinita
        username: "",
        appVersion: "",
        osVersion: "",
        deviceName: "",
        userAgent: "",
        attachments: null,
      };
      // Resetta anche il campo file
      const fileInput = document.getElementById("file-upload-input");
      if (fileInput) fileInput.value = "";
    },
  },
  // Ciclo di vita: Montato
  mounted() {
    // Inizializza i valori dei campi a discesa con la prima opzione
    this.form.inquiryType = this.inquiryOptions[0];
    this.form.deviceType = this.deviceOptions[0];
    this.form.itemTypeID = this.itemOptions[0];
  },
};
</script>

<template>
  <!-- Contenitore principale dell'applicazione -->
  <div class="app-container">
    <!-- HEADER (Barra di navigazione superiore) -->
    <header class="header-main">
      <div class="header-content">
        <div class="header-left">
          <!-- Logo fittizio -->
          <div class="logo-text">
            <svg class="logo-icon" fill="currentColor" viewBox="0 0 24 24">
              <path
                d="M12 2C6.477 2 2 6.477 2 12s4.477 10 10 10 10-4.477 10-10S17.523 2 12 2zm-1 16H8v-8h3v8zm4 0h-3v-8h3v8z"
              ></path>
            </svg>
            MyAnimeList Help Center
          </div>
          <!-- Link di navigazione simulati -->
          <nav class="nav-links">
            <a href="#" class="nav-link">MyAnimeList Official FAQ</a>
            <span class="nav-separator">|</span>
            <a href="#" class="nav-link">Submit a request</a>
          </nav>
        </div>

        <!-- Barra di ricerca e link aggiuntivi -->
        <div class="header-right">
          <div class="search-container">
            <input type="search" placeholder="Search" class="search-input" />
            <svg
              class="search-icon"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
              ></path>
            </svg>
          </div>
          <a href="#" class="nav-link-secondary">Back to MAL</a>
          <a href="#" class="nav-link-secondary">Contact Us</a>
        </div>
      </div>
    </header>

    <!-- MAIN CONTENT (Contenitore del form) -->
    <main class="main-content">
      <div class="form-wrapper">
        <!-- Scheda del Form -->
        <div class="form-card">
          <h1 class="form-title">Contact Customer Support</h1>

          <!-- Messaggio di Feedback -->
          <div
            v-if="submissionMessage"
            :class="[
              'feedback-message',
              submissionSuccess ? 'success' : 'error',
            ]"
          >
            {{ submissionMessage }}
          </div>

          <!-- Form vero e proprio -->
          <form @submit.prevent="handleSubmit">
            <!-- Campo Email (Required) -->
            <div class="form-group">
              <label for="email" class="form-label">Your email address</label>
              <input
                type="email"
                id="email"
                v-model="form.email"
                required
                class="form-input"
                placeholder="Enter your email"
              />
            </div>

            <!-- Campo Subject (Required) -->
            <div class="form-group">
              <label for="subject" class="form-label">Subject</label>
              <input
                type="text"
                id="subject"
                v-model="form.subject"
                required
                class="form-input"
                placeholder="Enter the subject"
              />
            </div>

            <!-- Campo Description (Required) -->
            <div class="form-group">
              <label for="description" class="form-label">Description</label>
              <textarea
                id="description"
                v-model="form.description"
                required
                rows="5"
                class="form-input"
                placeholder="Enter a detailed description of your issue or request..."
              ></textarea>
            </div>

            <!-- Campo Inquiry Type (Dropdown) -->
            <div class="form-group">
              <label for="inquiryType" class="form-label">Inquiry Type *</label>
              <select
                id="inquiryType"
                v-model="form.inquiryType"
                required
                class="form-select"
              >
                <option
                  v-for="option in inquiryOptions"
                  :key="option"
                  :value="option"
                >
                  {{ option }}
                </option>
              </select>
            </div>

            <!-- Campo Device Type (Dropdown) -->
            <div class="form-group">
              <label for="deviceType" class="form-label">Device Type *</label>
              <select
                id="deviceType"
                v-model="form.deviceType"
                required
                class="form-select"
              >
                <option
                  v-for="option in deviceOptions"
                  :key="option"
                  :value="option"
                >
                  {{ option }}
                </option>
              </select>
            </div>

            <!-- Campo Item Type/ID (Optional Dropdown) -->
            <div class="form-group">
              <label for="itemTypeID" class="form-label"
                >Item Type/ID (optional)</label
              >
              <select
                id="itemTypeID"
                v-model="form.itemTypeID"
                class="form-select"
              >
                <option
                  v-for="option in itemOptions"
                  :key="option"
                  :value="option"
                >
                  {{ option }}
                </option>
              </select>
            </div>

            <!-- Campo Username (Optional) -->
            <div class="form-group">
              <label for="username" class="form-label"
                >Username (optional)</label
              >
              <input
                type="text"
                id="username"
                v-model="form.username"
                class="form-input"
                placeholder="Your MyAnimeList username"
              />
            </div>

            <!-- Campo App Version (Optional) -->
            <div class="form-group">
              <label for="appVersion" class="form-label"
                >App Version (optional)</label
              >
              <input
                type="text"
                id="appVersion"
                v-model="form.appVersion"
                class="form-input"
                placeholder="e.g., 3.1.2"
              />
            </div>

            <!-- Campo OS Version (Optional) -->
            <div class="form-group">
              <label for="osVersion" class="form-label"
                >OS Version (optional)</label
              >
              <input
                type="text"
                id="osVersion"
                v-model="form.osVersion"
                class="form-input"
                placeholder="e.g., iOS 17.5.1"
              />
            </div>

            <!-- Campo Device Name (Optional) -->
            <div class="form-group">
              <label for="deviceName" class="form-label"
                >Please enter your device name. (optional)</label
              >
              <input
                type="text"
                id="deviceName"
                v-model="form.deviceName"
                class="form-input"
                placeholder="e.g., iPhone 13 Pro"
              />
            </div>

            <!-- Campo User Agent (Optional) -->
            <div class="form-group">
              <label for="userAgent" class="form-label"
                >User_Agent (optional)</label
              >
              <input
                type="text"
                id="userAgent"
                v-model="form.userAgent"
                class="form-input"
                placeholder="Your browser/device user agent string"
              />
            </div>

            <!-- Campo Attachments (Optional - File Input) -->
            <div class="form-group file-group">
              <label class="form-label">Attachments (optional)</label>
              <div class="file-dropzone">
                <input
                  type="file"
                  id="file-upload-input"
                  multiple
                  @change="handleFileChange"
                  class="file-input-hidden"
                />
                <p class="file-text">
                  <span v-if="form.attachments && form.attachments.length > 0">
                    {{ form.attachments.length }} file(s) selezionato(i).
                  </span>
                  <span v-else> Add File or drop files here </span>
                </p>
              </div>
            </div>

            <!-- Pulsante di Invio -->
            <div class="submit-button-container">
              <button
                type="submit"
                :disabled="isSubmitting"
                :class="{
                  'submit-button': true,
                  'submit-button-disabled': isSubmitting,
                }"
              >
                {{ isSubmitting ? "Invio in corso..." : "Submit" }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </main>

    <!-- FOOTER (Parte inferiore) -->
    <footer class="footer-main">
      <div class="footer-content">
        <a href="#" class="footer-link">Back to links</a>
        <!-- Icone social media fittizie -->
        <div class="social-icons">
          <a href="#" class="social-link" aria-label="Twitter">
            <svg class="social-icon" fill="currentColor" viewBox="0 0 24 24">
              <path
                d="M22 6c-0.8 0.4-1.7 0.7-2.6 0.8 1-0.6 1.7-1.5 2-2.6 -0.9 0.5-1.9 0.9-2.9 1.1 -0.9-1-2.2-1.6-3.6-1.6 -3.5 0-6.3 2.8-6.3 6.3 0 0.5 0.1 1 0.2 1.5 -5.3-0.3-10-2.8-13.2-6.7 -0.5 0.8-0.8 1.8-0.8 2.8 0 2.2 1.1 4.1 2.8 5.2 -0.8 0-1.6-0.2-2.3-0.6 0 0 0 0.1 0 0.1 0 3.1 2.2 5.7 5.1 6.3 -0.5 0.1-1.1 0.2-1.6 0.2 -0.4 0-0.7 0-1.1-0.1 0.8 2.5 3.2 4.3 6 4.4 -2.1 1.6-4.8 2.5-7.7 2.5 -0.5 0-1 0-1.5-0.1C4 20.2 7 21 10.3 21 14 21 17.3 19.8 19.8 17.5 21.6 15 22 12.6 22 10.1v-0.5C21.3 7.7 22 6.9 22 6z"
              ></path>
            </svg>
          </a>
          <a href="#" class="social-link" aria-label="Facebook">
            <svg class="social-icon" fill="currentColor" viewBox="0 0 24 24">
              <path
                d="M14 13.5h2.5l1-4H14v-2c0-1.2 0.5-2 2-2h1.5V4.7c-0.3-0.1-1.1-0.2-2.2-0.2 -2.3 0-3.8 1.4-3.8 3.9v2.1H9V13.5h4.5V23h5V13.5z"
              ></path>
            </svg>
          </a>
          <a href="#" class="social-link" aria-label="Instagram">
            <svg class="social-icon" fill="currentColor" viewBox="0 0 24 24">
              <path
                d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm4-12.5c0-0.83-0.67-1.5-1.5-1.5s-1.5 0.67-1.5 1.5 0.67 1.5 1.5 1.5 1.5-0.67 1.5-1.5zm-4 4c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm0 6c-1.1 0-2-0.9-2-2s0.9-2 2-2 2 0.9 2 2-0.9 2-2 2z"
              ></path>
            </svg>
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* Stile base */
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  /* Utilizza il font sans-serif di sistema */
  font-family: sans-serif;
  background-color: #f9fafb; /* gray-50 */
}

/* ------------------- HEADER ------------------- */
.header-main {
  background-color: #1e3a8a; /* blue-900 */
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
  color: white;
}

.header-content {
  max-width: 1280px; /* max-w-7xl */
  margin-left: auto;
  margin-right: auto;
  padding: 12px 16px; /* py-3 px-4 */
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 16px; /* space-x-4 */
}

.logo-text {
  font-size: 20px; /* text-xl */
  font-weight: bold;
  letter-spacing: 0.05em; /* tracking-wider */
  display: flex;
  align-items: center;
}

.logo-icon {
  width: 24px; /* w-6 */
  height: 24px; /* h-6 */
  margin-right: 8px; /* mr-2 */
  color: #f87171; /* red-400 */
}

.nav-links {
  display: none;
  gap: 16px; /* space-x-4 */
  font-size: 14px; /* text-sm */
}
@media (min-width: 768px) {
  /* md breakpoint */
  .nav-links {
    display: flex;
  }
}

.nav-link:hover {
  color: #fca5a5; /* hover:text-red-300 */
  transition: color 150ms ease-in-out;
}

.nav-separator {
  color: #9ca3af; /* text-gray-400 */
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px; /* space-x-4 */
}

.search-container {
  position: relative;
  display: none;
}
@media (min-width: 640px) {
  /* sm breakpoint */
  .search-container {
    display: block;
  }
}

.search-input {
  padding: 4px 12px; /* py-1 px-3 */
  font-size: 14px; /* text-sm */
  border-radius: 8px; /* rounded-lg */
  background-color: #1e40af; /* blue-800 */
  border: 1px solid #1d4ed8; /* border-blue-700 */
  color: white;
  width: 192px; /* w-48 */
  padding-right: 32px; /* Aggiunge spazio per l'icona */
}
.search-input::placeholder {
  color: #d1d5db; /* placeholder-gray-300 */
}
.search-input:focus {
  outline: none;
  box-shadow: 0 0 0 1px #f87171; /* focus:ring-1 focus:ring-red-400 */
  border-color: #f87171;
}

.search-icon {
  position: absolute;
  right: 8px; /* right-2 */
  top: 50%;
  transform: translateY(-50%);
  width: 16px; /* w-4 */
  height: 16px; /* h-4 */
  color: #d1d5db; /* text-gray-300 */
}

.nav-link-secondary {
  font-size: 14px; /* text-sm */
  color: white;
  transition: color 150ms ease-in-out;
  display: none;
}
.nav-link-secondary:hover {
  color: #fca5a5; /* hover:text-red-300 */
}
@media (min-width: 1024px) {
  /* lg breakpoint */
  .nav-link-secondary {
    display: block;
  }
}

/* ------------------- MAIN CONTENT (FORM) ------------------- */
.main-content {
  flex-grow: 1;
}

.form-wrapper {
  max-width: 896px; /* max-w-4xl */
  margin-left: auto;
  margin-right: auto;
  padding: 24px; /* p-6 */
}
@media (min-width: 1024px) {
  /* lg breakpoint */
  .form-wrapper {
    padding: 40px; /* lg:p-10 */
  }
}

.form-card {
  background-color: white;
  padding: 32px; /* p-8 */
  border-radius: 12px; /* rounded-xl */
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1),
    0 4px 6px -2px rgba(0, 0, 0, 0.05); /* shadow-lg */
  border: 1px solid #e5e7eb; /* border border-gray-200 */
}

.form-title {
  font-size: 30px; /* text-3xl */
  font-weight: 300; /* font-light */
  color: #374151; /* text-gray-800 */
  margin-bottom: 32px; /* mb-8 */
  padding-bottom: 16px; /* pb-4 */
  border-bottom: 1px solid #e5e7eb;
}

/* Messaggio di Feedback */
.feedback-message {
  padding: 16px; /* p-4 */
  margin-bottom: 24px; /* mb-6 */
  border-radius: 8px; /* rounded-lg */
  font-weight: 500; /* font-medium */
  opacity: 1;
  transition: opacity 300ms ease-in-out;
  border: 1px solid;
}

.feedback-message.success {
  background-color: #d1fae5; /* bg-green-100 */
  color: #065f46; /* text-green-700 */
  border-color: #a7f3d0; /* border-green-300 */
}

.feedback-message.error {
  background-color: #fee2e2; /* bg-red-100 */
  color: #b91c1c; /* text-red-700 */
  border-color: #fecaca; /* border-red-300 */
}

/* Campi del Form */
.form-group {
  margin-bottom: 20px; /* mb-5 */
}

.form-label {
  display: block;
  font-size: 14px; /* text-sm */
  font-weight: 500; /* font-medium */
  color: #374151; /* text-gray-700 */
  margin-bottom: 4px; /* mb-1 */
}

.form-input,
.form-select {
  width: 100%;
  padding: 8px 16px; /* px-4 py-2 */
  border: 1px solid #d1d5db; /* border border-gray-300 */
  border-radius: 8px; /* rounded-lg */
  transition: border-color 150ms ease-in-out, box-shadow 150ms ease-in-out;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: #ef4444; /* focus:border-red-500 */
  box-shadow: 0 0 0 1px #ef4444; /* focus:ring-red-500 (simulato) */
}

textarea.form-input {
  resize: vertical;
}

.form-select {
  background-color: white;
  /* Rimuove l'icona predefinita */
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
  /* Aggiunge un'icona personalizzata (freccia giù) */
  background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%236b7280%22%20d%3D%22M287%2069.8L154.7%20202.1c-4.7%204.7-12.3%204.7-17%200L5%2069.8c-4.7-4.7-4.7-12.3%200-17s12.3-4.7%2017%200l124.7%20124.7%20124.7-124.7c4.7-4.7%2012.3-4.7%2017%200s4.7%2012.3%200%2017z%22%2F%3E%3C%2Fsvg%3E");
  background-repeat: no-repeat;
  background-position: right 0.75rem center;
  background-size: 0.8rem 0.8rem;
  padding-right: 2.5rem;
}

/* Campo File (Attachments) */
.file-group {
  margin-bottom: 32px; /* mb-8 */
}

.file-dropzone {
  border: 2px dashed #d1d5db; /* border-2 border-dashed border-gray-300 */
  border-radius: 8px; /* rounded-lg */
  padding: 24px; /* p-6 */
  text-align: center;
  transition: border-color 150ms ease-in-out;
  cursor: pointer;
  position: relative; /* Per posizionare l'input file nascosto */
}

.file-dropzone:hover {
  border-color: #f87171; /* hover:border-red-400 */
}

.file-input-hidden {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: pointer;
}

.file-text {
  font-size: 14px; /* text-sm */
  color: #6b7280; /* text-gray-500 */
  pointer-events: none; /* Assicura che il click vada all'input nascosto */
}

/* Pulsante di Invio */
.submit-button-container {
  display: flex;
  justify-content: flex-start;
}

.submit-button {
  background-color: #2563eb; /* bg-blue-600 */
  color: white;
  padding: 8px 24px; /* px-6 py-2 */
  border-radius: 8px; /* rounded-lg */
  font-weight: 500; /* font-medium */
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1),
    0 2px 4px -2px rgba(0, 0, 0, 0.06); /* shadow-md */
  transition: background-color 200ms ease-in-out;
  border: none;
  cursor: pointer;
}

.submit-button:hover {
  background-color: #1d4ed8; /* hover:bg-blue-700 */
}

.submit-button-disabled {
  background-color: #60a5fa; /* bg-blue-400 */
  cursor: not-allowed;
  opacity: 0.8;
}

/* ------------------- FOOTER ------------------- */
.footer-main {
  background-color: #f3f4f6; /* bg-gray-100 */
  border-top: 1px solid #e5e7eb; /* border-t border-gray-200 */
  padding-top: 16px; /* py-4 */
  padding-bottom: 16px; /* py-4 */
  margin-top: 48px; /* mt-12 */
}

.footer-content {
  max-width: 1280px; /* max-w-7xl */
  margin-left: auto;
  margin-right: auto;
  padding-left: 16px; /* px-4 */
  padding-right: 16px; /* px-4 */
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 14px; /* text-sm */
  color: #6b7280; /* text-gray-500 */
  gap: 16px; /* space-x-4 */
}

.footer-link:hover {
  color: #2563eb; /* hover:text-blue-600 */
  transition: color 150ms ease-in-out;
}

.social-icons {
  display: flex;
  gap: 12px; /* space-x-3 */
  font-size: 20px; /* text-lg */
}

.social-link {
  color: #6b7280; /* text-gray-500 */
  transition: color 150ms ease-in-out;
}
.social-link:hover {
  color: #2563eb; /* hover:text-blue-600 */
}

.social-icon {
  width: 20px; /* w-5 */
  height: 20px; /* h-5 */
}
</style>
