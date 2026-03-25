<script setup>
import { ref, reactive } from "vue";

const form = reactive({
  email: "",
  subject: "",
  description: "",
  inquiryType: "",
  deviceType: "",
  banType: "",
  username: "",
  appVersion: "",
  osVersion: "",
  userAgent: "",
});

const fileName = ref(null);

// --- DATI STATICI ---
const inquiryTypes = [
  "Account Recovery",
  "Bug Report",
  "Feature Request",
  "General Question",
  "Ban Appeal",
];

const deviceTypes = ["Desktop Web", "Mobile Web", "Android App", "iOS App"];

// --- METODI ---
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  if (file) {
    fileName.value = file.name;
    console.log("File selezionato:", file);
  }
};

const submitForm = () => {
  const payload = { ...form, fileName: fileName.value };
  console.log("Dati Form inviati:", JSON.stringify(payload, null, 2));

  // In un'applicazione reale, qui avverrebbe l'invio al server.
  // Nota: ho rimosso l'alert per evitare problemi nell'iframe, ma puoi re-integrarlo
  // o sostituirlo con un modal custom se necessario.
  console.log(`Richiesta inviata (simulazione). Oggetto: ${form.subject}`);

  // Logica di reset (opzionale)
  // Object.keys(form).forEach(key => form[key] = '');
  // fileName.value = null;
};
</script>

<template>
  <div class="flex flex-col min-h-screen bg-gray-50 font-sans">
    <!-- HEADER -->
    <header class="bg-malBlue text-white py-2 px-4 md:px-8 shadow-lg z-10">
      <div
        class="max-w-6xl mx-auto flex flex-col md:flex-row items-center justify-between gap-4"
      >
        <div class="flex items-center gap-2 font-bold text-xl">
          <span class="bg-black text-white px-1 rounded-sm text-base">MAL</span>
          <span>MyAnimeList Help Center</span>
        </div>

        <div class="flex items-center gap-6 w-full md:w-auto justify-end">
          <div class="relative w-full md:w-64">
            <span
              class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none text-gray-400"
            >
              <i class="fas fa-search text-sm"></i>
            </span>
            <input
              type="text"
              placeholder="Search articles..."
              class="w-full pl-10 pr-3 py-1.5 text-sm text-gray-800 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-300"
            />
          </div>
          <nav class="hidden md:flex gap-4 text-sm font-medium">
            <a href="#" class="hover:text-gray-200 transition-colors"
              >Back to MAL</a
            >
            <a href="#" class="hover:text-gray-200 transition-colors"
              >Contact Us</a
            >
          </nav>
        </div>
      </div>
    </header>

    <!-- MAIN CONTENT -->
    <main class="flex-grow max-w-3xl mx-auto w-full px-4 py-10">
      <!-- Breadcrumbs -->
      <nav class="text-sm text-malBlue mb-8 hover:underline cursor-pointer">
        MyAnimeList Official FAQ <span class="text-gray-400 mx-2">/</span>
        <span class="text-gray-600 no-underline cursor-default"
          >Submit a request</span
        >
      </nav>

      <h1 class="text-3xl font-bold text-gray-800 mb-8">
        Contact Customer Support
      </h1>

      <!-- Form Container -->
      <form
        @submit.prevent="submitForm"
        class="space-y-6 bg-white p-6 md:p-10 rounded-xl shadow-2xl border border-gray-100"
      >
        <!-- Ciclo sui campi del form -->
        <div
          v-for="(field, key) in form"
          :key="key"
          class="form-group"
          :class="{
            hidden:
              [
                'banType',
                'username',
                'appVersion',
                'osVersion',
                'userAgent',
              ].includes(key) && form.inquiryType === 'Ban Appeal',
          }"
        >
          <!-- Logica di visualizzazione basata sul tipo di campo -->

          <!-- Campi Dropdown -->
          <template
            v-if="['inquiryType', 'deviceType', 'banType'].includes(key)"
          >
            <label
              class="block text-xs uppercase tracking-wider font-semibold text-gray-700 mb-2"
            >
              {{ key.replace(/([A-Z])/g, " $1").trim() }}
              <span v-if="!['banType'].includes(key)" class="text-red-500"
                >*</span
              >
            </label>
            <div class="relative">
              <select
                v-model="form[key]"
                :required="!['banType'].includes(key)"
                class="w-full border border-gray-300 rounded-lg px-4 py-2 appearance-none focus:outline-none focus:border-malBlue focus:ring-2 focus:ring-malBlue bg-white transition-colors"
              >
                <option value="" disabled>
                  {{ !["banType"].includes(key) ? "Select a type" : "-" }}
                </option>
                <option
                  v-if="key === 'inquiryType'"
                  v-for="type in inquiryTypes"
                  :key="type"
                  :value="type"
                >
                  {{ type }}
                </option>
                <option
                  v-else-if="key === 'deviceType'"
                  v-for="device in deviceTypes"
                  :key="device"
                  :value="device"
                >
                  {{ device }}
                </option>
                <template v-else-if="key === 'banType'">
                  <option value="Ip Ban">IP Ban</option>
                  <option value="Account Ban">Account Ban</option>
                </template>
              </select>
              <div
                class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-2 text-gray-700"
              >
                <i class="fas fa-chevron-down text-xs"></i>
              </div>
            </div>
          </template>

          <!-- Campo Descrizione -->
          <template v-else-if="key === 'description'">
            <label
              class="block text-xs uppercase tracking-wider font-semibold text-gray-700 mb-2"
            >
              Description <span class="text-red-500">*</span>
            </label>
            <textarea
              v-model="form.description"
              required
              rows="6"
              placeholder="Please provide a detailed explanation of your issue or request..."
              class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:outline-none focus:border-malBlue focus:ring-2 focus:ring-malBlue resize-y transition-colors"
            ></textarea>
          </template>

          <!-- Campi Testo/Email -->
          <template v-else>
            <label
              class="block text-xs uppercase tracking-wider font-semibold text-gray-700 mb-2"
            >
              {{ key.replace(/([A-Z])/g, " $1").trim() }}
              <span
                v-if="['email', 'subject'].includes(key)"
                class="text-red-500"
                >*</span
              >
            </label>
            <input
              v-model="form[key]"
              :type="key === 'email' ? 'email' : 'text'"
              :required="['email', 'subject'].includes(key)"
              :placeholder="key === 'email' ? 'your.email@example.com' : ''"
              class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:outline-none focus:border-malBlue focus:ring-2 focus:ring-malBlue transition-colors"
            />
          </template>
        </div>

        <!-- Attachments (File) -->
        <div class="form-group pt-4">
          <label
            class="block text-xs uppercase tracking-wider font-semibold text-gray-700 mb-2"
          >
            Attachments (optional)
          </label>
          <div
            class="border-2 border-dashed border-gray-300 rounded-lg px-6 py-10 flex flex-col justify-center items-center bg-gray-50 hover:bg-gray-100 transition-colors cursor-pointer relative group"
          >
            <input
              type="file"
              @change="handleFileUpload"
              class="absolute inset-0 opacity-0 cursor-pointer w-full h-full"
            />
            <i class="fas fa-cloud-upload-alt text-3xl text-gray-400 mb-2"></i>
            <span
              class="text-malBlue text-base font-semibold group-hover:underline"
              >Choose file</span
            >
            <span class="text-gray-500 text-sm mt-1"
              >or drag and drop here (max 5MB)</span
            >
          </div>

          <!-- Visualizzazione File allegato -->
          <div
            v-if="fileName"
            class="mt-3 p-2 bg-gray-100 border border-gray-200 rounded-lg text-sm text-gray-700 flex items-center justify-between"
          >
            <div>
              <i class="fas fa-paperclip mr-2 text-malBlue"></i> {{ fileName }}
            </div>
            <!-- Aggiungi un pulsante di rimozione -->
            <button
              type="button"
              @click="fileName = null"
              class="text-red-500 hover:text-red-700 transition-colors"
            >
              <i class="fas fa-times-circle"></i>
            </button>
          </div>
        </div>

        <!-- Submit Button -->
        <div class="pt-8 pb-4 flex justify-end">
          <button
            type="submit"
            class="bg-malBlue hover:bg-malDark text-white font-semibold py-2.5 px-8 rounded-lg text-base shadow-lg hover:shadow-xl transform hover:scale-[1.01] transition duration-300 ease-in-out"
          >
            Submit Request
          </button>
        </div>
      </form>
    </main>

    <!-- FOOTER -->
    <footer class="border-t border-gray-200 bg-white py-8 mt-auto">
      <div
        class="max-w-6xl mx-auto px-4 flex flex-col md:flex-row items-center justify-center md:justify-between gap-4"
      >
        <div class="text-sm text-gray-600">
          © 2024 MyAnimeList Co.,Ltd., All Rights Reserved.
        </div>

        <div class="flex gap-6 text-gray-500">
          <a
            href="#"
            class="hover:text-malBlue transition-colors"
            aria-label="Facebook"
            ><i class="fab fa-facebook-f"></i
          ></a>
          <a
            href="#"
            class="hover:text-malBlue transition-colors"
            aria-label="Twitter"
            ><i class="fab fa-twitter"></i
          ></a>
          <a
            href="#"
            class="hover:text-malBlue transition-colors"
            aria-label="Instagram"
            ><i class="fab fa-instagram"></i
          ></a>
          <a
            href="#"
            class="hover:text-malBlue transition-colors"
            aria-label="YouTube"
            ><i class="fab fa-youtube"></i
          ></a>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* Stili generali e costanti */
.bg-malBlue {
  background-color: #2e51a2;
}

.bg-malDark {
  background-color: #1d439b;
}

.form-group {
  /* Aumentato il margine inferiore per più aria tra i campi */
  margin-bottom: 1.75rem;
}

/* Migliora l'effetto focus per una maggiore visibilità e coerenza */
input:focus,
select:focus,
textarea:focus {
  border-color: #2e51a2 !important;
  /* Aggiungo un'ombra blu soft per l'effetto "ring" di Tailwind */
  box-shadow: 0 0 0 2px rgba(46, 81, 162, 0.4);
}

/* Stili per il contenitore principale */
.font-sans {
  font-family: "Verdana", "Arial", sans-serif;
}
</style>
