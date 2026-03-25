<script setup>
import { ref, reactive } from 'vue';

// Form data
const formData = reactive({
  assistanceType: ['Assistenza per l\'account'],
  email: '',
  problemType: [],
  subject: '',
  details: '',
  attachments: []
});

// Options for problem types
const problemOptions = [
  'Stato dell\'account',
  'Problemi con l\'email',
  'Problemi con la password',
  'Problemi di sicurezza',
  'Problemi con il nome utente',
  'Dov\'è il mio post?'
];

const assistanceOptions = ['Assistenza per l\'account', 'Altro'];

// State for custom selects
const isAssistanceOpen = ref(false);
const isProblemOpen = ref(false);

function toggleDropdown(dropdown) {
  if (dropdown === 'assistance') {
    isAssistanceOpen.value = !isAssistanceOpen.value;
  } else if (dropdown === 'problem') {
    isProblemOpen.value = !isProblemOpen.value;
  }
}

function selectOption(option, field) {
  const collection = formData[field];
  if (collection.includes(option)) {
    const index = collection.indexOf(option);
    collection.splice(index, 1);
  } else {
    collection.push(option);
  }
  if (field === 'assistanceType') {
      isAssistanceOpen.value = false;
  }
  isProblemOpen.value = false; // Always close problem dropdown on selection
}

// --- Rich Text Editor Logic ---
const detailsEditor = ref(null);

function formatDoc(command, value = null) {
    document.execCommand(command, false, value);
    detailsEditor.value.focus();
    formData.details = detailsEditor.value.innerHTML;
}

function insertLink() {
    const url = prompt("Inserisci l'URL del link:");
    if (url) {
        formatDoc('createLink', url);
    }
}

function onDetailsInput() {
    formData.details = detailsEditor.value.innerHTML;
}

// --- File Upload Logic ---
const isDragging = ref(false);

function handleFileSelect(event) {
  addFiles(event.target.files);
  // Reset file input to allow selecting the same file again
  event.target.value = '';
}

function handleDrop(event) {
  event.preventDefault();
  isDragging.value = false;
  addFiles(event.dataTransfer.files);
}

function addFiles(files) {
  for (const file of files) {
    if (!formData.attachments.some(f => f.name === file.name && f.size === file.size)) {
        formData.attachments.push(file);
    }
  }
}

function removeFile(index) {
  formData.attachments.splice(index, 1);
}

// --- Form Submission ---
function handleSubmit() {
  console.log("Dati del form inviati:");
  console.log(JSON.stringify(formData, (key, value) => {
    if (key === 'attachments') {
        return value.map(file => ({ name: file.name, size: file.size, type: file.type }));
    }
    return value;
  }, 2));
}
</script>

<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    <form @submit.prevent="handleSubmit">

      <!-- Assistance Type -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <div class="custom-select" @click.stop>
          <div class="select-selected" @click="toggleDropdown('assistance')">
            <span v-if="formData.assistanceType.length === 0" class="placeholder">Seleziona un'opzione</span>
            <div v-else class="selected-items">
                <span v-for="item in formData.assistanceType" :key="item" class="selected-item">
                    {{ item }}
                </span>
            </div>
          </div>
          <div v-if="isAssistanceOpen" class="select-items">
            <div v-for="option in assistanceOptions" :key="option" @click="selectOption(option, 'assistanceType')">
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label for="email">Indirizzo email</label>
        <input type="email" id="email" v-model="formData.email" required>
      </div>

      <!-- Problem Type -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <div class="custom-select" @click.stop>
          <div class="select-selected" @click="toggleDropdown('problem')">
             <span v-if="formData.problemType.length === 0" class="placeholder">Seleziona i problemi...</span>
             <div v-else class="selected-items">
                <span v-for="item in formData.problemType" :key="item" class="selected-item">
                    {{ item }}
                    <span class="remove-item" @click.stop="selectOption(item, 'problemType')">&times;</span>
                </span>
             </div>
          </div>
          <div v-if="isProblemOpen" class="select-items">
            <div v-for="option in problemOptions" :key="option" @click="selectOption(option, 'problemType')">
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Subject -->
      <div class="form-group">
        <label for="subject">Oggetto della richiesta</label>
        <input type="text" id="subject" v-model="formData.subject" required>
      </div>

      <!-- Details -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor-toolbar">
            <select @change="formatDoc('formatBlock', $event.target.value)">
                <option value="p">Testo normale</option>
                <option value="h1">Intestazione 1</option>
                <option value="h2">Intestazione 2</option>
                <option value="h3">Intestazione 3</option>
            </select>
            <button type="button" @click="formatDoc('bold')"><b>B</b></button>
            <button type="button" @click="formatDoc('italic')"><i>I</i></button>
            <button type="button" @click="formatDoc('insertUnorderedList')">&bull;</button>
            <button type="button" @click="formatDoc('insertOrderedList')">1.</button>
            <button type="button" @click="formatDoc('formatBlock', 'pre')">&lt;/&gt;</button>
            <button type="button" @click="insertLink()">&#128279;</button>
            <button type="button" @click="formatDoc('formatBlock', 'blockquote')">&rdquo;</button>
        </div>
        <div
          ref="detailsEditor"
          class="editor-content"
          contenteditable="true"
          @input="onDetailsInput"
        ></div>
      </div>

      <!-- Attachments -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div
          class="drop-zone"
          @click="$refs.fileInput.click()"
          @dragover.prevent="isDragging = true"
          @dragleave.prevent="isDragging = false"
          @drop="handleDrop"
          :class="{ 'is-dragging': isDragging }"
        >
          Aggiungi un file oppure trascina i file qui
          <input type="file" ref="fileInput" @change="handleFileSelect" multiple hidden>
        </div>
        <div class="file-list" v-if="formData.attachments.length > 0">
          <div v-for="(file, index) in formData.attachments" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file-btn">&times;</button>
          </div>
        </div>
      </div>

      <!-- Submit -->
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
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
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
  font-weight: bold;
}

input[type="email"],
input[type="text"],
.editor-content {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
  font-size: 1rem;
}

input:focus, .editor-content:focus {
    border-color: #007bff;
    outline: none;
    box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.25);
}

.submit-btn {
  display: block;
  width: 100%;
  padding: 0.75rem;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1.1rem;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-btn:hover {
  background-color: #0056b3;
}

/* Custom Select */
.custom-select {
  position: relative;
  width: 100%;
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
  min-height: 48px;
}
.select-selected:after {
  content: "";
  width: 0;
  height: 0;
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-top: 5px solid #555;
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
  border-bottom: 1px solid #eee;
}
.select-items div:hover {
  background-color: #f1f1f1;
}
.placeholder {
    color: #888;
}
.selected-items {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
}
.selected-item {
    background-color: #e0e0e0;
    padding: 5px 8px;
    border-radius: 4px;
    display: flex;
    align-items: center;
}
.remove-item {
    margin-left: 8px;
    cursor: pointer;
    font-weight: bold;
}

/* Editor */
.editor-toolbar {
    background-color: #f1f1f1;
    border: 1px solid #ccc;
    border-bottom: none;
    padding: 5px;
    border-radius: 4px 4px 0 0;
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
}
.editor-toolbar button, .editor-toolbar select {
    background: #fff;
    border: 1px solid #ddd;
    border-radius: 3px;
    cursor: pointer;
    padding: 5px 10px;
    font-size: 14px;
}
.editor-toolbar button:hover, .editor-toolbar select:hover {
    background: #eee;
}
.editor-content {
    min-height: 150px;
    border-radius: 0 0 4px 4px;
    padding: 10px;
    background: #fff;
}

/* Drop Zone */
.drop-zone {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 2rem;
  text-align: center;
  color: #888;
  cursor: pointer;
  transition: background-color 0.2s, border-color 0.2s;
}
.drop-zone.is-dragging, .drop-zone:hover {
  background-color: #f0f8ff;
  border-color: #007bff;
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
  background: none;
  border: none;
  color: #dc3545;
  font-size: 1.2rem;
  font-weight: bold;
  cursor: pointer;
}
</style>
