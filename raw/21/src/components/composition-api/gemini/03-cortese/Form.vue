<script setup>
import { ref, reactive } from 'vue';

// --- State for form fields ---
const formData = reactive({
  assistanceType: "Assistenza per l'account",
  email: '',
  problemType: '',
  subject: '',
  details: '',
  attachments: [],
});

// --- Options for select fields ---
const assistanceOptions = ref(["Assistenza per l'account", "Feedback sul prodotto", "Domanda generale"]);
const problemOptions = ref([
  "Stato dell'account",
  "Problemi con l'email",
  "Problemi con la password",
  "Problemi di sicurezza",
  "Problemi con il nome utente",
  "Dov'è il mio post?",
]);

// --- State for custom dropdowns ---
const isAssistanceDropdownOpen = ref(false);
const isProblemDropdownOpen = ref(false);

const selectAssistance = (option) => {
  formData.assistanceType = option;
  isAssistanceDropdownOpen.value = false;
};

const selectProblem = (option) => {
  formData.problemType = option;
  isProblemDropdownOpen.value = false;
};

// --- Rich Text Editor Logic ---
const editor = ref(null);

const applyStyle = (command, value = null) => {
  document.execCommand(command, false, value);
  editor.value.focus();
};

const insertLink = () => {
  const url = prompt("Inserisci l'URL del link:");
  if (url) {
    applyStyle('createLink', url);
  }
};

// --- File Upload Logic ---
const fileInput = ref(null);

const openFilePicker = () => {
  fileInput.value.click();
};

const handleFileChange = (event) => {
  addFiles([...event.target.files]);
};

const handleDrop = (event) => {
  event.preventDefault();
  addFiles([...event.dataTransfer.files]);
  event.currentTarget.classList.remove('dragover');
};

const addFiles = (files) => {
  for (const file of files) {
    // Avoid adding duplicates
    if (!formData.attachments.some(f => f.name === file.name && f.size === file.size)) {
      formData.attachments.push(file);
    }
  }
};

const removeFile = (index) => {
  formData.attachments.splice(index, 1);
};

// --- Form Submission ---
const submitForm = () => {
  // Update details from contenteditable div
  formData.details = editor.value.innerHTML;
  
  console.log("Dati del form inviati:");
  console.log(JSON.stringify(formData, (key, value) => {
    if (key === 'attachments') {
      // Convert File objects to just their names for readability
      return value.map(file => file.name);
    }
    return value;
  }, 2));
};
</script>

<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    <form @submit.prevent="submitForm">

      <!-- Assistance Type Dropdown -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <div class="custom-select">
          <div class="select-selected" @click="isAssistanceDropdownOpen = !isAssistanceDropdownOpen">
            {{ formData.assistanceType }}
            <span class="arrow" :class="{ 'up': isAssistanceDropdownOpen }"></span>
          </div>
          <div class="select-items" v-if="isAssistanceDropdownOpen">
            <div v-for="option in assistanceOptions" :key="option" @click="selectAssistance(option)">
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Email Field -->
      <div class="form-group">
        <label for="email">Indirizzo email</label>
        <input type="email" id="email" v-model="formData.email" required>
      </div>

      <!-- Problem Type Dropdown -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <div class="custom-select">
          <div class="select-selected" @click="isProblemDropdownOpen = !isProblemDropdownOpen">
            {{ formData.problemType || 'Seleziona un problema...' }}
             <span class="arrow" :class="{ 'up': isProblemDropdownOpen }"></span>
          </div>
          <div class="select-items" v-if="isProblemDropdownOpen">
            <div v-for="option in problemOptions" :key="option" @click="selectProblem(option)">
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Subject Field -->
      <div class="form-group">
        <label for="subject">Oggetto della richiesta</label>
        <input type="text" id="subject" v-model="formData.subject" required>
      </div>

      <!-- Details Rich Text Editor -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor-toolbar">
            <select @change="applyStyle('formatBlock', $event.target.value)">
                <option value="p">Testo normale</option>
                <option value="h1">Intestazione 1</option>
                <option value="h2">Intestazione 2</option>
                <option value="h3">Intestazione 3</option>
            </select>
            <button type="button" @click="applyStyle('bold')"><b>B</b></button>
            <button type="button" @click="applyStyle('italic')"><i>I</i></button>
            <button type="button" @click="applyStyle('insertUnorderedList')">●</button>
            <button type="button" @click="applyStyle('insertOrderedList')">1.</button>
            <button type="button" @click="applyStyle('formatBlock', 'pre')">&lt;/&gt;</button>
            <button type="button" @click="insertLink()">🔗</button>
            <button type="button" @click="applyStyle('formatBlock', 'blockquote')">"</button>
        </div>
        <div ref="editor" class="editor-content" contenteditable="true"></div>
      </div>

      <!-- Attachments -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div 
          class="drop-area" 
          @click="openFilePicker"
          @dragover.prevent
          @dragenter.prevent="($event) => $event.currentTarget.classList.add('dragover')"
          @dragleave.prevent="($event) => $event.currentTarget.classList.remove('dragover')"
          @drop.prevent="handleDrop"
        >
          Aggiungi un file oppure trascina i file qui
          <input type="file" ref="fileInput" @change="handleFileChange" multiple hidden>
        </div>
        <div class="file-list" v-if="formData.attachments.length > 0">
          <div v-for="(file, index) in formData.attachments" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file-btn">×</button>
          </div>
        </div>
      </div>

      <!-- Submit Button -->
      <button type="submit" class="submit-btn">Invia</button>
    </form>
  </div>
</template>

<style scoped>
.form-container {
  max-width: 700px;
  margin: 2rem auto;
  padding: 2rem;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 2rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  color: #555;
  font-weight: 600;
}

input[type="text"],
input[type="email"] {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
  transition: border-color 0.2s;
}

input[type="text"]:focus,
input[type="email"]:focus {
  outline: none;
  border-color: #007bff;
}

/* Custom Select */
.custom-select {
  position: relative;
}

.select-selected {
  background-color: #fff;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.arrow {
  border: solid #555;
  border-width: 0 2px 2px 0;
  display: inline-block;
  padding: 3px;
  transform: rotate(45deg);
  transition: transform 0.2s;
}
.arrow.up {
    transform: rotate(-135deg);
}

.select-items {
  position: absolute;
  background-color: #fff;
  top: 100%;
  left: 0;
  right: 0;
  border: 1px solid #ccc;
  border-top: none;
  border-radius: 0 0 4px 4px;
  z-index: 99;
  max-height: 200px;
  overflow-y: auto;
}

.select-items div {
  padding: 0.75rem;
  cursor: pointer;
}

.select-items div:hover {
  background-color: #f1f1f1;
}

/* Rich Text Editor */
.editor-toolbar {
    background-color: #f0f0f0;
    border: 1px solid #ccc;
    border-bottom: none;
    padding: 5px;
    border-radius: 4px 4px 0 0;
}
.editor-toolbar button, .editor-toolbar select {
    margin-right: 5px;
    padding: 5px 10px;
    border: 1px solid #ddd;
    background-color: #fff;
    cursor: pointer;
}
.editor-toolbar button:hover, .editor-toolbar select:hover {
    background-color: #e9e9e9;
}
.editor-content {
    border: 1px solid #ccc;
    padding: 10px;
    min-height: 150px;
    border-radius: 0 0 4px 4px;
    background-color: #fff;
}
.editor-content:focus {
    outline: none;
    border-color: #007bff;
}

/* File Drop Area */
.drop-area {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 2rem;
  text-align: center;
  color: #888;
  cursor: pointer;
  transition: border-color 0.2s, background-color 0.2s;
}

.drop-area.dragover,
.drop-area:hover {
  border-color: #007bff;
  background-color: #f0f8ff;
}

.file-list {
  margin-top: 1rem;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  background-color: #e9ecef;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}

.remove-file-btn {
  border: none;
  background: none;
  color: #dc3545;
  font-size: 1.2rem;
  font-weight: bold;
  cursor: pointer;
}

/* Submit Button */
.submit-btn {
  width: 100%;
  padding: 0.85rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #0056b3;
}
</style>
