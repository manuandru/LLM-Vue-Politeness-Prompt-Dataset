<template>
  <div class="form-container">
    <h1>Invia una richiesta</h1>
    
    <form @submit.prevent="handleSubmit">
      <!-- Campo di selezione assistenza -->
      <div class="form-group">
        <label>Per cosa hai bisogno di assistenza?</label>
        <div class="custom-select" @click="toggleDropdown('assistance')" v-click-away="() => closeDropdown('assistance')">
          <div class="select-display">
            {{ formData.assistance || 'Seleziona...' }}
          </div>
          <div v-if="dropdownOpen.assistance" class="select-options">
            <div 
              class="select-option" 
              @click="selectOption('assistance', 'Assistenza per l\'account')"
            >
              Assistenza per l'account
            </div>
          </div>
        </div>
      </div>

      <!-- Campo email -->
      <div class="form-group">
        <label>Indirizzo email</label>
        <input 
          type="email" 
          v-model="formData.email" 
          class="text-input"
          required
        />
      </div>

      <!-- Campo tipo di problema -->
      <div class="form-group">
        <label>Che tipo di problemi si stanno verificando con l'account?</label>
        <div class="custom-select" @click="toggleDropdown('problemType')" v-click-away="() => closeDropdown('problemType')">
          <div class="select-display">
            {{ formData.problemType || 'Seleziona...' }}
          </div>
          <div v-if="dropdownOpen.problemType" class="select-options">
            <div 
              v-for="option in problemOptions" 
              :key="option"
              class="select-option" 
              @click="selectOption('problemType', option)"
            >
              {{ option }}
            </div>
          </div>
        </div>
      </div>

      <!-- Oggetto della richiesta -->
      <div class="form-group">
        <label>Oggetto della richiesta</label>
        <input 
          type="text" 
          v-model="formData.subject" 
          class="text-input"
          required
        />
      </div>

      <!-- Dettagli della richiesta con editor -->
      <div class="form-group">
        <label>Dettagli della richiesta</label>
        <div class="editor-container">
          <div class="editor-toolbar">
            <!-- Stili paragrafo -->
            <div class="toolbar-dropdown" @click="toggleDropdown('paragraphStyle')" v-click-away="() => closeDropdown('paragraphStyle')">
              <button type="button" class="toolbar-button">
                {{ currentParagraphStyle }}
              </button>
              <div v-if="dropdownOpen.paragraphStyle" class="toolbar-options">
                <div 
                  v-for="style in paragraphStyles" 
                  :key="style.value"
                  class="toolbar-option" 
                  @click="applyParagraphStyle(style.value, style.label)"
                >
                  {{ style.label }}
                </div>
              </div>
            </div>

            <button type="button" @click="applyFormat('bold')" class="toolbar-button" title="Grassetto">
              <strong>B</strong>
            </button>
            <button type="button" @click="applyFormat('italic')" class="toolbar-button" title="Corsivo">
              <em>I</em>
            </button>
            <button type="button" @click="applyFormat('bulletList')" class="toolbar-button" title="Elenco puntato">
              ☰
            </button>
            <button type="button" @click="applyFormat('numberedList')" class="toolbar-button" title="Elenco numerato">
              ≡
            </button>
            <button type="button" @click="applyFormat('codeBlock')" class="toolbar-button" title="Blocco di codice">
              &lt;/&gt;
            </button>
            <button type="button" @click="insertLink" class="toolbar-button" title="Inserisci/modifica link">
              🔗
            </button>
            <button type="button" @click="applyFormat('quote')" class="toolbar-button" title="Virgolette">
              "
            </button>
          </div>
          <textarea 
            ref="detailsTextarea"
            v-model="formData.details" 
            class="textarea-input"
            rows="8"
            required
          ></textarea>
        </div>
      </div>

      <!-- Allegati -->
      <div class="form-group">
        <label>Allegati (facoltativo)</label>
        <div 
          class="file-upload-area"
          @click="triggerFileInput"
          @dragover.prevent="handleDragOver"
          @dragleave.prevent="handleDragLeave"
          @drop.prevent="handleDrop"
          :class="{ 'drag-over': isDragging }"
        >
          Aggiungi un file oppure trascina i file qui
        </div>
        <input 
          type="file" 
          ref="fileInput"
          @change="handleFileSelect"
          multiple
          style="display: none"
        />
        
        <!-- Lista file caricati -->
        <div v-if="formData.files.length > 0" class="file-list">
          <div 
            v-for="(file, index) in formData.files" 
            :key="index"
            class="file-item"
          >
            <span>{{ file.name }}</span>
            <button type="button" @click="removeFile(index)" class="remove-file">✕</button>
          </div>
        </div>
      </div>

      <!-- Bottone Invia -->
      <button type="submit" class="submit-button">Invia</button>
    </form>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

// Dati del form
const formData = reactive({
  assistance: 'Assistenza per l\'account',
  email: '',
  problemType: '',
  subject: '',
  details: '',
  files: []
})

// Opzioni per i problemi
const problemOptions = [
  'Stato dell\'account',
  'Problemi con l\'email',
  'Problemi con la password',
  'Problemi di sicurezza',
  'Problemi con il nome utente',
  'Dov\'è il mio post?'
]

// Stili paragrafo
const paragraphStyles = [
  { value: 'normal', label: 'Testo normale' },
  { value: 'h1', label: 'Intestazione 1' },
  { value: 'h2', label: 'Intestazione 2' },
  { value: 'h3', label: 'Intestazione 3' }
]

const currentParagraphStyle = ref('Testo normale')

// Gestione dropdown
const dropdownOpen = reactive({
  assistance: false,
  problemType: false,
  paragraphStyle: false
})

// Riferimenti
const detailsTextarea = ref(null)
const fileInput = ref(null)
const isDragging = ref(false)

// Funzioni dropdown
const toggleDropdown = (dropdown) => {
  dropdownOpen[dropdown] = !dropdownOpen[dropdown]
}

const closeDropdown = (dropdown) => {
  dropdownOpen[dropdown] = false
}

const selectOption = (field, value) => {
  formData[field] = value
}

// Funzioni editor di testo
const applyParagraphStyle = (styleValue, styleLabel) => {
  currentParagraphStyle.value = styleLabel
  const textarea = detailsTextarea.value
  const start = textarea.selectionStart
  const end = textarea.selectionEnd
  const selectedText = formData.details.substring(start, end) || 'Testo di esempio'
  
  let formattedText = ''
  switch(styleValue) {
    case 'h1':
      formattedText = `# ${selectedText}`
      break
    case 'h2':
      formattedText = `## ${selectedText}`
      break
    case 'h3':
      formattedText = `### ${selectedText}`
      break
    default:
      formattedText = selectedText
  }
  
  formData.details = formData.details.substring(0, start) + formattedText + formData.details.substring(end)
}

const applyFormat = (format) => {
  const textarea = detailsTextarea.value
  const start = textarea.selectionStart
  const end = textarea.selectionEnd
  const selectedText = formData.details.substring(start, end) || 'testo'
  
  let formattedText = ''
  switch(format) {
    case 'bold':
      formattedText = `**${selectedText}**`
      break
    case 'italic':
      formattedText = `*${selectedText}*`
      break
    case 'bulletList':
      formattedText = `\n• ${selectedText}`
      break
    case 'numberedList':
      formattedText = `\n1. ${selectedText}`
      break
    case 'codeBlock':
      formattedText = `\`\`\`\n${selectedText}\n\`\`\``
      break
    case 'quote':
      formattedText = `"${selectedText}"`
      break
  }
  
  formData.details = formData.details.substring(0, start) + formattedText + formData.details.substring(end)
  
  // Riposiziona il cursore
  setTimeout(() => {
    textarea.focus()
    textarea.setSelectionRange(start + formattedText.length, start + formattedText.length)
  }, 0)
}

const insertLink = () => {
  const url = prompt('Inserisci l\'URL:')
  if (url) {
    const textarea = detailsTextarea.value
    const start = textarea.selectionStart
    const end = textarea.selectionEnd
    const selectedText = formData.details.substring(start, end) || 'link'
    const linkText = `[${selectedText}](${url})`
    
    formData.details = formData.details.substring(0, start) + linkText + formData.details.substring(end)
  }
}

// Gestione file
const triggerFileInput = () => {
  fileInput.value.click()
}

const handleFileSelect = (event) => {
  const files = Array.from(event.target.files)
  formData.files.push(...files)
}

const handleDragOver = () => {
  isDragging.value = true
}

const handleDragLeave = () => {
  isDragging.value = false
}

const handleDrop = (event) => {
  isDragging.value = false
  const files = Array.from(event.dataTransfer.files)
  formData.files.push(...files)
}

const removeFile = (index) => {
  formData.files.splice(index, 1)
}

// Submit del form
const handleSubmit = () => {
  console.log('=== DATI DEL FORM ===')
  console.log('Per cosa hai bisogno di assistenza:', formData.assistance)
  console.log('Indirizzo email:', formData.email)
  console.log('Tipo di problema:', formData.problemType)
  console.log('Oggetto della richiesta:', formData.subject)
  console.log('Dettagli della richiesta:', formData.details)
  console.log('File allegati:', formData.files.map(f => f.name).join(', ') || 'Nessun file')
  console.log('=====================')
}

// Direttiva personalizzata per click-away
const vClickAway = {
  mounted(el, binding) {
    el.clickAwayEvent = (event) => {
      if (!(el === event.target || el.contains(event.target))) {
        binding.value(event)
      }
    }
    document.addEventListener('click', el.clickAwayEvent)
  },
  unmounted(el) {
    document.removeEventListener('click', el.clickAwayEvent)
  }
}
</script>

<style scoped>
.form-container {
  max-width: 700px;
  margin: 40px auto;
  padding: 30px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

h1 {
  font-size: 28px;
  margin-bottom: 30px;
  color: #2c3e50;
}

.form-group {
  margin-bottom: 25px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #374151;
  font-size: 14px;
}

.text-input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 14px;
  transition: border-color 0.2s;
  box-sizing: border-box;
}

.text-input:focus {
  outline: none;
  border-color: #3b82f6;
}

/* Custom Select */
.custom-select {
  position: relative;
  cursor: pointer;
}

.select-display {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  background: white;
  font-size: 14px;
  box-sizing: border-box;
}

.select-display:hover {
  border-color: #9ca3af;
}

.select-options {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  margin-top: 4px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  z-index: 10;
  max-height: 250px;
  overflow-y: auto;
}

.select-option {
  padding: 10px 12px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.15s;
}

.select-option:hover {
  background-color: #f3f4f6;
}

/* Editor */
.editor-container {
  border: 1px solid #d1d5db;
  border-radius: 6px;
  overflow: hidden;
}

.editor-toolbar {
  display: flex;
  gap: 4px;
  padding: 8px;
  background: #f9fafb;
  border-bottom: 1px solid #d1d5db;
  flex-wrap: wrap;
}

.toolbar-button {
  padding: 6px 12px;
  border: 1px solid #d1d5db;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.15s;
}

.toolbar-button:hover {
  background: #f3f4f6;
  border-color: #9ca3af;
}

.toolbar-dropdown {
  position: relative;
}

.toolbar-options {
  position: absolute;
  top: 100%;
  left: 0;
  background: white;
  border: 1px solid #d1d5db;
  border-radius: 4px;
  margin-top: 4px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  z-index: 10;
  min-width: 150px;
}

.toolbar-option {
  padding: 8px 12px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.15s;
}

.toolbar-option:hover {
  background-color: #f3f4f6;
}

.textarea-input {
  width: 100%;
  padding: 12px;
  border: none;
  font-size: 14px;
  font-family: inherit;
  resize: vertical;
  box-sizing: border-box;
}

.textarea-input:focus {
  outline: none;
}

/* File Upload */
.file-upload-area {
  border: 2px dashed #d1d5db;
  border-radius: 6px;
  padding: 40px 20px;
  text-align: center;
  cursor: pointer;
  transition: all 0.2s;
  color: #6b7280;
  font-size: 14px;
}

.file-upload-area:hover {
  border-color: #9ca3af;
  background: #f9fafb;
}

.file-upload-area.drag-over {
  border-color: #3b82f6;
  background: #eff6ff;
}

.file-list {
  margin-top: 12px;
}

.file-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 12px;
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 4px;
  margin-bottom: 8px;
  font-size: 14px;
}

.remove-file {
  background: none;
  border: none;
  color: #ef4444;
  cursor: pointer;
  font-size: 18px;
  padding: 0 8px;
  transition: color 0.15s;
}

.remove-file:hover {
  color: #dc2626;
}

/* Submit Button */
.submit-button {
  width: 100%;
  padding: 12px 24px;
  background: #3b82f6;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.submit-button:hover {
  background: #2563eb;
}

.submit-button:active {
  background: #1d4ed8;
}
</style>
