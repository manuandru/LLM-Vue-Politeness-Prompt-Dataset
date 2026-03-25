<script setup>
import { ref, computed } from 'vue'

const assistenzaTipo = ref(['Assistenza per l\'account'])
const email = ref('')
const problemaTipo = ref([])
const oggetto = ref('')
const dettagli = ref('')
const files = ref([])

const isAssistenzaOpen = ref(false)
const isProblemaOpen = ref(false)

const assistenzaOptions = [
  'Assistenza per l\'account',
  'Supporto tecnico',
  'Informazioni generali',
  'Fatturazione'
]

const problemaOptions = [
  'Stato dell\'account',
  'Problemi con l\'email',
  'Problemi con la password',
  'Problemi di sicurezza',
  'Problemi con il nome utente',
  'Dov\'è il mio post?'
]

const paragraphStyle = ref('p')
const dettagliEditor = ref(null)

const toggleAssistenza = (option) => {
  const index = assistenzaTipo.value.indexOf(option)
  if (index > -1) {
    assistenzaTipo.value.splice(index, 1)
  } else {
    assistenzaTipo.value.push(option)
  }
  isAssistenzaOpen.value = false
}

const toggleProblema = (option) => {
  const index = problemaTipo.value.indexOf(option)
  if (index > -1) {
    problemaTipo.value.splice(index, 1)
  } else {
    problemaTipo.value.push(option)
  }
  isProblemaOpen.value = false
}

const applyStyle = (command, value = null) => {
  document.execCommand(command, false, value)
  dettagliEditor.value?.focus()
}

const applyParagraphStyle = () => {
  const tag = paragraphStyle.value
  if (tag === 'p') {
    applyStyle('formatBlock', '<p>')
  } else if (tag === 'h1' || tag === 'h2' || tag === 'h3') {
    applyStyle('formatBlock', `<${tag}>`)
  }
}

const insertLink = () => {
  const url = prompt('Inserisci URL:')
  if (url) {
    applyStyle('createLink', url)
  }
}

const onFileChange = (event) => {
  const selectedFiles = Array.from(event.target.files)
  files.value.push(...selectedFiles)
}

const onFileDrop = (event) => {
  event.preventDefault()
  const droppedFiles = Array.from(event.dataTransfer.files)
  files.value.push(...droppedFiles)
}

const removeFile = (index) => {
  files.value.splice(index, 1)
}

const onDragOver = (event) => {
  event.preventDefault()
}

const updateDettagli = () => {
  dettagli.value = dettagliEditor.value?.innerHTML || ''
}

const submitForm = () => {
  console.log('=== DATI FORM ===')
  console.log('Per cosa hai bisogno di assistenza?:', assistenzaTipo.value)
  console.log('Indirizzo email:', email.value)
  console.log('Che tipo di problemi si stanno verificando con l\'account?:', problemaTipo.value)
  console.log('Oggetto della richiesta:', oggetto.value)
  console.log('Dettagli della richiesta:', dettagli.value)
  console.log('Allegati:', files.value.map(f => f.name))
  console.log('=================')
}
</script>

<template>
  <div class="form-container">
    <h1 class="form-title">Invia una richiesta</h1>
    
    <form @submit.prevent="submitForm">
      <!-- Campo assistenza -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <div class="select-wrapper">
          <div class="select-display" @click="isAssistenzaOpen = !isAssistenzaOpen">
            {{ assistenzaTipo.join(', ') || 'Seleziona...' }}
            <span class="arrow">▼</span>
          </div>
          <div v-if="isAssistenzaOpen" class="select-dropdown">
            <div 
              v-for="option in assistenzaOptions" 
              :key="option"
              class="select-option"
              :class="{ selected: assistenzaTipo.includes(option) }"
              @click="toggleAssistenza(option)"
            >
              <input type="checkbox" :checked="assistenzaTipo.includes(option)" />
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Email -->
      <div class="form-group">
        <label>Indirizzo email</label>
        <input type="email" v-model="email" class="form-input" required />
      </div>

      <!-- Tipo problema -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <div class="select-wrapper">
          <div class="select-display" @click="isProblemaOpen = !isProblemaOpen">
            {{ problemaTipo.join(', ') || 'Seleziona...' }}
            <span class="arrow">▼</span>
          </div>
          <div v-if="isProblemaOpen" class="select-dropdown">
            <div 
              v-for="option in problemaOptions" 
              :key="option"
              class="select-option"
              :class="{ selected: problemaTipo.includes(option) }"
              @click="toggleProblema(option)"
            >
              <input type="checkbox" :checked="problemaTipo.includes(option)" />
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Oggetto -->
      <div class="form-group">
        <label>Oggetto della richiesta</label>
        <input type="text" v-model="oggetto" class="form-input" required />
      </div>

      <!-- Dettagli con editor -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor-container">
          <div class="editor-toolbar">
            <select v-model="paragraphStyle" @change="applyParagraphStyle" class="toolbar-select">
              <option value="p">Testo normale</option>
              <option value="h1">Intestazione 1</option>
              <option value="h2">Intestazione 2</option>
              <option value="h3">Intestazione 3</option>
            </select>
            <button type="button" @click="applyStyle('bold')" class="toolbar-btn" title="Grassetto">
              <strong>B</strong>
            </button>
            <button type="button" @click="applyStyle('italic')" class="toolbar-btn" title="Corsivo">
              <em>I</em>
            </button>
            <button type="button" @click="applyStyle('insertUnorderedList')" class="toolbar-btn" title="Elenco puntato">
              ⋮
            </button>
            <button type="button" @click="applyStyle('insertOrderedList')" class="toolbar-btn" title="Elenco numerato">
              1.
            </button>
            <button type="button" @click="applyStyle('formatBlock', '<pre>')" class="toolbar-btn" title="Blocco di codice">
              &lt;/&gt;
            </button>
            <button type="button" @click="insertLink" class="toolbar-btn" title="Inserisci/modifica link">
              🔗
            </button>
            <button type="button" @click="applyStyle('formatBlock', '<blockquote>')" class="toolbar-btn" title="Virgolette">
              ❝❞
            </button>
          </div>
          <div 
            ref="dettagliEditor"
            class="editor-content"
            contenteditable="true"
            @input="updateDettagli"
          ></div>
        </div>
      </div>

      <!-- Allegati -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div 
          class="file-drop-area"
          @drop="onFileDrop"
          @dragover="onDragOver"
          @click="$refs.fileInput.click()"
        >
          Aggiungi un file oppure trascina i file qui
        </div>
        <input 
          type="file" 
          ref="fileInput" 
          @change="onFileChange" 
          multiple 
          style="display: none"
        />
        <div v-if="files.length > 0" class="file-list">
          <div v-for="(file, index) in files" :key="index" class="file-item">
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file">✕</button>
          </div>
        </div>
      </div>

      <!-- Submit button -->
      <button type="submit" class="submit-btn">Invia</button>
    </form>
  </div>
</template>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

.form-title {
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 30px;
  color: #1a1a1a;
}

.form-group {
  margin-bottom: 24px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #333;
  font-size: 14px;
}

.form-input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.form-input:focus {
  outline: none;
  border-color: #4a90e2;
}

/* Select personalizzato */
.select-wrapper {
  position: relative;
  width: 100%;
}

.select-display {
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: white;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  min-height: 20px;
}

.select-display:hover {
  border-color: #999;
}

.arrow {
  font-size: 12px;
  color: #666;
}

.select-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 1px solid #ccc;
  border-top: none;
  border-radius: 0 0 4px 4px;
  max-height: 200px;
  overflow-y: auto;
  z-index: 10;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.select-option {
  padding: 10px 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}

.select-option:hover {
  background: #f5f5f5;
}

.select-option.selected {
  background: #e3f2fd;
}

.select-option input[type="checkbox"] {
  cursor: pointer;
}

/* Editor */
.editor-container {
  border: 1px solid #ccc;
  border-radius: 4px;
  overflow: hidden;
}

.editor-toolbar {
  background: #f5f5f5;
  padding: 8px;
  border-bottom: 1px solid #ccc;
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
}

.toolbar-select {
  padding: 4px 8px;
  border: 1px solid #ccc;
  border-radius: 3px;
  background: white;
  cursor: pointer;
  font-size: 13px;
}

.toolbar-btn {
  padding: 4px 10px;
  border: 1px solid #ccc;
  border-radius: 3px;
  background: white;
  cursor: pointer;
  font-size: 14px;
  min-width: 32px;
}

.toolbar-btn:hover {
  background: #e0e0e0;
}

.toolbar-btn:active {
  background: #d0d0d0;
}

.editor-content {
  min-height: 200px;
  padding: 12px;
  background: white;
  outline: none;
  font-size: 14px;
  line-height: 1.6;
}

.editor-content:focus {
  border-color: #4a90e2;
}

/* Stili per le intestazioni nell'editor */
.editor-content :deep(h1) {
  font-size: 32px;
  font-weight: 700;
  margin: 16px 0 12px 0;
  line-height: 1.2;
  color: #1a1a1a;
}

.editor-content :deep(h2) {
  font-size: 24px;
  font-weight: 600;
  margin: 14px 0 10px 0;
  line-height: 1.3;
  color: #2a2a2a;
}

.editor-content :deep(h3) {
  font-size: 18px;
  font-weight: 600;
  margin: 12px 0 8px 0;
  line-height: 1.4;
  color: #3a3a3a;
}

.editor-content :deep(p) {
  font-size: 14px;
  margin: 8px 0;
  line-height: 1.6;
}

.editor-content :deep(blockquote) {
  border-left: 4px solid #ccc;
  padding-left: 16px;
  margin: 12px 0;
  color: #666;
  font-style: italic;
}

.editor-content :deep(pre) {
  background: #f5f5f5;
  padding: 12px;
  border-radius: 4px;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
  font-size: 13px;
}

.editor-content :deep(ul),
.editor-content :deep(ol) {
  padding-left: 24px;
  margin: 8px 0;
}

.editor-content :deep(a) {
  color: #4a90e2;
  text-decoration: underline;
}

/* File upload */
.file-drop-area {
  border: 2px dashed #ccc;
  border-radius: 4px;
  padding: 40px;
  text-align: center;
  cursor: pointer;
  color: #666;
  transition: all 0.3s;
}

.file-drop-area:hover {
  border-color: #4a90e2;
  background: #f9f9f9;
}

.file-list {
  margin-top: 12px;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background: #f5f5f5;
  border-radius: 4px;
  margin-bottom: 6px;
}

.file-item span {
  font-size: 14px;
  color: #333;
}

.remove-file {
  background: #ff4444;
  color: white;
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  cursor: pointer;
  font-size: 16px;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.remove-file:hover {
  background: #cc0000;
}

/* Submit button */
.submit-btn {
  background: #4a90e2;
  color: white;
  border: none;
  padding: 12px 32px;
  border-radius: 4px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
}

.submit-btn:hover {
  background: #357abd;
}

.submit-btn:active {
  background: #2868a8;
}
</style>
